---
description: "Operating on other sessions — peers, collector-backed subagents, turn-correlated results, trees/caps, the parent shard invocation of a child session, inspection (peek/timeline), messages, rooms, interrupt, respond, kill, lanes (an orchestrator and its lane tabs, each lane a managed session, and --orchestrator), the collector outcome placed, and the ping/switch/fork one-shots"
orbh-sessions:
  - "[[45853056-d24f-4891-b46b-aeebd82cbad1]]"
  - "[[d1f03280-e10d-413f-a040-70c3a84feb66]]"
  - "[[5d693555-8632-4235-b536-d366018f3a65]]"
  - "[[1e7717cf-c6b0-4706-a149-ed479bd341cd]]"
  - "[[25f11f9b-67f7-46e6-ad6d-3089b3131066]]"
  - "[[0a96d4be-c368-430e-84a6-3ba0366bc6f8]]"
  - "[[9eb39a19-e277-46e8-92af-127d080c3ed1]]"
  - "[[7becb153-fc6a-4037-a359-23744241a409]]"
  - "[[ec13c5bf-9eab-4982-b35a-cffc13d48950]]"
orb:
  - "@v1/nuucognition/session/9010418b-f6be-418d-8b5c-95dfff830c8a#flint/nuu-orbh"
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
  - "@v1/nuucognition/session/1cfe2979-fbaf-49de-9156-0cbe70ee3ed3#flint/nuu-orbh"
  - "@v1/nuucognition/session/df8d8b0a-eb2e-4c12-9aa9-e13bafc193c1#flint/nuu-orbh"
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
  - "@v1/nuucognition/session/f54cbeaf-759f-457c-870b-56a50ce46df9#flint/nuu-orbh"
orbh-fleet:
  - placement-1123
  - shard-update-1209
  - kernel-impl-1208
---

# Knowledge: Orbh Session Coordination

Use this reference to operate on other sessions. For delegation patterns and recursive managers, read [[dev-knw-foh-orchestrator]]; for targets, read [[dev-knw-foh-profiles]]. To move a session that exists (promote, adopt, manage, release, move), or to share context or give work to it, read [[dev-knw-foh-placement]].

## Peers, Resume, and Interactive Sessions

Bare `launch` creates a **peer**: a headless standing actor with no collector, no parent edge, and the manager-flavored prompt. It defaults to awaiting while its duty remains live. Coordinate with it through messages or rooms.

```bash
flint orbh launch <runtime/profile> "<prompt>"
flint orbh launch <runtime/profile> "<prompt>" --title "<t>" --description "<d>"
flint orbh launch <runtime/profile> "<prompt>" --continues <id>
flint orbh resume <id> [prompt]
```

`launch` also accepts `--max-turns`, `--budget`, `--model`, `--account`, and `--force`. `--continues` links a new session; it does not continue the same session.

Interactive surfaces:

```bash
flint orbh i <target> [prompt]                 # alias: interactive; detachable is the TTY default
flint orbh i <target> -c <id>                  # continue a session interactively
flint orbh attach <id> [--print] [--json] [--plain]
flint orbh detach [id]
flint orbh continue                            # alias: c; interactive picker
```

`resume` also takes `--steal` (terminate the live non-detachable run before resuming — prefer it over `--force`, which merely bypasses the live-run guard and may create concurrent runtimes) and `--account <name>` for a session with no stored account.

`i` / `interactive` adds `--dev-channels` (load development MCP channels, e.g. orbh), `--plain` (raw passthrough client instead of the OpenTUI chrome shell; `ORBH_NO_CHROME=1` is the env equivalent), `--no-detach` (legacy foreground handoff), and `--close-after <seconds>` for bounded acceptance runs. `--detachable` is deprecated — detachable *is* the TTY default.

On `attach`, `--steal` is a **deprecated no-op**: attach always takes over automatically and the displaced client is notified. With no id, `--print`/`--json` render the detached-session listing instead of opening the picker.

## Listing and Inspection

```bash
flint orbh list [--all] [--stats] [--print] [--wide]
flint orbh list --status awaiting
flint orbh list --runtime codex --search "auth"
flint orbh list --subagents                    # flatten instead of default dispatch trees
flint orbh active                              # JSON inside an Orbh session; tree for humans
flint orbh peek <id> [--json]                  # cheapest check on a child: projection only
flint orbh inspect <id> [--results]
flint orbh stats <id> [--files]
flint orbh watch <id> [--verbose] [--stream]
flint orbh requests <id> [--pending]
flint orbh timeline <root-session-id> [--room <room>] [--since 3d] [--classes runs,jobs,messages]
```

`list` renders collected subagents as dispatch trees and gives `awaiting` its own section with awaiting duration, last-woken source, and dormancy warnings. Bare peers remain roots because they have no parent collector edge. Partial IDs are accepted on ID-taking commands.

In a TTY, `list` and `active` open a **cockpit**; `--print` gives the static table/tree and `--json` the machine-readable form. Inside an Orbh session `--json` is the default, so pass `--print` when you want a table.

`peek` reads the projection only — title, runtime/profile, mode, workState, retention, subagent counts, interface keys, pending messages and requests, rooms. Use it to check on a dispatched child; reach for `inspect`/`stats` only when you need results or transcript accounting.

`timeline` reconstructs a read-only chronological narrative across a whole **dispatch tree** (or every participant of a room). It is the forensic verb for a resumed manager asking "what actually happened across my fan-out while I was dormant". `--json` is the default inside a session; `--markdown` forces the narrative.

## Collector-Backed Dispatch

`request` creates or continues a **subagent** and attaches a collector. In an agent shell use quiet mode and background execution:

```bash
flint orbh request -q <runtime/profile> "<complete prompt>"
flint orbh request -q -c <session-id> "<follow-up prompt>"
flint orbh wait <id1> [id2...] [--next] [--timeout <seconds>]
flint orbh result <id>
flint orbh result <id> --run <n>               # 1-based historical run
```

`request` also takes `--runtime <runtime>` (target as a flag), `--title`/`--description` (so the child is legible in `list`), `--continues <id>`, `--max-turns`, `--budget`, `--model`, `--account`, `--stream` and `--timeout`. `wait --next` waits for a result newer than the latest present at invocation — the right flag when the session has already returned once.

### What a Collector Waits For

A collector anchors to the run it initiated (or the current run when `wait` begins) and follows that turn's `continuesRunId` rescue chain. It waits for the first correlated result—not for `workState`, retention, a harness exit, or session terminality.

Consequences:

- A child can await/park, crash and be return-reprompted, or pass through intermediate runs without falsely resolving the collector.
- The collector outcome is one of `result`, `api-error`, `failed-unreturned`, `abandoned`, `hangup`, `adopted`, `placed`, or `pending`. A command timeout stops waiting but leaves the outcome pending; `pending` and `adopted` do not discharge the durable dispatch obligation.
- **`placed`** means that a place verb moved the child out of its `sub` placement under this collector, for example a promote. The child owes no result to you. `wait` prints the new placement and the next command (`flint orbh message send <id> "<text>"`), discharges the obligation, and exits 1. Do not wait for that child again: each later `wait` of the old manager ends at once with `placed`. To collect its results again, adopt it again ([[dev-knw-foh-placement]] § The Collector Outcome `placed`).
- `result <id>` reads the latest returned turn; `--run <n>` addresses a specific 1-based run.
- `wait` prints labeled outcomes in argument order, regardless of completion order.
- `request -q -c` against an awaiting session starts a follow-up turn and waits for that turn's result; the dispatch itself wakes the session.

`-q` changes output formatting only; it does not change correlation. Without `-q`, `request` uses a human spinner/result box. `--stream` streams the transcript while collecting. Avoid collector timeouts for normal delegation; use harness-native background execution.

### Follow-ups and Result Streams

A session may return many results across its life. `return --await` emits the current turn's result and leaves the session available; the current collector receives that result. A later `request -q -c` creates a new correlated collection. This is the clean continuation loop: dispatch → receive one turn result → review → follow up.

## Recursive Dispatch, Caps, and Trees

Subagents may dispatch subagents. Orbh records ancestry as `{rootSessionId, depth}` and preserves immediate `parentSessionId` edges for tree rendering. A place verb that moves a subsession writes the ancestry again, and `adopt` checks the same caps (`depth-cap`, `fan-out-cap`).

- `ORBH_DISPATCH_DEPTH_CAP=5` by default.
- `ORBH_DISPATCH_FANOUT_CAP=16` by default, measured from live collector stamps.
- Cap failures report the chain and requested depth/fan-out.

Use `request -q` for owned, collected work. Use bare `launch` only for a **peer** whose duty should outlive the caller or belongs to no one. A peer is not in the caller's dispatch tree; coordinate with it, do not treat it as a subagent.

## Shard Invocations Across Sessions

Orbh does not know shards. The Flint layer adds a pre-launch hook, so that a child session continues the shard invocation stack of the session that launched it.

- **The launcher.** The launcher is the dispatcher of a subagent (`request`), or else the session of the process that runs the launch (for example a worker). When the launcher has an open frame, the child gets `FLINT_PARENT_INVOCATION`: the id of the top of the stack of the launcher.
- **The launch record.** The hook also writes a durable launch record for the child, one time: `.flint/invocation-launches/<child session id>.json`. The first launch wins, and a later write never changes it.
- **The first invoke nests.** The first `flint shard invoke <ref> <workflow>` of the child, when the child has no open frame of its own, uses that frame as its parent. After that, the top of the child's own stack is the parent of its next invoke. `--parent <id>` names another open frame, in any session. `--root` starts a new chain with no parent.
- **Also after a resume.** A later run of the child (a resume after `return --await`, or a relaunch after a compaction) starts with no pre-launch hook. The launch record still gives the parent, so the nesting holds.
- **A bare peer gets no parent.** The launch host of a bare `launch` has no launcher session. When a peer must nest under your frame, give it the frame id in its prompt, and tell it to run `flint shard invoke <ref> <workflow> --parent <id>`.
- **The mode of the child.** A subagent or a headless child runs its invocations in the headless mode: the mode comes from its Orbh session. It loads the shard with `flint shard start <ref>`, follows the `> [!headless]` callouts of the workflow, and its invocation skips each step that only a person can do. Do not tell it to pass `--headless` or to run `hstart`: both are removed, and they refuse (`headless-flag-removed`, `hstart-removed`).
- **Not ready.** When the child's invoke refuses because an artifact is not ready (`input-not-ready`), the child does not choose a way: it returns the refusal and its ways as the blocker. Give the choice to the person, then dispatch the way that the person picks.
- **Close order.** A parent frame cannot close while a child frame is open: `flint shard invocations close` refuses, and `--abandon-children '<why>'` closes the children first. When a child frame closes, the parent record gets its outcome and its outputs. When the launcher session closes or finishes first, its own frames close, and a child frame in another session stays open with a warning. Thus collect the child before you close.

`flint orbh page <id>` and `flint shard invocations stack --session <id>` show the stack of a child. A frame whose parent is in another session shows `part of: <frame> · session <id>`. The details are in [[knw-f-invocations]] (Flint shard).

**A sequence across sessions.** The stack is one axis. The other axis is a sequence over time on one artifact: one session closes `scope_task` on a task, and a later session opens `do_task` on the same task. The later invocation links to the earlier one (`continues`), and when the earlier one is of the same workflow and did not close `done` (for example its session closed), the later one copies its settled steps. Thus a new session continues the work of an ended session with no handoff. When the earlier invocation is still open and its session is live, the invoke refuses (`continue-open`): two sessions must not work on one artifact at the same time. A session is live while its work state is not terminal: an **awaiting** session counts as live. An open invocation with no session counts as live too. When its session ended, the invoke copies it and prints a note with the command that closes it. `flint shard invocations --artifact '<artifact>'` shows the thread.

## The Orchestrator Singleton

The per-machine orchestrator is infrastructure, distinct from a manager agent:

```bash
flint orbh orchestrator status [--json]
flint orbh orchestrator managers [--all] [--json]      # alias: ls
flint orbh orchestrator managers --interactive
flint orbh orchestrator processes [--json]             # alias: ps — machine-wide auxiliary-process registry + ghosts
flint orbh orchestrator launcher show|adopt|clear      # the machine-canonical launcher (bare form errors)
flint orbh orchestrator reap [--json]
flint orbh orchestrator ensure
flint orbh orchestrator stop
```

It supervises manager processes, reaps dead managers and orphaned processes, and drives the sweeps that wake awaiting sessions, fire cron schedules, keep stations served, and run the un-returned-turn reaper. It does not respawn per-session waiter processes — there are none. See [[dev-knw-foh-orchestrator]].

## Inter-Session Messages

```bash
flint orbh message send <targetId> "<text>"
flint orbh message send <targetId> "<text>" --wake
flint orbh message send <targetId> "<text>" --revive
flint orbh message list <id>
```

Messages are durable Page-worthy events.

- A headless/subagent target in `awaiting` wakes on **any** message. `--wake` is unnecessary and produces an informative no-op notice.
- Interactive parked sessions retain the legacy `--wake` behavior.
- A working target with managed delivery gets it as a pushed Page. A working target that is unmanaged gets no push: the message stays durable and surfaces at the target's next Page read or turn boundary. An idle interactive target that is unmanaged sees nothing until a person types in it.
- `--revive` is the explicit resurrection flag for ended sessions. A headless target resumes unattended.
- `--revive` to an interactive target that ended or awaits starts it again as a detached interactive session (`flint orbh i --continue <id> --detached --prompt-file <file>`), with the pending messages as its first prompt. No person is attached: the output names `flint orbh attach <id>`. When the start shows no new run, the messages go back to pending, and the verb exits 1. When the target still works, or its manager is live, the message stays queued for it. The orchestrator never wakes an interactive session by itself.
- A durable orb agent is addressable by name: `flint orbh message send agent:<name> "<text>"`.

Two rules for senders:

- **Send a broadcast only to the sessions that must act on it.** Each message wakes an awaiting target, and each wake reads the full context of the target again. Put several advisory points into one message.
- **Read the full output of `message send`.** For a finished target it prints `target <id> has ended (…); add --revive to resume it now`. Orbh queues the message, but nothing wakes the target. Do not cut the output to a fixed width.

`message request` is the blocking peer-to-peer ask surface; run it in background execution:

```bash
flint orbh message request <targetId> "<question>" [--timeout <s>]
flint orbh message request --cancel <requestId>
flint orbh message respond <requestId> "<answer>"
```

## Rooms

```bash
flint orbh room create <name> [--topic "<t>"]
flint orbh room list
flint orbh room join <room> [--notify all|mentions|mute]
flint orbh room leave <room>
flint orbh room post <room> "<text>"
flint orbh room read <room> [--since-cursor] [--no-advance]
flint orbh room context show <room>
flint orbh room context append <room> "<text>"
flint orbh room context edit <room> --search "<old>" --replace "<new>"
```

Rooms outlive participants and carry a message stream plus revisioned context. Subscription policy controls whether room activity is Page-worthy: `all`, mentions only, or mute. A subscribed awaiting session wakes on qualifying room activity through the same wake predicates as everything else. Own posts/edits do not wake the author.

`room read --since-cursor` renders messages after this session's subscription cursor — the normal incremental read. `--no-advance` reads without advancing the cursor.

## Interrupt, Respond, and Kill

```bash
flint orbh interrupt <targetId> "<text>"
flint orbh respond <id> "<text>"
flint orbh kill [id] [--force]
```

`interrupt` is explicit escalation for a working headless/subagent: record the message, terminate the live run, and resume with an interrupt digest. Against an awaiting target it behaves as a wake; against a terminal target it only queues unless explicitly revived by the appropriate surface. `respond` returns blocking `ask` input in place or resumes a deferred requester. `kill` terminates the run and records session abandonment, so a collector resolves as `abandoned`; kill/interrupt paths do not trigger un-returned re-prompts.

**Before `kill`, check the target for live descendants.** Run `flint orbh peek <id>` and read the `Subagents:` line (`N live · M direct`). `kill` lists live descendants and refuses to kill the target while they run. Use `--force` to override this guard. A forced kill stops only the target session and its process group. Child sessions continue to run in their own process groups. A killed manager cannot collect their results. Its awaiting children can still wake through other sources, such as their own children or jobs. Do not decide that a session is idle from `duration` or `updated`: `duration` counts from the start of the session, and delivery health checks change `updated` about every 5 minutes.

## Lanes: an Orchestrator and Its Lane Tabs

A lane is a long-lived interactive session in its own Obsidian tab. An orchestrator session opens lanes and gives one task at a time to a lane. A human works with the lane in its tab and reviews the work. Use lanes for a long list of similar tasks that each need a human review, for example many UI changes of one web app (NUU Orbh Task 749).

```bash
flint orbh lane start <count> [--target <runtime/profile>] [--account <name>] [--party <handle>] [--json]   # the orchestrator: open <count> lane tabs (no focus)
flint orbh lane add <session> [--orchestrator <session>] [--party <handle>] [--json]   # make a session that exists a lane (no launch, no kinship record)
flint orbh lane assign <lane|next> "<task>" [--task-file <path>] [--force] [--orchestrator <session>] [--json]   # give one task
flint orbh lane done [<lane>] [--note "<text>"] [--orchestrator <session>] [--json]   # the human in the lane tab (!flint orbh lane done), or the orchestrator with a lane
flint orbh lane list [--orchestrator <session>] [--json]           # from the orchestrator or from a lane
flint orbh lane focus <lane>                                       # bring the tab of a lane to the front
```

- **`lane start` needs an orchestrator in an Obsidian tab.** It refuses outside a session, when the session has no attached Obsidian binding, and when no Obsidian manager serves the vault. Each lane opens through the manager of the vault with a pre-allocated session id and no focus. The default target and account are those of the orchestrator. A later `lane start` adds lanes with the next numbers.
- **The layers.** A lane of `lane start` is a kinship child of the orchestrator (rite spawn, relation child) with no `for` parent: it is not a dispatch, so it is not in `DISPATCHES`, and nobody collects it. All lanes of one orchestrator are members of one party (default handle `lanes-<first 8 characters of the orchestrator id>`), founded by the orchestrator session.
- **A lane is a managed session of its orchestrator.** `lane start` and `lane add` write the placement `managed` of the orchestrator, `via lane`. `list`, `active`, and the cockpit show the lane under the orchestrator, and the Page of the orchestrator counts it in its `MANAGED` block. A lane from before this build has the derived `managed` placement (from its origin). A failed placement write keeps the lane and prints one warning.
- **`lane add` of a subsession keeps it a subsession.** Its placement stays `sub` of its manager, and the dispatch obligation stays. The warning names `flint orbh promote <id> --managed`, then `flint orbh manage <id> --session <orchestrator>`.
- **`--orchestrator <session>`** on `add`, `assign`, and `done` names the orchestrator. A person with no session gives it, for example from the tab Live V2 of the cockpit. A session can give only itself (else `lane-not-orchestrator`). With no option and no session, the verb refuses and names the option. With `--orchestrator`, a person can name a lane by its number.
- **The state.** The interface key `lane` of each lane session holds one JSON value: the orchestrator, the party, the number, the state (`idle` or `working`), the task, the last task, and the count of tasks done. The key `lanes` of the orchestrator holds the party. Each state write is a guarded write of the whole value, so two `assign next` calls never take one lane.
- **`assign`** sets the lane to working and sends the task as a message that starts with `LANE TASK`. `next` takes the idle lane with the lowest number. With no idle lane, it refuses (`lane-none-idle`): the orchestrator keeps the task until a `LANE DONE` message comes. A working lane refuses a second task unless `--force`.
- **`done` closes nothing.** In a lane, the human runs `!flint orbh lane done`: the `!` runs the command in the shell of the lane, where `ORBH_SESSION_ID` is set. The lane becomes idle, keeps the task as its last task, and the orchestrator gets one message that starts with `LANE DONE`. The lane session keeps its context for the next task. A done of an idle lane sends nothing. When the orchestrator marks a lane done, the lane gets the message.
- **A lane agent does not mark its own task done.** Its first prompt tells it to wait for the human, and to send a message to the orchestrator only when it is blocked. When the context of a lane fills, the lane compacts as any interactive session: the lane keeps its session id, so it stays the same lane.
- Lanes outside Obsidian are not in this build. `lane add` makes any session a lane, with no launch.

## Cheap One-Shots and Mode Changes

```bash
flint orbh ping [<runtime/profile>] "<prompt>" [-c <predecessorId>]
flint orbh switch interactive|headless [id] [--force] [--here|--no-launch] [--await|--resume "<prompt>"]
flint orbh fork [<runtime/profile>] ["<prompt>"] [--session <id>] [--compact] [--attach] [--account <name>] [--model <model>]
flint orbh fork --parallel <n> [--prompt-file <file>]… [--fleet <handle>] ["<prompt>"]
```

- **`ping`** runs one unattended inference turn and prints its returned string. When you want a single answer and not a managed child, this is far cheaper than a full `request` dispatch. `-c <predecessorId>` continues a returned ping in a new spool.
- **`switch`** is the mode-transition primitive: it ends the **run**, not the session, flips the durable mode, and relaunches in the other harness shape with a synthetic pickup prompt. `switch interactive --no-launch` starts nothing: it prints the command that opens the session, and the session keeps its retention state (a parked session stays parked until that command starts its next run). It exists because awaiting means different things on each side — headless awaiting is *push* (the orchestrator sweep resumes you), interactive waiting is *pull* (a live pane, and the human is the waiter). Flags are direction-exclusive: `--force`/`--here`/`--no-launch` are interactive-only, `--await`/`--resume` are headless-only and mutually exclusive. `switch interactive --force` **takes a subagent out from under a live collector** — the dispatcher is not left hanging: it receives a liveness notice and its wait settles with the `adopted` verdict. This is not the place verb `flint orbh adopt`.
- **`fork`** is different in kind: it creates a **new detached interactive session** seeded from the source's conversation transcript. The source is untouched and keeps running, and its obligations stay with it. `--compact` seeds the fork with a distilled `HANDOFF_ARTIFACT_V1` seed of the source, not its whole transcript. `--parallel <n>` makes N forks with the same context. A fork is in no wisp, also when its source is in a wisp: a wisp has one session. The full rules are in [[dev-knw-foh-identity]] § Fork and Parallel Fork. Contrast `compact handoff --into`, which relaunches the *same* session id ([[dev-knw-foh-compaction]]).

Durable coordination objects — stations, workers, orb agents, cron schedules — are in [[dev-knw-foh-machinery]].
