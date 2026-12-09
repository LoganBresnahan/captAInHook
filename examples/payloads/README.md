# Example payloads

Worked payloads that prove the exec-handler seam (ADR-0010): the engine runs
*your* process as the payload and maps its stdout onto the effect set. All are
dependency-free POSIX `sh` — the point is that a payload is any language, not
framework code.

**Demos** — the two that show the lifecycle shapes end to end:

| script | mode | event | shows |
| --- | --- | --- | --- |
| [`retriever.sh`](retriever.sh) | `resident` | `PreToolUse` | the daemon holds it warm; lock-step JSONL; `{"ready":1}` handshake; `inject` |
| [`memory.sh`](memory.sh) | `oneshot` | `Stop` | spawn-per-event; a durable side effect; `noop` answer |

**Starters** — one per verb, written to be COPIED and edited. Each is the
smallest useful shape of its idea, with the reasoning in the header and one
clearly-marked section to change:

| script | verb | event | the idea |
| --- | --- | --- | --- |
| [`starter-inject.sh`](starter-inject.sh) | `inject` | `UserPromptSubmit` | put a note file + one live fact (the session's git branch, read from the envelope's `cwd`) in front of the model |
| [`starter-decide.sh`](starter-decide.sh) | `decide` | `PreToolUse` | a gate that can DENY a tool call, with a reason — and the fail-mode choice that comes with it |
| [`starter-side-effect.sh`](starter-side-effect.sh) | `noop` | `Stop` | do work, change nothing (`background` is not an exec verb — see the header) |
| [`starter-llm.sh`](starter-llm.sh) | `inject` | `UserPromptSubmit` | splice a *model* into the loop, with the reentrancy guard and a degrade-to-noop path |

**Bus members** — two starters that are not about a VERB but about a POSITION:
what it looks like to join the mailbox bus (ADR-0016), where the interesting
thing is not the effect on your own loop (both answer `noop`) but what reaches
*another agent*:

| script | class | event | the idea |
| --- | --- | --- | --- |
| [`starter-mail-observer.sh`](starter-mail-observer.sh) | write-only member | `PostToolUse` | stream this agent's reads and edits onto the bus; escalate to `urgent` when the edit hits a file the PEER is holding — the stale-view warning no single agent can compute |
| [`starter-mail-watcher.sh`](starter-mail-watcher.sh) | on-demand LLM member | `Stop` | a deterministic gate decides whether a turn is worth waking a model over; past it, a second model writes the handoff note. Carries the `--setting-sources ""` reentrancy guard |
| [`turn-claude.sh`](turn-claude.sh) | woken member | `mail-nudge` | what a robot NUDGE wakes (ADR-0017 d6): the daemon's watcher decides a role is falling behind, and this opens one fresh `claude -p` turn to deal with it. Carries BOTH guards — `--setting-sources ""`, and a refusal to run on any event but the internal `MailNudge` |
| [`reaper-deterministic.sh`](reaper-deterministic.sh) | woken member, no model | `mail-nudge` | what a DEAD-MAILBOX nudge wakes (ADR-0018 d6): a mailbox whose window is gone still holds mail, and this disposes of it by a rule the operator wrote — `forward-all-to-role`, `drop-all` or `hold`. No model runs, and it never reads a body: `mail forward` copies envelopes ledger-to-ledger inside the engine |

**A checker** — the project's own compiler after the agent's edits:

| script | mode | events | the idea |
| --- | --- | --- | --- |
| [`compiler-hook.sh`](compiler-hook.sh) | `oneshot` | `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop` | arm 2 of the pharos trial (captAInHook#4): a turn-start snapshot, a baseline per file at its first write, new errors after each write as information, and one Stop block if new errors remain. Needs `jq` |

Its contract is shared with arm 3 (geex's `doc/stack-trial-hooks.md`), so its
wording, cap, order, Stop rule and log lines are fixed there, not here. It
carries tsc's syntactic error codes per TypeScript version (6.0.3 today), to
tell a run that hid type errors behind a syntax error; with another version it
stays silent and logs why, until that version's list is added. One
entry covers all four events; `--root` is the tsconfig's directory, the checker
comes after `--`, and `--budget-ms` should match the entry's `budgetMs` (the
payload stops its checker a second early, so it can log the timeout before the
engine kills it). The trial's entry:

```json
{ "name": "compiler-hook",
  "command": "~/.local/share/captainhook/payloads/compiler-hook.sh",
  "args": ["--root", "<proj>", "--budget-ms", "20000", "--",
           "<proj>/node_modules/.bin/tsc", "--noEmit", "--incremental", "--pretty", "false",
           "--tsBuildInfoFile", "<run dir>/hook.tsbuildinfo", "-p", "<proj>/tsconfig.json"],
  "events": ["UserPromptSubmit", "PreToolUse", "PostToolUse", "Stop"],
  "mode": "oneshot", "failMode": "open", "budgetMs": 20000 }
```

What the trial's configuration has to get right:

- **PreToolUse wired for the writer tools, Bash and the subagent tool** (`Agent`;
  `Task` before Claude Code 2.1.328), or every tool.
  The payload reuses its last check only while no writer, Bash or subagent call
  has started since, and it learns about one from that call's PreToolUse.
  Those calls never wait on a running check.
- **A budget at least twice a measured warm check**: a check that waits
  behind the session's lock spends its own budget.
- **Its own HOME *and* its own `XDG_RUNTIME_DIR`**: 60 characters at most, mode
  0700, and confirm `captainHook version` prints that directory. The daemon's
  socket is named by the build, not by HOME
  (`$XDG_RUNTIME_DIR/captainHook/captaind-<identity>.sock`), so a Claude Code
  with its own HOME but the inherited runtime dir, running the same build,
  reaches the installed daemon and runs *that* `handlers.json`, never the
  trial's. A runtime dir too long for a socket falls back silently to a shared
  `/tmp/captainhook-<uid>`.
- **A hook timeout above the budget** in the trial's Claude Code settings (the
  default is 60 s). After delivery the shim has no timer of its own, so that
  timeout is the only backstop for a long check.
- **A running daemon** for the background turn-start snapshot.
  Reply-then-linger is a daemon-mode pattern. Without a daemon, the turn's
  first write takes the snapshot itself at PreToolUse, which costs that write
  one check.

⚠ **A turn payload alone wakes nobody.** Installing `turn-claude.sh` makes the
robot channel *exist* (it is what `RoleKinds` calls a turn payload, and it is
installation-wide); the per-role consent is a `~/.captainHook/watch.json` rule,
and without one no nudge is ever raised:

```json
{ "version": 1,
  "rules": [
    { "role": "reviewer",
      "when":   { "priority": ">=urgent", "quietFor": "10min", "noLiveSession": true },
      "budget": { "perEnvelope": 1, "perRoleHour": 4 } } ] }
```

Run `captainHook mail watch --once` to see what those rules would do before they
do it — it is dry, and `--as-if-quiet` shows past every threshold.

⚠ **The reaper payload alone disposes of nothing.** Two things gate it, and they
are different questions: a `watch.json` rule for the `reaper` role is the CONSENT
(without one, no dead-mailbox nudge is ever raised), and `REAPER_DISPOSITION` in
the entry's env is the RULE (without one, the payload refuses and says so). There
is no default disposition on purpose — deciding what happens to another member's
mail is the operator's to say, not a payload's to assume.

⚠ **Two agents need two ROLES, and registration alone cannot give them that** —
`handlers.json` is global, so both members run in both windows. Dispatch policy
is what scopes a member to an agent (ADR-0016's "swarm activation is a
dispatch-policy flip"): handler-named rules AND'd with a `project` path-prefix.
The rule shape is in `starter-mail-observer.sh`'s header, and the pairing is
driven end-to-end in `MailSwarmDaemonSmokeTests`.

⚠ **The four VERB starters are also the GUI's template gallery** (ADR-0015 d3;
the two bus members above are deliberately NOT gallery templates — the gallery
is one-per-verb): `web/`
inlines their text at build time via Vite `?raw`, so **editing a starter script
changes the shipped GUI on the next `npm run build`**. That is the intended
coupling — one copy of each script, never a drifting duplicate — but it means a
change here is a change to what the GUI hands users. The GUI never writes these
files: it shows the script, tells you where to save it, and installs the entry
behind the verbatim confirm. The maintainer's dogfood payloads (`git-orient`,
`deploy-guard`, `session-pulse`, `doc-pointer`, `orient-brief`, `agent-shell-history`) are deliberately
NOT templates — they encode one person's workflow.

## The wire, in one glance

The engine sends one compact envelope line per dispatch on **stdin**:

```json
{"v":1,"dispatchId":"…","event":{"type":"PreToolUse","harness":"claude-code","sessionId":"…","cwd":"…","payload":{…}}}
```

`payload` is the host's raw hook JSON, so its field names are the host's;
`harness` names which host that is. A payload must **ignore envelope fields it
does not know**: new ones are added within `v:1` (ADR-0010 d3).

The payload answers with exactly one line on **stdout** from the closed
grammar (`inject` / `decide` / `replace` / `noop`). A **resident** child first
emits `{"ready":1}`, then answers each envelope and **must** echo the
`dispatchId` (so the daemon binds answer→dispatch across a warm stream). A
**oneshot** child reads one envelope, answers once, and exits; the echo is
optional. Everything else the payload writes goes to **stderr** (captured to
the trail, never parsed as protocol).

The child environment is **stripped to an allowlist** (`PATH`, `HOME`,
`USER`, `SHELL`, `LANG`, `LC_*`, `TZ`, `TMPDIR`, plus whatever the entry's
`env`/`passEnv` names) — ambient secrets in the daemon's environment never
leak in. These demos lean only on `$HOME`.

## Install

1. Make them executable (already `chmod +x` in the repo, but after a fresh
   clone): `chmod +x retriever.sh memory.sh`.
2. Copy `handlers.json` to `~/.captainHook/handlers.json` and **edit the two
   `command` paths** to wherever you cloned this repo (they are absolute — the
   engine resolves a bare name on `PATH`, but an absolute path is
   unambiguous).
3. Seed the retriever's notes (optional): put lines in
   `~/.captainHook/demo-notes.txt`. A tool call whose envelope mentions a word
   (>3 chars) from a note gets that note injected.
4. The next hook picks it up — `handlers.json` hot-reloads (a resident entry
   (re)spawns its warm child on the next dispatch); no daemon restart needed.

Watch it work: `tail -f ~/.captainHook/logs/captainHook.jsonl` and look for
`exec.spawn` (mode `resident`), `exec.ready`, `exec.answered`, and — after a
`Stop` — a new line in `~/.captainHook/demo-memory.log`.

## Latency doctrine

`retriever` is `resident` on `PreToolUse` on purpose: a `oneshot` on a
before-tools event spawns an interpreter on **every tool call**, serially, on
the agent's critical path — the engine warns (`handlers.slowShape`) if you try
it. `memory` is `oneshot` on `Stop` because session edges are rare; a warm
process there would just idle. When no daemon is running, a resident entry
**degrades** to oneshot-lifecycle for that one collapsed hook (spawn, serve,
die) — it never orphans a child.

## The mail digest (ADR-0016)

The example `handlers.json` also carries two **mailbox-bus** entries — not
scripts but the engine invoking **itself** as its own payload
(`captainHook mail digest`, decision 7: the strict parser, cursor atomicity,
and TTL arithmetic live in tested C#, not a shell script):

- `mail-digest-ambient` — `oneshot` on the turn-start seams
  (`SessionStart`, `UserPromptSubmit`): delivers everything pending for the
  role as one bounded `inject` digest.
- `mail-digest-urgent` — `resident` on `PostToolUse` with `--seam urgent`:
  mid-turn fires on every tool call, so only `urgent`-priority mail
  qualifies, the budget is a quarter of ambient's, and the process stays
  warm (a cold JIT start per tool call is the tax the AOT shim killed).

**The `--seam` flag is the registration declaring what CLASS of seam these
events are** — registration is configuration (ADR-0016 d5/d7): the planner
degrades against the harness's declared verbs, so a misclassified entry
noops rather than losing mail. Which events you register the digest on IS
your deployment's delivery capability. A third entry on `Stop` with
`--seam reconcile` delivers at turn end: pending mail blocks the Stop once,
with the digest as the reason, so the agent reads it before it finishes, and
the cursor's advance lets the next Stop through (claude-code declares `decide`
on Stop since ADR-0016's `stop-reconcile-seam` slice; the loop guard is in
the repo's `doc/flow/mailbox-bus.md`).
Mail lands on the bus from anything that can run a process:
`printf '{...envelope...}' | captainHook mail send`.

To ASK somebody something and wait for the answer, the envelope is composed for
you (ADR-0017 d8):

```sh
echo "stored or derived?" | captainHook mail ask --to reviewer --topic hops --wait 60
```

`--wait` is a bounded READ of the ledger, not a subscription: it prints the
answer, or `unanswered` and which deadline fired — yours, your harness's
(declare it once in `CAPTAINHOOK_ASK_TOOL_TIMEOUT_S` so a blocked tool call
fails closed at the shorter bound), or the verb's own 600s cap. The request is on
the chain either way, and the answer reaches you through the ordinary digest
whether you waited or not. The return address comes from your own `mail digest`
registration above, so an answer knows where to go without you spelling it.
