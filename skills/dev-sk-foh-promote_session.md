---
description: "Promote a subsession: it then owes no result to its manager and stands beside it (or stays under it as a managed session, or becomes free), and check the placement, the obligation, and the notices"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
orbh-fleet:
  - placement-1123
  - shard-update-1209
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Promote Session

Make a subsession a session that owes no result to its manager. Use it when the work of a subsession must continue as a peer, for example a review that becomes a peer of its manager. Only a subsession is promoted.

# Input

- The subsession (an id or a prefix)
- (Optional) `--managed`: it stays under its former manager as a managed session. `--free`: it becomes free. The default: a `sibling` placement beside its former manager.
- (Optional) `--reason "<why>"`: kept in the record

# Actions

1. **Read the placement.** Run `flint orbh placement <id>`. The line `placement:` must say `sub of <manager>`. A plain dispatch child shows a derived `sub`.
2. **Check the actor.** The manager of the subsession or a person can promote it. The subsession itself cannot promote itself (`not-authorized`, with `Next: flint orbh message send <manager> "<text>"`). A subsession that must stand alone sends that message to its manager.
3. **Promote.**

   ```bash
   flint orbh promote <id> [--managed | --free] [--reason "<why>"]
   ```

4. **Read the output.**

   ```
   promoted: session 8efdfbd6 (Sub S) · was sub of f656bb19 · now sibling of f656bb19
   obligation: none · next: flint orbh message send 8efdfbd6 "<text>"
   ```

   `obligation: cleared on <holder>` means that the holder (the manager, or the consumer of an old consume) had a dispatch obligation for the session, and Orbh cleared it. `obligation: none` means that no session had one.

   When the session has a write that stopped, the verb completes it first and prints `completed: session <id> … · a stopped write is complete now (…)`. When that write gave the placement that you ask for, the next line is `unchanged: … The stopped write is complete now: …`, and the verb exits 0.
5. **Check.**
   - `flint orbh placement <id>` shows the new placement with `via promote`, and the past `sub` placement in the history.
   - `flint orbh peek <id>` has the `Place:` line. The mode is `headless`.
   - A collector of the former manager that waits for the session ends with the outcome `placed`. Do not wait for that session again: each later `flint orbh wait <id>` of the former manager also ends at once with `placed`. To collect its results again, adopt it again ([[dev-sk-foh-adopt_session]]).
   - Coordinate with the session by message: `flint orbh message send <id> "<text>"`.
6. **When it refuses,** read the code and its `Next:` line. `not-a-sub`: the session is not a subsession, so read `flint orbh placement <id>`. `has-manager` or `not-authorized`: a different session cannot promote it; send the message that the `Next:` line names, or tell the person. `changed`: the placement changed after the verb read it; read `flint orbh placement <id>`, then decide again. An error that says `The placement write stopped after step 3` names `flint orbh placement <id> --complete`: run it.

# Output

- `metadata.placement` of the session: `sibling` of the former manager (or `managed` of it, or `free`), `via promote`, with `by` when a session ran it
- One new entry in `placementHistory` for the `sub` placement that ended
- `parentSessionId` = null, the mode `headless` (from `subagent`), and the ancestry of the session and of its own subsessions written again. Its own subsessions stay under it.
- The obligation of the former manager for this session cleared, with its claims and its child watch
- A placement notice on the session, and a message from `orbh:placement` to the former manager: `PLACEMENT NOTICE: … is no longer your subsession …`

See [[dev-knw-foh-placement]] § Promote.
