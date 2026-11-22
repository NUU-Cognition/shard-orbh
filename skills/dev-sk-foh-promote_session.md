---
description: "Promote a subsession: it then owes no result to its manager and stands beside it (or stays under it as a managed session, or becomes free), and check the placement, the obligation, and the notices"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
orbh-fleet: placement-1123
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Promote Session

Make a subsession a session that owes no result to its manager. Use it when the work of a subsession must continue as a peer, for example a review that becomes a peer of its manager. Only a subsession is promoted.

The live CLI has this verb only after a deploy of the placement build. Run `flint orbh promote --help` first.

# Input

- The subsession (an id or a prefix)
- (Optional) `--managed`: it stays under its former manager as a managed session. `--free`: it becomes free. The default: a `sibling` placement beside its former manager.
- (Optional) `--reason "<why>"`: kept in the record

# Actions

1. **Read the placement.** Run `flint orbh placement <id>`. The line `placement:` must say `sub of <manager>`. A plain dispatch child shows a derived `sub`.
2. **Check the actor.** The manager of the subsession or a person can promote it. The subsession itself cannot promote itself (`not-authorized`).
3. **Promote.**

   ```bash
   flint orbh promote <id> [--managed | --free] [--reason "<why>"]
   ```

4. **Read the output.**

   ```
   promoted: session 8efdfbd6 (Sub S) · was sub of f656bb19 · now sibling of f656bb19
   obligation: none · next: flint orbh message send 8efdfbd6 "<text>"
   ```

   `obligation: cleared on <manager>` means that the manager had a dispatch obligation for the session, and Orbh cleared it. `obligation: none` means that the manager had none.
5. **Check.**
   - `flint orbh placement <id>` shows the new placement with `via promote`, and the past `sub` placement in the history.
   - `flint orbh peek <id>` has the `Place:` line. The mode is `headless`.
   - A collector of the former manager that waits for the session ends with the outcome `placed`. Do not wait for that session again.
   - Coordinate with the session by message: `flint orbh message send <id> "<text>"`.
6. **When it refuses,** read the code. `not-a-sub`: the session is not a subsession, so read `flint orbh placement <id>`. `has-manager` or `not-authorized`: a different session cannot promote it; ask its manager, or tell the person.

# Output

- `metadata.placement` of the session: `sibling` of the former manager (or `managed` of it, or `free`), `via promote`, with `by` when a session ran it
- One new entry in `placementHistory` for the `sub` placement that ended
- `parentSessionId` = null, the mode `headless` (from `subagent`), and the ancestry of the session and of its own subsessions written again. Its own subsessions stay under it.
- The obligation of the former manager for this session cleared, with its claims and its child watch
- A placement notice on the session, and a message from `orbh:placement` to the former manager: `PLACEMENT NOTICE: … is no longer your subsession …`

See [[dev-knw-foh-placement]] § Promote.
