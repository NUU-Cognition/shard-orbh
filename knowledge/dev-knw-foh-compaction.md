---
description: "Self-compaction doctrine — the agent authors its own handoff (HANDOFF_ARTIFACT_V1, purpose compact) into scratch, CONTEXT occupancy via the Page, the 80% threshold, compact start/handoff/finish, in-place relaunch under a stable session id, the shard invocation stack after an Orbh compaction or a compaction of the harness, and the Orbh kernel with its [kernel-state] notice at compact finish and at resume"
orbh-sessions:
  - "[[411171be-587b-44fd-8c74-43f5700bb512]]"
  - "[[20c303b9-4b45-4e66-a13a-5e1a427f015a]]"
  - "[[b906e3ea-30d1-48f6-827a-89c5553e49c8]]"
  - "[[9eb39a19-e277-46e8-92af-127d080c3ed1]]"
  - "[[1d490a0f-e91e-4f57-930e-350f5cbd0f18]]"
  - "[[7becb153-fc6a-4037-a359-23744241a409]]"
  - "[[ec13c5bf-9eab-4982-b35a-cffc13d48950]]"
orb:
  - "@v1/nuucognition/session/9010418b-f6be-418d-8b5c-95dfff830c8a#flint/nuu-orbh"
  - "@v1/nuucognition/session/9dec72c8-9976-4f52-a467-adc0f1647f4d#flint/nuu-orbh"
  - "@v1/nuucognition/session/05c2d8ce-2f6d-4136-849f-cd3b89a9a26e#flint/nuu-orbh"
  - "@v1/nuucognition/session/1cfe2979-fbaf-49de-9156-0cbe70ee3ed3#flint/nuu-orbh"
  - "@v1/nuucognition/session/5dfde5a5-221a-4e1b-bddc-dad3cb23b976#flint/nuu-orbh"
  - "@v1/nuucognition/session/df8d8b0a-eb2e-4c12-9aa9-e13bafc193c1#flint/nuu-orbh"
  - "@v1/nuucognition/session/f54cbeaf-759f-457c-870b-56a50ce46df9#flint/nuu-orbh"
orbh-fleet:
  - orbh-kernel-763
  - kernel-plan-1130
  - kernel-impl-1208
---

# Knowledge: Self-Compaction at 80%

Compaction replaces the **context, not the identity**. The session is the durable endpoint, runs are its context windows, and the native harness is an interchangeable worker beneath a stable id. Compacting ends the current run (end reason `compacted`) and relaunches a **new run on the same session** with a fresh native context. The Orbh session id never changes: inbox, jobs, rooms, stations, waiter obligations, parent/child links, collector anchors, the shard invocations of the session, the scratch folder, the wisp with its memory and its name in the title, the Orbh kernel with its names, and every external reference stay valid by construction. This is the rule "context copies, obligations move" of [[dev-knw-foh-identity]] for one session: the id stays, so each obligation stays. Messages and job results that land during the relaunch window are durable in the same spool and surface to the fresh context through its page-first bootstrap.

**You write your own handoff.** There is no distiller for a compaction (a birth and `fork --compact` use one: see [[dev-knw-foh-identity]]). Nothing resurrects your dead context to reconstruct what you meant — you are alive and holding the whole thing at the moment you compact, so you write the successor note yourself, and the system validates it while you can still fix it.

## Occupancy: the Page CONTEXT line is the source of truth

Read occupancy from the **`CONTEXT` line of your Page** — `flint orbh page`, or any pushed Page. It reports `used / max (pct%)` from the live transcript. Do not invent alternate token accounting. Managed delivery pushes an advisory at ≥ 80%, one time for each run. An unmanaged session sees the advisory at its next Page read.

`flint orbh context [id] [--json]` reads the same number directly. It self-targets via `ORBH_SESSION_ID` and neither renders nor mutates the Page, which makes it the cheap poll for the 80% threshold when you only want occupancy and not a full Page render.

**A harness that compacts by itself (Task 805).** agy compacts its context in place at about half of the model window: a `CHECKPOINT` step with a summary and no size. The `CONTEXT` line names the point (`· agy compacts at ~524.3k`), and the 80% advisory does not fire before it. Right after the `CHECKPOINT`, the line says `compacted · no usage yet`; after the next request, it shows the new size. Orbh reads the occupancy of agy from its native transcript first, because the spool mirror can still hold the usage before the compaction. When the transcript of the current run declares another Orbh session as its owner, the line is `⚠ BINDING …` and Orbh reads no transcript for the run: `flint orbh bindings` lists such runs, and `--repair` binds an ended run to its own conversation.

## The doctrine: three verbs

Compaction spans two contexts, so it takes three verbs — two on the way out, one on the way in.

> [!note] 80% is guidance, not a precondition
> **Nothing gates these verbs on occupancy.** `compact start` records no intent and is re-runnable at any percentage; no sweep fires them for you. 80% is the point by which you should have *started* — chosen so there is room left to write a good handoff — not a trigger that acts on your behalf. Compact earlier when an operator asks or when a natural seam makes a clean handoff cheap; do not wait past it expecting something else to intervene.

At **≥ 80% occupancy** (or clearly approaching it on a long turn):

1. **`flint orbh compact start`.** Prints the `HANDOFF_ARTIFACT_V1` contract with `purpose: compact`, `writtenBy: self`, and `source: <this session>`, the exact absolute path to write your handoff to (inside your spool's `scratch/`), and your live Page so you write OPEN OBLIGATIONS from durable state rather than memory. It **records no intent, takes no claim, and kills nothing** — it is re-runnable and safe. Its one durable effect is to **hold delivery**, which is also what marks the session `[Compacting...]`.
2. **Write the handoff** to that exact path, with your own tools. No size limit, no shell quoting — it is a file.
3. **`flint orbh compact handoff`.** The handoff path is convention, so the verb needs no argument for it. It validates the handoff **while you are still alive**, then ends this context and relaunches the same session pointed at what you wrote. It is a **turn-ending verb**, a sibling of `return`. Do not plan work after it; there is no after. Its two optional flags are the only way to change what the fresh run comes up as — see [[#Compacting into a different profile]].
4. **`flint orbh compact finish`** — run by the **relaunched context**, not by you. Once it has read the handoff and every path in the FILES list, it runs `finish` to declare the compaction over: the `[Compacting...]` marker clears and the delivery hold releases, together.

Changed your mind between `start` and `handoff`? **`flint orbh compact abort`** releases the hold. Ending the turn any other way (`return --finish` / `--await`) releases it automatically.

Every refusal — missing handoff, malformed handoff, a handoff belonging to another run, a `source` that is another session, a `purpose` that is not `compact`, `writtenBy: reconstructed`, a dispatch claim whose child has not yet materialized — is an **ordinary error while your context survives**. Fix it and retry. This is the whole point of authoring your own handoff: the feedback loop closes. Materialized in-flight dispatches do **not** refuse: `compact start` detaches their collector stamps while the children keep running, and the successor inherits them as durable obligations to re-collect.

## The contract

`compact start` prints the general contract `HANDOFF_ARTIFACT_V1` (Mission 027 C6). Its head has `purpose: compact`, `writtenBy: self`, and `source:` with the id of this session. A compaction requires GOAL, OPEN OBLIGATIONS, and FILES. The other sections (DONE, OPEN, DECISIONS, VERIFIED, ASSUMED, DOUBTS, FAILED, NEXT, WELFARE) are optional, and a good handoff uses them. `compact handoff` still accepts an old `COMPACTION_ARTIFACT_V1` (SUMMARY, FILES, OPEN OBLIGATIONS). The full contract and the rules of each section are in [[dev-knw-foh-identity]] § The Handoff Contract.

## OPEN OBLIGATIONS: each one with its collection command

The successor collects only what the handoff lists. An obligation that you leave out stays open, and nothing collects it. Build the list from the Page that `compact start` prints, not from memory. Write one line for each obligation, and give the command that collects it:

- a dispatched subagent turn (a line in the `DISPATCHES` block of the Page): `flint orbh wait <id>`;
- a job or a job group: `flint orbh job result <job-id>`, or `return --await --until-group <g>`;
- an unanswered request to you: its request id, its question, and `flint orbh message respond <requestId> "<answer>"`;
- a message or a result that you owe: the target session and what you must send.

Write `- none` only when the Page shows no open obligation.

## Shard Invocations Stay With the Session

A shard invocation is a Flint record of the session (`.flint/invocations/`), keyed to the session id. Both kinds of compaction keep the session id. Thus each open frame stays open, at the same step, and the stack is the same after the compaction.

**Name the open frames in the handoff.** The Page that `compact start` prints has only the core blocks: it has no INVOCATIONS block. Thus run `flint shard invocations stack` before you write the handoff. Then:

- in OPEN OBLIGATIONS, write one line for each open frame: its id, its label, its current step, its `toward:` target when it has one, and the command that continues it (`flint shard step`, or the `next:` command of the top frame);
- in FILES, list the Markdown workflow of the top frame and the artifact of each frame, each as an absolute path with ` :: <reason>`.

**After an Orbh compaction.** The relaunched context runs `flint orbh page` first. That Page has the INVOCATIONS block ([[dev-knw-foh-page]]). Read the stage in `read:` again, and continue from `next:`. `flint shard step` prints the same lines for the top frame.

**After a compaction of the harness.** A harness can replace its context in place, for example Claude Code at the limit of its context or after `/compact`. This is not an Orbh compaction: the run and the session id stay, and you write no handoff. With managed delivery, the manager sends one Page after each such compaction. Its first line is `Context compacted: this is your Page. Read INVOCATIONS to continue where you are.` Read INVOCATIONS, read the stage in `read:` again, and continue from `next:`. Do not trust the summary of the harness for the step: the record is the truth. When no Page comes (no managed delivery, or a harness that writes no compaction record), run `flint orbh page` yourself.

The steps and the hints are in [[knw-f-invocations]] (Flint shard).

## The Kernel Stays With the Session

The Orbh kernel of the session is a process that Orbh owns, not the harness. A compaction keeps the session id, so the kernel, its names, and its `bash()` commands stay. A cell that runs at the handoff continues.

- **Before the handoff.** In OPEN OBLIGATIONS, write one line for each cell that runs, with the command that collects it: `flint orbh kernel wait <cell>`, or `flint orbh kernel result <cell>` when its `KERNEL RESULT` message will come. `flint orbh kernel cells --running` lists them. In DONE or NEXT, say what the names hold that the next step needs: the notice gives only the names.
- **At `compact finish`.** When the session has a kernel, `compact finish` prints the `[kernel-state]` notice after the "Compaction complete" line: the state, the Python, the functions and classes of the session (first), the other names, the running cells and commands, the cells whose end did not reach the session yet, the names that a crash lost, the names that the snapshot did not save, and the names that the last restore or stop lost. The names and values in it are data from the kernel. A session that never used the kernel gets no notice.
- **In the prompt of the successor.** The prompt of an Orbh compaction ends with the same notice. The prompt of a headless resume ends with it too, also the prompt of an orchestrator wake and of the rescue of a turn that did not return. An interactive resume has no prompt: read the `KERNEL` line of the Page.
- **An end can come two times.** The end of a cell that the old context saw can come again as a `KERNEL RESULT` message. Do not run the work again because of that.
- **After a compaction of the harness.** The run and the kernel stay. The Page that Orbh sends after that compaction has the `[kernel-state]` notice, after the compaction lead. `flint orbh kernel status` gives the same state.

Use the names of the kernel. Do not load the data again. `flint orbh kernel names --defs` lists the signatures it can read, and `flint orbh kernel source <name>` gives the code when it can read it (a restore warning names a missing source). The kernel is in [[dev-knw-foh-kernel]].

## Compacting into a different profile

The relaunch is the **only** boundary at which a session's **runtime** can change (same-runtime profile and account changes have their own conversation-preserving verbs — `profiles switch`, `auth migrate`), so `compact handoff` is where that choice is made:

```bash
flint orbh compact handoff --into <runtime/profile> [--account <name>]
```

- `--into` takes a **profile registry key** — the same `runtime/profile` target `launch`, `request`, and `i` accept (see [[dev-knw-foh-profiles]]). Confirm it with `flint orbh profiles` first; resolution is exact and an unknown name errors.
- **Cross-runtime is allowed** (an interactive session additionally requires the target runtime to support interactive launch). A `claude` session may compact into `codex/s61xh`. Your handoff is the entire channel to the successor, which is precisely why this works — the new runtime shares none of your native context, and was never going to.
- `--account <name>` selects the harness account for the fresh run. It **requires** `--into`.
- The session id, spool, inbox, jobs, rooms, stations, scratch, and collector anchors are unchanged. An interactive pane keeps its manager and swaps only the harness child.

Both flags are validated **before your context ends**. A bad profile or an `--account` without `--into` prints `Your context will NOT end.` and refuses — fix it and retry.

Use it when the work ahead has a different shape than the work behind: escalating to a stronger model for a hard stretch, dropping to a cheaper one for mechanical follow-through, or moving to a runtime better suited to what remains.

> [!important] For a SAME-runtime profile change, do not use compaction
> `flint orbh profiles switch <runtime/profile>` changes the profile while **keeping** the conversation — it resumes the same native session id under the new model/effort. Compacting for that would throw away a working context to change a model flag.
>
> Use `--into` when the **runtime** changes. That is the case a native conversation genuinely cannot survive, and the handoff is how meaning crosses the gap. To change the **account** while preserving the conversation, use `auth migrate` ([[dev-knw-foh-cli]]).

## Compaction is visible: `[Compacting...]`

From `compact start` until the relaunched context runs `compact finish`, every title surface prefixes the session with `[Compacting...]` — the pane title, `flint orbh list`, the cockpit, and Orbit. It is **derived, never stored**: the marker is the compaction hold of delivery, read through `isSessionCompacting`. Nothing writes it into `session.title`, so a compaction that dies mid-flight cannot leave a polluted title behind.

The window deliberately spans the relaunch. What a human wants to know is not "is a process being killed" — that takes about a second — but "is this session doing something other than my work", and that includes the successor's bootstrap, where a fresh context reads a handoff and every file it names before it can act. `finish` is the successor declaring that done, and it is the only thing that ends the window (besides `abort`, or ending the turn with `return`).

(`flint orbh compact test [--duration <ms>]` — 900–30000ms, default 4500 — shows that curtain on the pane for a few seconds and then hands the pane back unchanged. It compacts nothing and is not part of the doctrine; it exists to eyeball the visible surface.)

One deliberate consequence: a successor that never runs `finish` leaves the marker up. That is the honest reading — it says a context relaunched and never confirmed it read its handoff, which is a failure worth seeing rather than hiding.

## Delivery is HELD, not lost

`compact start` **holds** delivery, so nothing interrupts the critical section — draft the handoff, die, and read yourself back into existence. The manager sends no Page while the hold is in place. Holding loses no events: the wake baseline is the durable delivery cursor in `core:waiter-state`, which only advances when a Page is actually rendered. Anything that lands while held is still pending. **The relaunch does not release the hold** — the relaunched context is still reading at the start of its bootstrap, and a release there would end the critical section too early. `compact finish` releases it. The Page shows `HOLD  delivery held for compaction` while the hold is in place, and `flint orbh page status` reads `MODE held`.

(`held` is deliberately not called "parked" — `retention: 'parked'` and the legacy `park` spelling of `return --await` already mean other things.)

## A person runs `compact start` in the pane

A person can run `compact start` in the pane of an interactive session, for example `!flint orbh compact start` in the agy TUI. The harness does not give the output of that command to the model, and no turn starts. So in an interactive Codex or agy session with a live manager, `compact start` sends its instructions to the agent as a **command action** (`prepare-compaction`): the manager sends it through the hold (Codex: the App Server; agy: `SendUserCascadeMessage` of its language server, so an idle agent starts a turn), and the command prints only `ACTION <id>` and the claim instruction.

- **When you get a command action, claim it first:** `flint orbh command-action claim <id>`. The claim gives the full instructions one time. When the claim answers `ALREADY CLAIMED`, do not start a second compaction. When you ran `compact start` yourself, you get the action too: claim it, and continue only the work that you own.
- **When Orbh cannot send the action**, `compact start` prints the full instructions and one more line: `No agent turn starts from this command: <the cause>`. The causes: the agy link has no native thread yet (it binds at the next Orbh command of the agent), the session has no live harness connection, or the harness takes no command actions (Claude Code). The hold stays set. Tell the agent to continue the compaction, or run `flint orbh compact abort`.
- An uncertain send is never sent again by itself: inspect it with `flint orbh command-action recover <id>`. A send that the harness refused before it took it (an agy token that is no longer valid) stays pending, and the next bound offer sends it.

## Scratch: your temporary files and your durable working memory

`<orbRoot>/spaces/<space>/spools/<sessionId>/scratch/` is a reserved directory created with the spool. It is keyed to the **session id**, so its contents survive compaction by exactly the construction that keeps the inbox and jobs valid — nothing moves. The handoff lives there, and so can anything else a context wants its successor to inherit: drafts, notes, intermediate analysis. Nothing is cleaned automatically; the accumulation is traceability.

- **Each run gets `ORBH_SCRATCH_DIR`**, the absolute path of this folder (task jn77hb87). The launcher makes the folder. An inherited value of another session is dropped.
- **Keep every temporary file there**, not in `/tmp` and not in the scratchpad that a harness names (Claude Code names its own "Scratchpad directory"). The launch prompt says that the Orbh folder replaces it. When the variable is empty, use the path above.
- **The wisp memory is a different folder.** A session in a wisp also has `ORBH_WISP_MEMORY_DIR`, the memory folder of its wisp, which stays across each compaction and each run of the session. See [[dev-knw-foh-identity]] § Its Memory.

## Who executes

- **Headless/subagent:** `handoff` records a moments-long durable intent (a crash-recovery token, not a queue) and spawns a detached executor — needed because the CLI dies with the harness. The executor kills the harness (run end reason `compacted` — a deliberate classification, never a crash, never reaped), takes up the handoff, and relaunches, as one synchronous pipeline. The orchestrator sweep is the crash backstop.
- **Interactive:** the manager (the PTY wrapper) is the durable endpoint and owns the whole pipeline on a single control verb: it kills the harness child, shows "compacting…" in the pane, takes up the handoff, and starts the fresh child **in the same pane** — the human watches the succession live. Sockets, pane title, attach client, and `ORBH_SESSION_ID` all persist. A pane whose manager predates the verb refuses loudly (context survives); exit and `flint orbh resume <id>`.

There is **no operator-driven compaction**. `flint orbh session compact <id>` is gone: an operator in another terminal has no context to write a handoff from. Ask the session to compact itself.

## The relaunched context's duty

The relaunched run wakes with its **normal launch prompt, freshly composed** for its mode — a compacted session starts like any other session of its kind — followed by a compaction section naming the handoff path. Hard requirements: run `flint orbh page` first (this surfaces messages, job results, and notices that arrived during the relaunch window), then **read the handoff**, then **read every path in its FILES list directly before acting** — its GOAL to NEXT (or the SUMMARY of an old handoff) is orientation, not ground truth. Then run **`flint orbh compact finish`**: that is how the session stops reading `[Compacting...]` and gets its delivery back. When it prints a `[kernel-state]` notice, the kernel of the session has its names: use them. Preserve and execute every OPEN OBLIGATION, then resume the duty. When the Page has an INVOCATIONS block, continue each open frame from its `read:` and `next:` lines. Run the collection command of each obligation, and compare the list with the `DISPATCHES` block of your Page. Collect an entry that the handoff does not list too.

## Failure shape

A failed relaunch leaves the session recoverable with **the handoff already on disk** — it was written and validated before anything was killed, so there is no window in which a context has been destroyed and its replacement does not yet exist. Sessions compacted under the legacy succession model keep their `compacted-into` pointers readable; nothing creates them any more, and a session still carrying an in-flight succession checkpoint is refused rather than half-migrated. The durable `last` marker on the compaction slice records `completedAt`, the closed and relaunched run ids, and a running count.
