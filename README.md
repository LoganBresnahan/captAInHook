<p align="center">
  <img src="doc/img/captainhook.jpg" alt="captAInHook: lifecycle hooks as the composition primitive. Splice deterministic or intelligent subsystems into an agent's loop at guaranteed seams." width="480">
</p>

<p align="center">
  <b>Run your own code at fixed points in an AI agent's loop:<br>
  every time, within a time budget, with a failure mode you choose.</b>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#write-a-payload">Write a payload</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#commands">Commands</a> ·
  <a href="DESIGN.md">Design</a>
</p>

Agents underuse the tools you give them. They fall back on habits from
training: grep instead of your language server, an answer from memory instead
of your search API. A **hook** is different. The agent's host (Claude Code,
for example) runs it at a fixed point in every turn, whatever the model
decides. That makes hooks the place to put guarantees.

captAInHook is the runtime for those hooks. You write a small program in any
language, called a **payload**. captAInHook runs it at the right moment, keeps
it warm, restarts it if it crashes, cuts it off if it runs past its time
budget, and shows you everything it did.

**Status: released, early (v0.1.x).** It runs every day on the maintainer's
own Claude Code sessions. Linux (including WSL2) is home; macOS is verified in
CI and on Apple silicon. Claude Code is the built-in harness, and another one
plugs in with a JSON spec.

## What you get

- **Any language.** A payload reads one JSON line on stdin and writes one JSON
  answer on stdout. A shell script is enough.
- **Guaranteed to run.** The host fires the hook, so the model can't skip it.
- **Rails.** Every payload gets a time budget and a failure mode: *open*
  (carry on without it) or *closed* (deny). A supervisor restarts one that
  crashes.
- **Fast.** A warm daemon behind a native shim answers a hook in about
  20–30 ms.
- **Visible.** A browser GUI shows every hook live, and installs payloads
  behind a confirm screen that shows exactly what will run.
- **Agents that talk.** A mailbox bus lets agents in different windows, or
  different harnesses, leave each other messages.
- **Command history.** `captainHook history` searches every shell command your
  agents ran.

## Quick start

### 1. Install

For Linux (x64 or arm64, WSL2 included) and macOS 15 or later (Apple silicon
or Intel). On Windows, use WSL.

```sh
curl -fsSL https://github.com/LoganBresnahan/captAInHook/releases/latest/download/install.sh | sh
```

The installer downloads the archive for your machine (about 35 MB), checks its
sha256, and unpacks it into `~/.local/share/captainhook/versions/<version>/`.
It links two commands into
`~/.local/bin`: `captainShim`, the hook command, and `captainHook` (also
spelled `captainhook`) for everything else. There is nothing to install first,
because the .NET runtime is bundled. It edits no config files: not your shell
profile, and not Claude Code's settings. If `~/.local/bin` isn't on your PATH,
it tells you.

To pin a version: `curl … | sh -s -- --version 0.1.6`.

### 2. Wire it into Claude Code

```sh
captainHook install-hooks            # shows the change it would make to ~/.claude/settings.json
captainHook install-hooks --apply    # makes it, after a timestamped backup
```

The first run wires every event captAInHook supports for Claude Code
(`--events` picks fewer). The hook command names the stable
`~/.local/bin/captainShim` link, so upgrades never touch `settings.json` again.

### 3. See it work

```sh
captainHook doctor   # is the daemon up? any stale child processes?
captainHook ui       # open the GUI in your browser
```

Send your agent a prompt and watch the hook arrive in the GUI's **Trace**
view. Nothing reaches your agent's context yet, because no payloads are
registered. (captAInHook does record the shell commands your agent runs, for
`captainHook history`.) The next step adds a payload.

## Write a payload

A payload is any executable. It reads one **envelope**, the event as a single
JSON line, on stdin. It answers with one JSON line on stdout. This complete
payload tells the model what day it is, before each prompt:

```sh
#!/bin/sh
# ~/hooks/today.sh
IFS= read -r envelope    # the event; this payload doesn't need it
printf '{"effect":"inject","text":"Today is %s."}\n' "$(date +%A)"
```

Register it in `~/.captainHook/handlers.json`:

```json
{
  "version": 1,
  "handlers": [
    {
      "name": "today",
      "command": "~/hooks/today.sh",
      "events": ["UserPromptSubmit"],
      "mode": "oneshot",
      "budgetMs": 1000
    }
  ]
}
```

Run `chmod +x ~/hooks/today.sh` and ask your agent what day it is.
`handlers.json` reloads when it changes, so there's nothing to restart.

A payload answers with one **effect**:

| Answer | What it does |
| --- | --- |
| `{"effect":"inject","text":"…"}` | puts the text in front of the model |
| `{"effect":"decide","verdict":"deny","reason":"…"}` | `deny`, `ask` or `allow` a tool call. At `Stop`, `deny` blocks the end of the turn |
| `{"effect":"noop"}` | nothing to add |
| `{"effect":"replace","text":"…"}` | replaces a tool's result. Claude Code currently ignores it ([platform.md](doc/platform.md#the-stop-block-shape-the-harnesss-turn-end-contract)) |

Each event takes only some of these: see [the seams](#how-it-works) below.

Things to know:

- **stdout is the protocol.** Print anything else to stderr. It lands in
  captAInHook's log, the *trail*, and is never read as an answer.
- **The environment is stripped** to `PATH`, `HOME`, `USER`, `SHELL`, `LANG`,
  `LC_*`, `TZ` and `TMPDIR`. Add more with the entry's `env` or `passEnv`.
- **Failure is open by default.** If a payload crashes or runs out of time,
  the hook carries on without it. Set `"failMode": "closed"` only on a gate
  that must deny when it can't decide.
- **Use `resident` for tool events.** A `oneshot` payload starts once per
  hook. `PreToolUse` and `PostToolUse` fire on every tool call, so register
  those as `"mode": "resident"`: the daemon keeps one copy running and streams
  envelopes to it. A resident payload first prints `{"ready":1}`, then echoes
  each envelope's `dispatchId` in its answer (see `retriever.sh`).
- **A leading `~/`** in `command`, `args` or `cwd` means your home directory,
  so one `handlers.json` works on machines whose homes differ.

Every install ships four starters in `~/.local/share/captainhook/payloads/`:
`starter-inject.sh`, `starter-decide.sh`, `starter-side-effect.sh` (do work,
change nothing) and `starter-llm.sh` (put a model in the loop). Worked
examples sit beside them. Point a handler's `command` there and
it survives upgrades. The GUI's **Handlers** view offers the starters as
templates. [examples/payloads/README.md](examples/payloads/README.md) has the
full wire format.

## How it works

```
  you ──prompt──► agent host ◄────► LLM
                  (Claude Code)
                       │
                       │ at each seam the host runs the hook
                       │ command; the model can't route around it
                       ▼
                  captainShim          native, starts in milliseconds
                       │ Unix socket
                       ▼
                  captAInHook daemon   warm; supervises the payloads
                       │
          ┌────────────┼────────────┐  in parallel, each with its own
          ▼            ▼            ▼  time budget and failure mode
      payload A    payload B    payload C
          └────────────┼────────────┘
                       ▼
               ONE merged effect ──► back into the agent's loop
```

The host fires a hook at each **seam**, a fixed point in the loop:

| Seam | Fires | A payload can |
| --- | --- | --- |
| `SessionStart` | when a session opens | inject context |
| `UserPromptSubmit` | before the model sees your prompt | inject context |
| `PreToolUse` | before each tool call | deny it, or ask you (`allow` leaves it to the host's own permissions); or inject context |
| `PostToolUse` | after each tool call | inject context about the result |
| `Stop`, `SubagentStop` | when the agent is about to finish | block, with a reason the agent then works on |
| `SessionEnd` | when the session closes | do work; nothing goes back to the loop |

On every hook, all the payloads registered for that event run at once. A
payload that fails or runs out of time is handled by its failure mode. The
answers then merge into one effect: a deny wins, and injected text is joined
in registration order.

A payload isn't sandboxed, and that's deliberate. It can do anything: call a
service, read files, run a whole LLM agent. What it can't do is touch the loop
except through one effect from a closed set. The rails around it keep that
safe: the budget, the failure mode, and the supervisor. The thesis behind
this, lifecycle hooks as the composition primitive for agents, is in
[DESIGN.md](DESIGN.md).

**If you block at Stop:** Claude Code passes `stop_hook_active` to the hook
but never enforces it. A payload that blocks has to stop blocking by itself
once it has nothing new to say. Don't make a Stop payload fail closed either:
a crash would then block the end of every turn
([ADR-0016](doc/adr/0016-mailbox-bus.md) N3).

**Why it's fast:** the hook command is a small native binary, and it forwards
each event over a Unix socket to a long-lived daemon. The first hook starts
the daemon, which takes a few hundred milliseconds. After that a hook takes
about 20–30 ms end to end. If the shim and the daemon don't match, say in the
middle of an upgrade, the hook runs in a one-off engine process instead
([ADR-0004](doc/adr/0004-daemon-topology.md)).

## Commands

| Command | What it does |
| --- | --- |
| `captainHook install-hooks [--apply]` | wire the hooks into `~/.claude/settings.json`; a dry run without `--apply` |
| `captainHook doctor` | check the daemon and its child processes, and clean up stale ones |
| `captainHook ui` | open the GUI in your browser |
| `captainHook history [pattern]` | search the shell commands your agents ran (`--since 2d`, `--cwd`, `--session`, `--json`, …) |
| `captainHook mail …` | the mailbox bus: `send`, `ask`, `digest`, `status`, `watch`, `reap`, `forward` |
| `captainHook version` | what is installed, and from where |
| `captainHook self …` | `update`, `rollback`, `prune` or `uninstall` this install |
| `captainHook help` | every command, with its flags |

## Where things live

| Path | Holds |
| --- | --- |
| `~/.captainHook/handlers.json` | your payloads; reloads when it changes |
| `~/.captainHook/dispatch.json` | dispatch policy: which hooks get worked, per event, payload or project |
| `~/.captainHook/watch.json` | the mailbox bus's nudge rules |
| `~/.captainHook/harnesses/` | your own harness specs (JSON) |
| `~/.captainHook/logs/` | the trail, `captainHook.jsonl`, and `shell-history.jsonl` |
| `~/.local/share/captainhook/` | the install: each version, and the shipped payloads |

The daemon rotates the trail into 16 MiB segments and keeps 30 days of them
(`CAPTAINHOOK_TRAIL_RETENTION_DAYS`; `0` keeps everything). Shell history is
kept forever, like a shell's own history, so a secret typed on a command line
stays there too ([doc/flow/shell-history.md](doc/flow/shell-history.md)).

## Agents talking to each other: the mailbox bus

Agents in different windows, or in different harnesses, can leave each other
mail. A message is appended to a ledger on disk, and it waits there until the
recipient's next hook, usually the start of its next turn. Urgent mail is
delivered mid-turn.

```sh
echo "Is the migration safe to run?" | captainHook mail ask --to reviewer --topic migration --wait 60
captainHook mail status    # the unread count, for your statusline
```

- **Opt-in.** Delivery is two `mail digest` entries in `handlers.json`;
  [examples/payloads/README.md](examples/payloads/README.md#the-mail-digest-adr-0016)
  shows them.
- **Nudges.** A rule in `~/.captainHook/watch.json` can wake an agent role
  that is falling behind, by starting a fresh turn for it. No rule, no nudge.
- **Addressing.** `to: role` reaches every agent in that role, and
  `to: role@instance` reaches one mailbox.
- **Dead mailboxes** are never cleaned up on their own. A reaper payload
  forwards, drops or holds their mail by a rule you write.
- **The GUI's Mail view** draws the bus live. It's hidden by default: add
  `?all` before the `#` in the GUI's address to show it.

Mechanics are in [doc/flow/mailbox-bus.md](doc/flow/mailbox-bus.md); the
decisions are [ADR-0016](doc/adr/0016-mailbox-bus.md),
[ADR-0017](doc/adr/0017-watcher-nudge-and-ask.md) and
[ADR-0018](doc/adr/0018-instance-addressing.md).

## Upgrade, roll back, uninstall

```sh
captainHook self update      # the latest release (or: self update --version 0.1.6)
captainHook self rollback    # back to the previous version (run it again to return)
captainHook self prune       # remove every version but the current and the previous
captainHook install-hooks --remove --apply && captainHook self uninstall
```

`self uninstall` refuses while `settings.json` still runs the shim, so take
the hooks out first, as above. `~/.captainHook/`, with your config and logs,
is kept. On a machine where the engine won't start, the same actions are
`install.sh` flags: `--rollback`, `--prune` and `--uninstall`.

A `settings.json` shared between machines can name the shim
`"$HOME/.local/bin/captainShim"`. `install-hooks` treats that as up to date and
keeps the spelling. The details are in [doc/flow/install.md](doc/flow/install.md).

## Platform notes

- **bosun.** An installed build carries
  [bosun](https://github.com/LoganBresnahan/bosun), a small spawn wrapper.
  It puts each payload in its own process group, so a kill also reaches any
  background children the payload left behind. Run from a source tree,
  captAInHook falls back to `setsid` instead. Stock macOS has no `setsid`, so
  there it walks the process tree. Either way, each spawn records in the trail
  which method it used ([ADR-0014](doc/adr/0014-bosun-spawn-wrapper.md)).
- **`$XDG_RUNTIME_DIR`.** When it is set (standard on systemd Linux), the
  daemon's socket and lock files live there, in memory. Otherwise, as on
  macOS, they go in `~/.captainHook/`. If that path is too long for a Unix
  socket (about 104 bytes), they move to `/tmp/captainhook-<uid>`, but only if
  that directory is yours and mode `0700`. `captainHook version` and `doctor`
  say which directory is in use.

## Build from source

You need a .NET 10 SDK no older than [`release/runtime-floor`](release/runtime-floor)
(`package.sh` refuses an older one), plus clang on Linux or the Xcode
command-line tools on macOS. These are build-time only. The build also
downloads the pinned [bosun](https://github.com/LoganBresnahan/bosun) release
once.

```sh
git clone https://github.com/LoganBresnahan/captAInHook && cd captAInHook
RID=linux-x64        # or linux-arm64, osx-arm64, osx-x64: must match this machine
sh release/install.sh --archive "$(release/package.sh 0.0.0-dev $RID)"
```

## Status

**Works today**, and runs live on the maintainer's sessions:

- **Dispatch engine.** Payloads fan out in parallel under a time budget and
  fail open or closed, and their answers merge deterministically. Each
  handler is an actor under a supervisor
  ([ADR-0002](doc/adr/0002-handlers-as-supervised-actors.md)), and a harness
  is a JSON spec ([ADR-0003](doc/adr/0003-declarative-harness-registry.md)).
- **Warm daemon and native shim.** Each hook is dispatched at most once. The
  daemon drains gracefully and exits when idle, and a mismatched shim falls
  back safely ([ADR-0004](doc/adr/0004-daemon-topology.md)).
- **Payloads as processes.** `oneshot` or `resident`, with a readiness
  handshake, per-payload budgets, a stripped environment, process-group
  kills, hot reload, and cleanup of orphans a crashed daemon left behind
  ([ADR-0010](doc/adr/0010-exec-handlers.md)).
- **Dispatch policy.** `dispatch.json` decides, per event, payload and project,
  whether a hook gets worked; the hook is always answered. It reloads when it
  changes, and a malformed file denies everything, loudly
  ([ADR-0006](doc/adr/0006-dispatch-policy.md)).
- **Management API and GUI.** A loopback HTTP and SSE API behind a bearer token,
  and a browser GUI: live traces, payload install behind a verbatim confirm,
  harnesses, status ([ADR-0007](doc/adr/0007-management-api.md),
  [ADR-0008](doc/adr/0008-management-gui.md),
  [ADR-0011](doc/adr/0011-hook-trust-model.md)).
- **Mailbox bus.** Mail between agents, with nudges, ask and reply, per-instance
  addressing and a reaper ([ADR-0016](doc/adr/0016-mailbox-bus.md) to
  [ADR-0018](doc/adr/0018-instance-addressing.md)).
- **Logging.** One JSONL trail with correlation ids, rotated and kept 30 days,
  and a separate shell history kept forever
  ([ADR-0009](doc/adr/0009-trail-rotation.md),
  [ADR-0021](doc/adr/0021-trail-rotation-and-retention.md)).
- **Distribution.** Archives for four targets with no runtime to install,
  each smoke-tested before it publishes, plus `install-hooks`, which asks
  first, and `captainHook self`
  ([ADR-0012](doc/adr/0012-distribution-and-platform-targets.md),
  [ADR-0020](doc/adr/0020-release-archives-and-install.md)).
- **Tests.** 1,800+ xunit tests, which must pass twice in a row to ship, plus
  web unit tests and Playwright end-to-end tests.

**Not built, on purpose:**

- **Sandboxing for untrusted payloads, and a community registry.** These wait
  until there is code to install that you can't read. Today the boundary is
  your own user account plus a stripped environment
  ([ADR-0011](doc/adr/0011-hook-trust-model.md) d7).
- **A desktop app, a TUI, native Windows, other runtimes.** Decided out: the
  GUI is the browser, Windows means WSL, and the core stays .NET. Payloads in
  any language carry the polyglot story
  ([ADR-0012](doc/adr/0012-distribution-and-platform-targets.md)).

## Part of a stack

captAInHook is one of three tools built to work together, with
[geex](https://github.com/LoganBresnahan/geex), the editor (buffers, undo,
provenance), and [pharos](https://github.com/LoganBresnahan/pharos-mcp),
language servers over MCP. captAInHook is the harness's event tap: at each
seam it fans the event out to payloads under a budget. Each payload lives with
the tool that consumes the event. geex ships its attestation payload, and
pharos ships a diagnostics check
([pharos-mcp#6](https://github.com/LoganBresnahan/pharos-mcp/issues/6)).

A three-arm trial
([pharos-mcp#7](https://github.com/LoganBresnahan/pharos-mcp/issues/7)) is
testing whether pharos's language-server hook beats a plain compiler hook.
captAInHook ships that compiler hook as
[`compiler-hook.sh`](examples/payloads/compiler-hook.sh). The contract between
the three repos is
[geex's `doc/stack.md`](https://github.com/LoganBresnahan/geex/blob/main/doc/stack.md).
A change to it is agreed there first, then lands in each repo.

## Learn more

| Where | What |
| --- | --- |
| [DESIGN.md](DESIGN.md) | the thesis: why hooks, and why these rails |
| [doc/flow/](doc/flow/) | how each part works, with diagrams |
| [doc/adr/](doc/adr/) | every decision, and why it was made |
| [doc/roadmap.md](doc/roadmap.md) | what's next |
| [doc/platform.md](doc/platform.md) | the OS facts the code leans on |
| [doc/dogfood/](doc/dogfood/) | field reports from live use |
| [examples/payloads/](examples/payloads/) | the shipped payloads, and the full wire format |

## License

[Apache-2.0](LICENSE).
