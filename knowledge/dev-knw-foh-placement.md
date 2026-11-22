---
description: "Placement — where a session stands now in relation to one other session: the three levels (wisp, session, subsession), the four layers, the placement record and the derived placement, the mirror rule, who can move a session, the place verbs (promote, adopt, manage, release, move, placement) with their records and examples, the collector outcome placed, the hand verbs (share, give, and the changes of consume), wisp join and wisp leave, the rites that write a placement and the lanes, the placement notices, the views, the rites in progress, the tab Live V2 of the cockpit, and reclaim"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
orbh-fleet: placement-1123
---

# Knowledge: Placement

This file tells you where an Orbh session stands now, how it moves, and how a session sends context or work to a session that exists. Read it before you run `flint orbh promote`, `adopt`, `manage`, `release`, `move`, `share`, `give`, `wisp join`, or `wisp leave`.

The design is in NUU Orbh Notepad 111 (# 5 and # 6) and its build contract, "Placement and Handoff Contract" (P0 to P12). Task `jn73xd87` built it (fleet `placement-1123`). Where a node came from is in [[dev-knw-foh-kinship]]. What a node belongs to (its fleet and its parties) is in [[dev-knw-foh-membership]]. The wisp and the consume are in [[dev-knw-foh-identity]].

> [!warning] Deployed on 2026-11-23: check the build first
> The CLI has these verbs from the build `0a853c63e` of 2026-11-23. An older CLI has no `promote`, `manage`, `release`, `move`, `placement`, `reclaim`, `share`, `give`, `wisp join`, or `wisp leave`, and its `adopt` is the process verb that is now `reclaim`. Run `flint orbh <verb> --help` first: when the CLI of your machine does not list a verb, do not use it.
> **Do not run `wisp leave` on a real store before each process runs the new build:** the CLI bundle, the Flint server, the orchestrator, and each process manager. An older build ignores the event `wisp.left` (§ Wisp Join and Wisp Leave). `flint orbh orchestrator status` shows the build of the orchestrator, and its column BUILD shows `stale` for each registered process of an older build. A process that started before the deploy can run the older build until it starts again.

## The Three Levels

| Level | Name | What it is | Does it owe a result? |
|---|---|---|---|
| 1 | **wisp** | A named identity with a purpose. It runs no harness, and it holds sessions. | No |
| 2 | **session** | A full agent with its own row. | No |
| 3 | **subsession** | A session that a session dispatched, or that a manager adopted. | Yes: it owes each result to its manager |

- **A session of a wisp** is a session with the `wispId` of the wisp. The old doctrine said "sub-session" for it. Do not use "sub-session" in new text. Use "subsession" only for level 3.
- The code says "subagent" and `mode: subagent` for a subsession.
- **A manager** is the session that a `sub` or a `managed` session stands under.
- **A process manager** is the process that runs the harness of an interactive session. The code calls it "manager" too. This file says "process manager" for it.
- **The work parent** is `parentSessionId`: the session that collects the results of a subsession. It is the manager of a `sub` placement, and it can move.

## The Four Layers

| Layer | Its question | Can it change? | The records |
|---|---|---|---|
| **Identity** | Who does the node act as now? | Yes | `wispId`, and the `as` of `flint address me` |
| **Kinship** | Where did the node come from? | No. A rite writes it one time. | `kinOrigin` and its parent side ([[dev-knw-foh-kinship]]) |
| **Placement** | Where does the session stand now, in relation to one other session? | Yes. The history stays. | `metadata.placement` and `metadata.placementHistory` |
| **Membership** | What does the node belong to now? | Yes. The history stays. | The fleet stamp and the party spools ([[dev-knw-foh-membership]]) |

A simple test: a fact of kinship is true for all time. A fact of placement or of membership is true for a period. A fact of identity is true now.

**The base rule stays: context copies, obligations move.** An obligation never has two owners. A place verb moves the dispatch obligation of a subsession with the subsession. A share copies context and moves nothing. A give moves nothing until the target consumes the source.

## The Placement Record

A session keeps its placement in `metadata.placement`. Only the placed session has the record. The manager has no list: a reader finds the sessions under a manager from the session summaries.

| Relation | Meaning | `of` |
|---|---|---|
| `sub` | A subsession: it owes its results to the manager | The manager |
| `managed` | It stands under the manager and owes no result. A lane is a managed session. | The manager |
| `sibling` | It stands beside a session, at the same depth | The session that it is beside |
| `free` | It has no placement | Absent |

```json
"placement": { "relation": "sub", "of": "e8b27c78-5ab0-456c-9c1e-2515d3c3e927", "since": "2026-11-22T15:42:34.196Z", "via": "adopt", "by": "e8b27c78-5ab0-456c-9c1e-2515d3c3e927" }
```

- **`via`** names the action: `spawn`, `fork`, `lane`, `promote`, `adopt`, `manage`, `release`, `move`, `consume`, or `give`. (`pass` is reserved: pass off is not built.)
- **`by`** is the session that ran the action. It is absent when a person ran it.
- **`placementHistory`** holds the past placements, oldest first, at most 50. Each entry adds `until`, `endedVia`, and `endedBy` (absent for a person). A past placement that the old records gave (a derived placement) has no `since`.
- **The readers never stop on a bad value.** They ignore a value of a bad shape.

### The Derived Placement

A session from before this build has no stored placement. The readers then derive one:

1. **A stored placement wins.** A stored `free` means free: no rule derives a placement for that session.
2. `parentSessionId` is set: `sub` of that session. A plain dispatch child is a derived `sub`.
3. Else, `kinOrigin` has the rite `spawn`, the relation `child`, and exactly one parent of the kind `session`: `managed` by that session. This is a lane of `lane start`, and a session of `flint orbh i --child-of`.
4. Else: free.

The views mark a derived placement: `from the old records` (`peek`, `kin`) and `(no record)` for a derived free (`kin`).

### The Mirror Rule

- **After each placement write, `parentSessionId` is the `of` of the placement when the relation is `sub`, and `null` in each other case.** Thus each old use of `parentSessionId` stays correct: the collapse of the rows of subsessions, the wake of a manager for the result of a child, the kill guard, and the counts.
- **Into `sub`:** the mode becomes `subagent`, and the prompt flavor becomes `subagent`.
- **Out of `sub`:** the mode becomes `headless` (when it was `subagent`), and the prompt flavor becomes `peer`. An interactive session stays interactive.
- **The stored ancestry** (`orbhAncestry`: `rootSessionId` and `depth`) is written again for the session and for each subsession under it. Into `sub` of M: the root of M, and the depth of M plus 1. Out of `sub`: the session is its own root, at the depth 0. The result counts these sessions in `ancestryUpdated`.
- **The origin is kept at the first write.** At the first placement write of a session (no stored placement and no history), a session with no `kinOrigin` gets its derived origin as a stored origin. At a later write, Orbh derives nothing, because `parentSessionId` can then be the mark of an adopt.
- **A write that stopped is completed.** A write can stop after it stored the placement (step 3) and before its last step. A step mark then shows it, and a later action completes it (§ A Write That Stopped: the Step Mark).
- **One placement lock of the store** covers the read, the checks (with the cycle check, the depth cap, and the fan-out cap), and the write of the placement. Thus two writers at the same time make no cycle.
- The fleet stamp does not change. The kinship records do not change after the first write.

### A Write That Stopped: the Step Mark

- **The mark.** The write of the placement (step 3) also stores `metadata.placementPending`: the old and the new placement, `via`, `by`, the session that holds the obligation (`holder`), and the steps that are done (`done`). The writer clears the mark only when each later step succeeded: the ancestry, the obligation, the collector, and the notices. A failed notice step keeps the mark, and the warning names `flint orbh placement <id> --complete`. The readers of the placement ignore the mark.
- **Who completes it:**
  - **Each place verb** first completes a stopped write of each session that it names (`release --self`: of the caller). It then prints one line: `completed: session 80c65fc9 (Sub B) · a stopped write is complete now (via promote · was sub of be860fc5 · now sibling of be860fc5) · obligation: cleared on be860fc5`. When the completed write gives the placement that the verb asks for, the verb prints `unchanged: … The stopped write is complete now: session 80c65fc9 is sibling of be860fc5.` and exits 0.
  - **`flint orbh placement <id> --complete`** completes the write and changes nothing more. With no mark, it prints `completed: nothing: the session has no write that is not complete`.
  - **The turn end of the placed session** (`flint orbh session return`) completes its own mark before Orbh records the result. Thus the result of a subsession goes to the manager that the placement names. A failure there is one warning with the `--complete` command, and the return continues.
  - A person, the session itself, the actor of the write, and the old or the new manager can complete it. Each other session needs the authority of its own request first (`placement --complete` refuses it with `not-authorized`).
- **How to see it:** `flint orbh placement <id>` has the line `pending: a write is not complete (via promote · was sub of be860fc5 · now sibling of be860fc5 · since …) · next: flint orbh placement <id> --complete`, and `--json` has `pending`. The Page of the session has the line `PLACE  ⚠ a placement write is not complete (…) · next: flint orbh placement <id> --complete` ([[dev-knw-foh-page]]). A place verb that ends with an error and leaves the mark says `The placement write stopped after step 3, and it is not complete.` and names the same command.
- **A complete write gets no repair.** A second run of the same request after a complete write is `unchanged`, and it writes nothing.
- **For a short time after a stop**, the obligation can be on the old manager, on the two managers, or on none. The mark is the record that repairs it. A repair records no obligation for a run that the manager collected already.

### The Tree Parent and the Siblings

- **The tree parent** of a `sub` or a `managed` session is its manager. The tree parent of a `sibling` is the tree parent of the session `of` (the same depth). A free session is a root.
- **Siblings are derived:** two sessions with the same manager, or a session with a `sibling` placement and the session `of`. The kinship siblings ([[dev-knw-foh-kinship]] § Siblings) stay as they are. They are a different fact.

## Who Can Move a Session

The actor is the session of `ORBH_SESSION_ID`. With no `ORBH_SESSION_ID`, the actor is a person.

| Actor | Can do |
|---|---|
| A person | Each placement |
| The manager of the session | Promote it, release it, place it under itself in a different relation, and give it a `sibling` placement |
| The session itself | Release itself from a `managed` or a `sibling` placement. Give itself a `sibling` placement when it is free or has a `sibling` placement. It cannot change its own `sub` placement. |
| A different session | Place under itself a free session, a session with a `sibling` placement, or a session whose manager is closed. In each other case: `has-manager`, with the name of the manager. |
| The session that ran a rite | Give the new session of its `spawn` or `fork` a `sibling` placement (the session has no placement, and its `kinOrigin.by` is the actor) |
| A consumer | Place the children and the managed sessions of a source under itself, with `via consume` or `via give`, when it holds the live consume claim of the source, or the source has `consumedInto` with the consumer |

A session actor can place a session only under itself, beside a session, or free. Only a person places a session under a third session.

### The Refusals

Each refusal changes nothing. A refusal prints `refused: session <id> · <code>: <text>` and a line `Next: <command>`, and the command exits 1. For example, `has-manager` gives `Next: flint orbh message send <manager> "<text>"`, `cycle` gives `Next: flint orbh placement <id>`, and `not-authorized` gives a message to the session that can do the move, or `flint orbh placement <id>`.

| Code | When |
|---|---|
| `not-found` | The session or the session `of` is not in the store of the caller |
| `other-store` | The session `of` is in a different space of the store |
| `self` | A session placed in relation to itself |
| `cycle` | The session is above the session `of` in the placement tree |
| `closed` | A `sub` or a `managed` placement of a closed session, or under a closed manager |
| `orb-agent` | A `sub` placement of a session that backs an orb agent. Next: `manage` |
| `interactive` | A `sub` placement of an interactive session. Next: `manage` |
| `depth-cap`, `fan-out-cap` | A `sub` placement that passes the depth cap (5) or the fan-out cap (16) of a dispatch tree |
| `claimed` | The session has a live consume claim of a different consumer |
| `is-a-sub` | `manage` or `release` of a subsession. Next: `promote <id> --managed` or `promote <id> --free` |
| `not-a-sub` | `promote` of a session that is not a subsession. Next: `flint orbh release <id>` (a managed or a sibling session), or `flint orbh placement <id>` (a free session) |
| `not-authorized`, `has-manager` | The actor cannot do this move (the table above) |
| `changed` | The placement changed between the read of the verb and the lock. `promote` and `move` pass the placement that they read (`expect`). Next: `flint orbh placement <id>`, then run the verb again. |
| `adopt-needs-manager`, `manage-needs-manager` | A person ran `adopt` or `manage` with no `--session <manager>`. Next: `flint orbh adopt <id> --session <manager>` |

A request that gives the placement that the session has already is not a refusal. It prints `unchanged: session <id> (<title>) · Session <id> is already <placement>. Nothing changed.`, and it exits 0.

## The Place Verbs

```bash
flint orbh promote <session> [--managed | --free] [--reason "<why>"] [--json]
flint orbh adopt <session>… [--session <manager>] [--reason "<why>"] [--json]
flint orbh manage <session>… [--session <manager>] [--reason "<why>"] [--json]
flint orbh release [<session>…] [--self] [--reason "<why>"] [--json]
flint orbh move <session> (--under <manager> [--sub] | --beside <session> | --free) [--reason "<why>"] [--json]
flint orbh placement [<session>] [--complete] [--json]
```

- **The output** has one line for each session (the old and the new placement), then one line with the outcome of the obligation and the next command.
- **`--json`** gives `{ ok, results, refusals, unchanged, completed }`. `completed` is always there: it is a list of the stopped writes that the verb completed first, and it can be empty. Each item of `results` is `{ sessionId, from, to, obligation, obligationHolder?, ancestryUpdated }`. `obligationHolder` is there when the writer cleared or moved an obligation. `from` and `to` are null for free. `obligation` is `none`, `moved`, `cleared`, or `created`. Each item of `refusals` is `{ sessionId, code, message, next? }`. A refusal of the whole command (for example `adopt-needs-manager`) has `sessionId: null`. Each item of `unchanged` is `{ sessionId, message }`. The command exits 1 when it has a refusal.
- **Each verb also takes `--orb-root <dir>`**, as each Orbh verb does.

### Promote

- **When:** a subsession must continue with no result owed, for example a review that becomes a peer of its manager.
- **Command:** `flint orbh promote <session>` gives a `sibling` placement beside the former manager. `--managed` keeps it under the former manager as a managed session. `--free` makes it free.
- **Records:** the placement with `via promote`. The obligation of the manager for this session is cleared, with its claims and its child watch. The mode becomes `headless` (when it was `subagent`). The subsessions of the promoted session stay under it.
- **Example:**

  ```
  $ flint orbh promote 8efdfbd6-…
  promoted: session 8efdfbd6 (Sub S) · was sub of f656bb19 · now sibling of f656bb19
  obligation: none · next: flint orbh message send 8efdfbd6 "<text>"
  $ flint orbh promote dbff64ce-… --managed
  promoted: session dbff64ce (Free F) · was sub of f656bb19 · now managed of f656bb19
  obligation: cleared on f656bb19 · next: flint orbh message send dbff64ce "<text>"
  ```

  `obligation: none` means that the manager had no dispatch obligation for the session.
- The skill: [[dev-sk-foh-promote_session]].

### Adopt

- **When:** a session must owe its results to a manager, for example a peer whose work a manager now collects.
- **Command:** `flint orbh adopt <session>… [--session <manager>]`. The manager is `--session`, else the caller. A person must give `--session`.
- **Records:** the placement `sub` with `via adopt`, `parentSessionId` = the manager, the mode `subagent`, and the ancestry. The manager gets a dispatch obligation for the session and a child watch. The anchor of the obligation is the open run of the session, else the run after its last run.
- **Example:**

  ```
  $ flint orbh adopt dbff64ce-… --session f656bb19-…
  adopted: session dbff64ce (Free F) · was free · now sub of f656bb19
  obligation: created on f656bb19 · next: flint orbh wait dbff64ce
  $ flint orbh adopt dbff64ce-…
  refused: adopt-needs-manager: Give --session <manager>. To take back a harness whose process manager died: flint orbh reclaim <id>.
    Next: flint orbh adopt dbff64ce-… --session <manager>
  ```

- An interactive session refuses with `interactive`, and an orb agent with `orb-agent`: use `manage`.
- The skill: [[dev-sk-foh-adopt_session]].

### Manage

- **When:** a session must stand under a manager and owe no result, for example an interactive session that an orchestrator coordinates.
- **Command:** `flint orbh manage <session>… [--session <manager>]`. The same rule for `--session` as `adopt`.
- **Records:** the placement `managed` with `via manage`. `parentSessionId` stays null. No obligation is made.
- **Example:**

  ```
  $ flint orbh manage c126bcf9-… --session f656bb19-…
  managed: session c126bcf9 (Interactive I) · was free · now managed of f656bb19
  obligation: none · next: flint orbh message send c126bcf9 "<text>"
  ```

- A subsession refuses with `is-a-sub`: run `flint orbh promote <id> --managed`.
- The skill: [[dev-sk-foh-manage_session]].

### Release

- **When:** a managed session or a sibling must stand alone.
- **Command:** `flint orbh release <session>…`, or `flint orbh release --self` in the session itself.
- **Records:** a stored `free` placement with `via release`.
- **Example:**

  ```
  $ ORBH_SESSION_ID=c126bcf9-… flint orbh release --self
  released: session c126bcf9 (Interactive I) · was managed of f656bb19 · now free
  obligation: none · next: flint orbh message send c126bcf9 "<text>"
  ```

- **A subsession refuses.** For its manager or a person, the code is `is-a-sub`, with `Next: flint orbh promote <id> --free`.
- **`release --self` of a subsession refuses with `not-authorized`.** A subsession cannot change its own placement, also not with `promote`. Ask its manager or a person to promote it:

  ```
  $ ORBH_SESSION_ID=3ed17a45-… flint orbh release --self
  refused: session 3ed17a45 · not-authorized: Session 3ed17a45 cannot change its own subsession placement. Ask its manager 906997a5 or a person to promote it.
    Next: flint orbh message send 906997a5-… "<text>"
  ```
- The skill: [[dev-sk-foh-release_session]].

### Move

- **When:** one form for each placement, as the tab Live V2 uses it.
- **Command:** `flint orbh move <session>` with one of: `--under <manager>` (managed), `--under <manager> --sub` (a subsession), `--beside <session>` (a sibling), or `--free`.
- **`via`:** `move`, except that a move out of `sub` is `promote`, and a move into `sub` is `adopt`. A move of a subsession with `--beside` or `--free` is a promote.
- **Example:**

  ```
  $ flint orbh move e8b27c78-… --beside f656bb19-…
  moved: session e8b27c78 (Peer P) · was free · now sibling of f656bb19
  obligation: none · next: flint orbh message send e8b27c78 "<text>"
  $ flint orbh move 05f8948f-… --under f656bb19-… --sub
  moved: session 05f8948f (Worker N) · was free · now sub of f656bb19
  obligation: created on f656bb19 · next: flint orbh wait 05f8948f
  ```

### Placement (the Read)

`flint orbh placement [<session>]` shows the placement of a session (default: the caller), the last 10 entries of its history, and the sessions under it by relation. It writes nothing. A write that is not complete shows on a `pending:` line. `--complete` first completes that write, then shows the placement. `--json` gives `{ ok, session: { id, title }, placement, stored, pending, history, historyCount, under }`: `placement` is the effective placement (null for free), `stored` is the stored record (or null), and each item of `under` is `{ sessionId, title, workState, placement }`.

```
$ flint orbh placement 8efdfbd6-…
session 8efdfbd6 (Sub S)
placement: sub of e8b27c78 (Peer P) · since 2026-11-22T15:42:34.196Z · via adopt · by session e8b27c78
history: 2
  2026-11-22T15:42:02.388Z → 2026-11-22T15:42:10.835Z · sub of f656bb19 · via spawn · ended via promote by a person
  2026-11-22T15:42:10.835Z → 2026-11-22T15:42:34.196Z · sibling of f656bb19 · via promote · ended via adopt by session e8b27c78
under it: 0 subsession(s) · 0 managed · 0 sibling(s)
$ flint orbh placement f656bb19-…
session f656bb19 (Manager M)
placement: free
history: 0
under it: 1 subsession(s) · 1 managed · 1 sibling(s)
  sub      05f8948f  working     Worker N
  managed  216bbec9  working     Lane L
  sibling  e8b27c78  working     Peer P
```

### The Obligation of a Subsession

The writer moves the dispatch obligation with the subsession:

The obligation line names the session that held the record: `obligation: cleared on <holder>` or `obligation: moved from <holder> to <manager>`. The holder is the old manager. For a child of a consume from before this build, it is the consumer: Orbh follows `consumedInto` of the old manager (at most 4 steps), and the consumer also gets the message from `orbh:placement`.

| Move | What happens to the obligation |
|---|---|
| `sub` of M1 to `sub` of M2 | M2 gets the obligation with the anchor of the holder. When the holder has no record, M2 gets a new one. The line says `moved from <holder> to <M2>` in both cases. |
| Out of `sub` | Orbh clears it on the holder, with the claims and the child watch (`cleared`) |
| Into `sub` from a different relation | The manager gets a new one (`created`) |
| Each other move | `none` |

### The Collector Outcome `placed`

A collector of the old manager that waits for the session ends with the outcome `placed` when the session leaves the `sub` placement under that manager. `flint orbh wait` prints the new placement and exits 1:

```
● 24d1c809 · placed
Session 24d1c809 is no longer your subsession: it is now sibling of 7f872991. It owes no result to you. Do not wait for it again. Next: flint orbh message send 24d1c809-… "<text>"
```

- `placed` discharges the obligation of the collector, because the writer cleared or moved the obligation already (`adopted` and `pending` do not discharge it). `wait` exits 1, as for `adopted`. Do not wait for that session again.
- **After a promote, the old manager cannot wait on the session as a peer.** Each later `flint orbh wait <id>` of the old manager ends at once with `placed` (exit 1): it does not wait for a later result. Only a result that is there already on the run of the wait comes first. To work with the session, send it a message. To collect its results again, adopt it again (`flint orbh adopt <id>`).
- Orbh reads `placed` from the stored placement and the history of the child: the history has a `sub` placement under the collector, and the placement now is a different one. Thus a `wait` on a peer with a sibling placement does not end at once.
- A `request` with no `-q` shows the result box `Request placed` with the new placement and the next command. A dispatcher that collects over the HTTP route of the Flint server also settles as `placed`.

## The Hand Verbs

### Share: Send Context

```bash
flint orbh share <target> "<topic>" [--session <source>] [--file <seed file>] [--account <name>] [--json]
```

- **A share sends one seed of the context of a source to a session that exists.** The seed is the seed of a birth (`HANDOFF_ARTIFACT_V1`, `purpose: seed`, `for: <topic>`). No obligation moves: the source and the target continue.
- **The source** is `--session <source>`, else the caller. A person must give `--session`.
- **With `--file`:** Orbh checks the file as the seed of a birth: the form, the head (`source` must be the source, and `for` must be the topic), and each FILES path. A bad seed refuses with `seed-failed`.
- **With no `--file`, when the caller is the source and has an open run:** the share refuses with `seed-needed`. It prints the seed contract, a draft path in the scratch folder of the caller (`share-seed-draft-<target id>.md`), and the command with `--file`. Write the seed there, then run that command.
- **With no `--file`, in each other case:** the seed turn of a birth runs on the source (a ping that resumes its native conversation, under the seed lease of that conversation). When the source cannot run its seed turn, or the turn fails, a distiller writes the seed from the transcript or the record (`writtenBy: reconstructed`). The distiller is a real model call on the profile of the source. `--account` selects its account.
- **The seed** goes to `<target spool>/scratch/share-seed-<source id>-<UTC stamp>.md`. The target gets one message from `orbh:share`. The message names the topic, the source, the path, and the writer, and it says: "A seed is a set of claims to check, not facts."
- **Records:** `relations.sharedTo` on the source (`{ sessionId, at, topic, seed }`) and `relations.sharedFrom` on the target (the same, with `writtenBy`). Each list keeps the newest 50 entries. The lineage route has a `share` edge (source to target) with `?placement=1`.
- **Refusals:** `not-found`, `other-store`, `self`, `closed` (the target is closed), `seed-needed`, `seed-failed`, `topic-required`, and `topic-too-long`.
- **Example:**

  ```
  $ flint orbh share 2f2eb0de-… "The parser of the lane" --session 78990192-… --file seed.md
  shared: session 78990192 (Source G) → session 2f2eb0de (Target T) · topic "The parser of the lane"
  seed: <orbRoot>/spaces/local/spools/2f2eb0de-…/scratch/share-seed-78990192-…-20261122T154417Z.md · written by self
  message: sent to 2f2eb0de from orbh:share · no obligation moved
  next: flint orbh peek 2f2eb0de
  ```

- The skill: [[dev-sk-foh-share_context]].

### Give: the Reverse of Consume

```bash
flint orbh give <target> [--session <source>] [--json]     # make the offer
flint orbh give handoff [--json]                             # the source: check its handoff, tell the target, end the turn
flint orbh give cancel [--session <source>] [--json]
flint orbh give decline <source> "<reason>" [--json]         # the target
flint orbh give status [<session>] [--json]
```

- **A give is an offer of all the work of a source to one target.** The obligations move only when the target consumes the source. Until then, the source owns each obligation.
- **The offer** is the key `offer` of the slice `core:consume` of the source: `{ toId, at, by?, state, handoff?, writtenBy?, declinedReason?, declinedAt? }`. `state` is `offered` or `declined`. A source has at most one offer. A declined offer is not open: a new give replaces it.
- **The source gives itself** (the caller is the source): `give <target>` records the offer and prints the consume handoff contract with the fixed path `<source spool>/scratch/consume-handoff-<target id>.md`. The source writes the handoff there and runs `flint orbh give handoff`. That turn-ending verb checks the handoff, stores its path in the offer, sends the target the offer message, and ends the turn as awaiting. A refusal keeps the turn alive: fix the handoff and run it again. A session with no open turn refuses with `no-turn`.
- **A person or a manager gives a source** (`--session <source>`): the verb records the offer and sends the target the offer message at once. The consume of the target then asks the source for its handoff in the usual handoff turn.
- **The offer message** comes from `orbh:give`: `GIVE OFFER from session <id> ('<title>'): <source id> offers all its work to you. To accept: flint orbh consume <source id>. To decline: flint orbh give decline <source id> "<reason>".`
- **The accept is a consume** (§ The Changes of Consume). Only the target can consume a source with an open offer.
- **`give decline`** (the target only) sets the state `declined` with the reason, and sends the source a message (`GIVE DECLINED …`). The source keeps each obligation.
- **`give cancel`** removes the offer. The source, its manager, or a person can cancel. When the offer was open, the target gets a message (`GIVE CANCELLED …`).
- **`give status`** shows the offer of a session as a source, and the open offers to it as a target, with the accept and the decline commands. An offer whose target is closed, consumed, or not in the store shows as `stale`, with the cancel command.
- **Refusals of `give`:** `not-found`, `other-store`, `self`, `orb-agent`, `consumed-already`, `claimed` (a live claim of a different consumer), `closed` (the target), `offer-open` (a different offer is open: cancel it first), and `not-authorized` (a session that is not the source or its manager). Also: `no-offer`, `not-the-target`, `handoff-invalid`, `reason-required`, `changed`, and `no-turn`. A second give of the same open offer prints `Nothing changed` and exits 0.
- **Example:**

  ```
  $ flint orbh give 2f2eb0de-… --session 78990192-…
  offered: session 78990192 (Source G) offers all its work to session 2f2eb0de (Target T)
  The obligations move only when 2f2eb0de consumes 78990192. Until then, the source owns each obligation.
  message: sent to 2f2eb0de from orbh:give
  next: flint orbh give status 78990192-…
  $ flint orbh give status 2f2eb0de-…
  session 2f2eb0de (Target T)
  offer: none
  offers to this session (1)
    - from session 78990192 (Source G) · offered since 2026-11-22T15:44:41.041Z · no handoff yet · accept: flint orbh consume 78990192-… · decline: flint orbh give decline 78990192-… "<reason>"
  ```

- The skill: [[dev-sk-foh-give_session]].

### The Changes of Consume

`flint orbh consume` ([[dev-knw-foh-identity]] § Consume) has these changes:

1. **A moved child becomes a subsession of the consumer.** After its dispatch obligation moves, Orbh places the child `sub` of the consumer (`via consume`). `parentSessionId` is then the consumer, so the result of the child wakes the consumer. The old rule "the child keeps its `parentSessionId`" is no longer true. When the placement refuses (for example a closed child, or a child whose manager is a different session), the obligation still moves, and the report has a note: the result of the child does not wake the consumer, so collect it with `flint orbh wait <id>`.
2. **A managed session of a source moves to the consumer** (`managed` of the consumer, `via consume`). When the placement refuses, the session stays where it is, and the report has a note.
3. **A sibling placement to a source stays as it is.**
4. **The party memberships of a source do not move.** The report has one note for each party: `party <handle> (<name>): the source stays a member; a party membership does not move. To take part, run flint orbh party join <handle>`.
5. **A discarded source refuses** (`discarded`). The check reads the mark `orbhLifecycle.discardedAt` of today, and the two old forms.
6. **The accept of a give.** A source with an open offer is consumed only by its target. A different consumer refuses with `offered-to`, with the name of the target.
   - **The handoff of the offer.** The consume uses it with no handoff turn only when three things are true: the offer has a handoff that `give handoff` stored, the source does not run now, and no run of the source started after that handoff.
   - In each other case, the consume takes the normal path for the state of the source. It prints one line that says why.
   - Before the notice to a working source, the consume removes an old file at the handoff path. Thus an old handoff of a give does not count as the answer to the notice.
   - The consume removes the offer. `consumedInto` of the source gets `via: 'give'`. The placements of its children and of its managed sessions get `via give`.
   - **A stale offer.** An offer whose target is closed, consumed, or not in the store is stale. It does not stop a consume by a different session.
7. **A subsession with no open obligation stays.** A dispatch child of a source that has no record of a dispatch obligation on the source does not move. It stays a subsession of the consumed source: `placement: sub of 0d0cc7d8 (Source G) · from the old records`. Its manager is closed now, so a session can adopt it later: `flint orbh adopt <id>` then prints `obligation: moved from 0d0cc7d8 to b95f3200`.

```
$ ORBH_SESSION_ID=2f2eb0de-… flint orbh consume 78990192-…
consume · 78990192: the consumer wrote a handoff from the record (the session has no run)
consume · 78990192: consumed (consumed); 2 obligation(s) moved
## SOURCES
- 78990192 (Source G) · cannot-run · consumed · handoff reconstructed · 0 turn(s)
  - moved: dispatch 3661980b (Child K): collect it with `flint orbh wait 3661980b-…` · a sub of the consumer now
  - moved: managed session c126bcf9 (Interactive I): managed by the consumer now
```

The count of moved obligations includes each managed session that moved.

## Wisp Join and Wisp Leave

```bash
flint orbh wisp join <wisp> [--session <id>] [--json]
flint orbh wisp leave [--session <id>] [--reason "<why>"] [--json]
```

- **A session is in one wisp at a time.** The rule is not "one wisp for life".
- **`wisp join`** puts a session that is in no wisp into an active wisp. The wisp spool gets `wisp.joined` with `via: 'join'`. The session gets `wispId`, `wispAlias`, and `wispPurpose`. Its next run gets `ORBH_WISP_MEMORY_DIR`, and its title shows the wisp.
- **`wisp leave`** takes a session out of its wisp. The wisp spool gets `wisp.left { wispId, sessionId, at, reason?, by? }`. The entry of the session moves from `sessions` to `leftSessions` of the wisp, with `leftAt`, and stays there as history. The session loses `wispId`, `wispAlias`, and `wispPurpose`. Its next run has no `ORBH_WISP_MEMORY_DIR`, and its title shows its own topic. The session can then gain or join a wisp.
- **The last session can leave.** The wisp stays active with no session, and `wisp show` says so. The wisp keeps its state and its memory.
- **The refusals:** `in-a-wisp` (the session is in a different wisp; next: `flint orbh wisp leave`), `not-active` (a join of an ended or a consumed wisp), `not-in-a-wisp` (a leave of a session in no wisp), `not-found` (no such wisp), `session-not-found`, and `no-session` (no `--session` and no caller). A join of the wisp that the session is in already prints `Nothing changed` and exits 0. A leave is permitted in each state of the wisp, also ended or consumed.
- **Example:**

  ```
  $ flint orbh wisp join charting-etched-treeline --session 9a645bed-…
  Error: Session 9a645bed is in the wisp Aspiring Windless Seahorse (556f441d). A session is in one wisp at a time. Leave that wisp first. (in-a-wisp)
  next: flint orbh wisp leave --session 9a645bed-…
  $ flint orbh wisp leave --session 9a645bed-… --reason "The work moved to a different wisp"
  wisp left: session 9a645bed · wisp Aspiring Windless Seahorse (556f441d) · reason: The work moved to a different wisp
  wisp: active · 1 session
  The next run of the session has no ORBH_WISP_MEMORY_DIR.
  next: flint orbh wisp gain --session 9a645bed-…, or flint orbh wisp join <wisp> --session 9a645bed-…
  $ flint orbh wisp join charting-etched-treeline --session 9a645bed-…
  wisp joined: session 9a645bed · wisp Charting Etched Treeline (242f369e) · via join
  sessions: 2
  ```

- **An older build and `wisp.left`.**
  - The build before the placement build (`8b87421ed6ae`) parses an unknown event type as no event. Thus it ignores `wisp.left`, and it does not stop.
  - Its fold keeps the session that left in `sessions`.
  - A write to that wisp by an older build (a fork join, a kin link, a purpose, an end, or a consume) stamps that fold as the cache of the wisp.
  - The new build stamps the cache with `foldRevision 2`. It folds the log again when a cache has no revision or a lower one. Thus the new build still shows the correct members.
  - An older build still shows the session that left. An older `wisp gain` on that session can write the old wisp keys back.
  - The wisp index of the Flint server reads each fold revision. Thus it can show the members of an older cache until the next stamp.
  - **The rule: do not run `wisp leave` on a real store before each process runs the new build.** After the deploy, the first read of each wisp by the new build folds its log one time and stamps the cache again.
- The skills: [[dev-sk-foh-join_wisp]] and [[dev-sk-foh-leave_wisp]].

## The Rites That Write a Placement, and the Lanes

| Rite | The placement that it writes |
|---|---|
| A dispatch (`request`, `job run --agent`, `spawn session --child`, a worker) | None: the derived `sub` |
| `flint orbh i --child-of` | None: the derived `managed` |
| `spawn session --sibling` | `sibling` of the caller, `via spawn` |
| `fork`, and each fork of `fork --parallel` | `sibling` of the source, `via fork` (also a fork that the Flint server starts) |
| `lane start`, `lane add` | `managed` by the orchestrator, `via lane` |
| `spawn --independent`, a bare `launch`, `birth`, an embody (`spawn session --as`) | None: free |

- **A failed placement write does not undo the new session.** The rite prints one warning with the command that writes the placement later, for example `flint orbh move <id> --beside <caller>`. When the store has a part of the write, the warning says `written in part`, and the same command completes it.
- **`lane add` of a subsession keeps it a subsession.** The lane stays, its placement stays `sub` of its manager, and the dispatch obligation stays. The warning names the two commands that make it a managed session: `flint orbh promote <id> --managed`, then `flint orbh manage <id> --session <orchestrator>`.
- **`lane add`, `lane assign`, and `lane done` take `--orchestrator <session>`.** A person with no session gives it, for example from the cockpit. A session can give only itself as `--orchestrator` (else `lane-not-orchestrator`). With no option and no session, `lane add` refuses and names the option.
- **The lane record** (the interface key `lane`) does not change.

## The Placement Notices

- **Each placement write gives notices.** The moved session gets one (`You are now sub of e8b27c78 (via adopt, by session e8b27c78 (Peer P)). Before: sibling of f656bb19.`). The new manager gets one (`dbff64ce (Free F) is now your subsession (via adopt, by a person).`). The old manager gets one (`… is no longer a session that you manage: it is now free …`).
- **A session that leaves a `sub` placement:** the old manager gets a message from `orbh:placement` in place of the notice, because a manager that waits for that result must wake: `PLACEMENT NOTICE: 8efdfbd6 (Sub S) is no longer your subsession (sibling of f656bb19, by a person). It owes no result to you.` In a consume or a give, the old manager is the source that the consumer consumes: it gets a notice, not a message, so the transfer does not wake it.
- **The record** is in the slice `core:placement-notices` of the session: `{ id, event, about, aboutLabel, text, at, delivered }`. `event` is `placed`, `gained`, or `lost`.
- **A notice never wakes a session.** It is not a message. The Page shows each notice one time on a `PLACE  ✉` line and marks it delivered ([[dev-knw-foh-page]] § The PLACE Line and the MANAGED Block). With managed delivery, the manager sends a Page to a working session that has an undelivered placement notice, as for a party notice.

## The Views

All views read the placement with one reader. Thus the tree, the Page, `kin`, `inspect`, `peek`, and the cockpit agree.

- **The tree** (`flint orbh list`, `active`, the cockpit): a subsession and a managed session show under their manager. A sibling shows after the subtree of its session, at the same depth. In the tab Live, a root session with a `sibling` placement to a different root comes directly after the tree of that root (a ring of sibling placements keeps the ranked order). The rows of subsessions still collapse by `parentSessionId`. Each old session keeps its place.
- **The Page:** the `PLACE` line (a derived placement says `from the old records`), the `PLACE  ⚠` line of a write that is not complete, the `MANAGED` block, and the `PLACE  ✉` lines, after the `KIN` line ([[dev-knw-foh-page]]). The `MANAGED` block shows only on a session that has a record of a possible manager, so it can miss a managed session. `flint orbh placement <manager>` is the full read.
- **`flint orbh kin`:** the section `PLACEMENT` between `IDENTITY` and `KINSHIP`: the placement now, the last 5 entries of the history, and the sessions under the node (the count of subsessions, each managed session, each sibling). The KINSHIP trees draw no placement edge. The graph of `kin --json` has the placement edges.
- **Kinship follows the origin, not the placement.** For a session that a placement write changed, the `dispatch` edge of the lineage graph and the child counts of `kin` come from its stored origin, not from `parentSessionId`. Thus an adopt adds no kinship edge, and a promote removes none. A session that no verb moved keeps the views of before. A lane with a stored placement shows as before (a `spawn` edge).

  ```
  $ flint orbh adopt 12b7a8fb-… --session 906997a5-…      # Free F, with no origin
  $ flint orbh promote 4e2989a5-…                          # Child S, a dispatch child of M
  $ flint orbh kin 906997a5-…
    2 children · 0 siblings
    under it: 2 subsessions · 0 managed · 1 sibling
    ├─ dispatch → session 3ed17a45 · Sub A · working
    └─ dispatch → session 4e2989a5 · Child S · working
  ```

  Free F is a subsession of M now, but it is no kinship child of M. Child S stands beside M now, and it keeps its `dispatch` edge from its origin.

  ```
  PLACEMENT
    now: free (no record)
    under it: 1 subsession · 1 managed · 1 sibling
      managed  session 216bbec9 · Lane L · working
      sibling  session e8b27c78 · Peer P · working
  ```

- **`flint orbh inspect`:** the section "Placement" (Now, History, Under it). **`flint orbh peek`:** one `Place:` line (for example `Place:        managed of f656bb19 (Manager M) · from the old records`), and `placement` in `--json`. Both show only for a stored placement, a past placement, a derived `managed` placement, or (inspect only) a manager of managed sessions. The views of an old dispatch child do not change.
- **The lineage route** (`GET /orbh/lineage/:id`) gives the edge kinds `managed` (manager to session), `beside` (the session `of` to the sibling), and `share` (source to target) only with `?placement=1`. A client of today (Steel) gets the same answer as before. A bad value gives 400 `LINEAGE_PLACEMENT_INVALID`.
- **The kinship summary** has `placement` (with a label), `subs`, and `managed`.
- **The launch prompts do not change** in this build.

## Rites in Progress

The cockpit shows a rite that started and did not end. The reader takes the facts from the records of the session and of the other sessions:

| Kind | On | Source of the fact |
|---|---|---|
| `being-consumed` | A source | The key `claim` of the slice `core:consume` |
| `consuming` | A consumer | The reverse of the claims |
| `giving` | A source | The key `offer` of the slice `core:consume` (also a declined offer, with the state `declined`) |
| `offered` | A target | The reverse of the offers |
| `compacting` | A session | The compaction state of `[Compacting...]` |

`seeding` is not built: the seed lease of a birth or a share is a lock file, not a fact of the session record.

## The Tab Live V2 of the Cockpit

`flint orbh v --view live2` opens the tab Live V2. It is the second tab: Live, Live V2, All, Parked, Usage, Wisps. Only the OpenTUI renderer has it. For a store that is not the store of the Flint, put the option before `v`: `flint orbh --orb-root <store> v --view live2`. From source, with `ORBH_SESSION_ID` unset: `<fsrc.sh> orbh --orb-root <store> v --view live2`.

- **The rows** are the sessions of the tab Live, one row for each session, in the placement tree.
- **The person orders the rows.** No status and no time changes the order. A new row goes to the end of its level. `J` and `K` move the selected row down and up among the rows of its level.
- **The arrangement** stays for each Orb store, on this machine only: `<orbRoot>/spaces/local/cockpit/live2-arrangement.json` (the order, the folds, the group, and the time when the tab first saw each row). A row that leaves the live set keeps its place for 14 days.
- **`g`** changes the group: the tree, the wisps, the teams (fleets), or the parties.
- **A row shows** the work state, the title, and the marks: the placement (`sub`, `managed`, `sibling`), the wisp, the team with the role, each party, the lane (`L1 working: <task>`), and each rite in progress (`consuming ← 1`, `being consumed → 6fad0c8c`, `giving → 7ac1267d`, `offered ← c1a9a5f3`, `compacting`).
- **An action has two steps.** `a` opens the action menu: the relation actions (placement, hand, wisp, party, team, lane), then the row actions of today. An action that needs a second session starts a target step: move to the target row, then `Enter`. The view then shows the exact command, and `Enter` runs it. `Esc` cancels each step. `m` marks rows for an action on many rows. The status line shows the result, or the code and the text of a refusal.
- **The view runs each command as a person:** it removes `ORBH_SESSION_ID` from the environment of the command.
- **A running command continues after a tab change or a quit.** The command runs in its own process group, with its output in files under `<orbRoot>/spaces/local/cockpit/runs/`, and the cockpit never stops it. While it runs, the tab keys and `q` wait until it ends. When the tab shows again, it shows `running since <time>` or the result.
- **Manage and Release are not available for a subsession** (a `sub` row): the reason is `session <id> is a subsession. Promote it first.` The key of an action that is not available selects it, and the hint line shows `Not available: <reason>`.
- **"Lane: give a task" and "Lane: done"** use the orchestrator of the lane record (the interface key `lane`), not the manager of the row. After a release or a manage of a lane session, the two can differ.
- **Two cockpits keep the moves of both.** Each change reads the arrangement file again and writes only its own change, under a lock.
- **A consume from the view is a message.** The view sends the consumer `CONSUME REQUEST from a person: consume these sessions: <ids>. Run: flint orbh consume <ids>. Follow the workflow consume_sessions.` The agent of the consumer runs the consume, and the rows then show the rite in progress.
- **Share context** asks for the target, the topic, and an optional seed file. With a file, the view adds `--file <path>`. With no file, the seed turn of the source writes the seed, with the distiller as the fallback.
- **An action whose verb is not in the CLI** of the run shows as not available, with the reason.

## Reclaim

The old process verb `flint orbh adopt <id>` is now `flint orbh reclaim <id>`. It takes back control of a live harness whose process manager died: the capture, the Pages, and the run end start again. Its behaviour does not change, and its JSON keeps the key `adopted`. The collector outcome `adopted` and `flint orbh orchestrator launcher adopt` keep their names. `flint orbh adopt` is now a place verb.

## Not Built

- **Pass off** (`flint orbh pass`, a move of named obligations only) is not built. Do not use it.
- The rite kind `seeding` is not built.
- The output of `spawn session` does not show the placement of a sibling. Read it with `flint orbh placement <id>`.
- The CLI output and help still say "sub-session" in some places (for example `first sub-session:` of `spawn wisp`, and `live sub-session(s)` of an embody). That text means a session of a wisp.
