---
description: "Adopt sessions as subsessions of a manager: each one then owes its results to the manager, and the manager gets a dispatch obligation; check the placement, the obligation, and the collect"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
orbh-fleet: placement-1123
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Adopt Session

Make one or more sessions subsessions of a manager. Each one then owes its results to the manager, and the manager collects them with `flint orbh wait`. Use it when a manager must collect the work of a peer.

This is not the process verb of old. To take back a live harness whose process manager died, use `flint orbh reclaim <id>`. The live CLI has the place verb `adopt` only after a deploy of the placement build. Run `flint orbh adopt --help` first: when the help says "Take back control of a live harness", the live CLI has the old verb.

# Input

- The sessions (ids or prefixes)
- (Optional) `--session <manager>`: the manager. The default is the calling session. A person must give it.
- (Optional) `--reason "<why>"`

# Actions

1. **Read each session.** Run `flint orbh placement <id>` and `flint orbh peek <id>`.
   - An interactive session cannot be a subsession (`interactive`), and an orb agent cannot either (`orb-agent`). Use [[dev-sk-foh-manage_session]].
   - A session that has a manager can move only by that manager or by a person (`has-manager`). A session can adopt a free session, a session with a `sibling` placement, or a session whose manager is closed.
   - A closed session, and a session with a live consume claim of a different consumer, refuse.
2. **Adopt.**

   ```bash
   flint orbh adopt <id>… [--session <manager>] [--reason "<why>"]
   ```

3. **Read the output.**

   ```
   adopted: session dbff64ce (Free F) · was free · now sub of f656bb19
   obligation: created on f656bb19 · next: flint orbh wait dbff64ce
   ```

   `obligation: moved` means that the session was a subsession of a different manager, and its obligation moved with the same anchor.
4. **Check.**
   - `flint orbh placement <id>` shows `sub of <manager>`, `via adopt`.
   - The manager has the session in its `DISPATCHES` block.
   - The manager collects the result: `flint orbh wait <id>` (in Claude Code, with `run_in_background: true`).
5. **When it refuses,** read the code and its `Next:` line. `adopt-needs-manager`: give `--session <manager>`. `cycle`: the session is above the manager in the placement tree. `depth-cap` or `fan-out-cap`: the dispatch tree is full; use `manage` or a different manager.

- **A write that stopped.** When a named session has a placement write that stopped after step 3, the verb completes it first and prints `completed: session <id> … · a stopped write is complete now (…)`. Then it does the move. `flint orbh placement <id>` shows such a write on a `pending:` line, and `flint orbh placement <id> --complete` completes it alone.

# Output

- `metadata.placement` of each session: `sub` of the manager, `via adopt`
- `parentSessionId` = the manager, the mode `subagent`, the prompt flavor `subagent`, and the ancestry of the session and of its subsessions written again
- A dispatch obligation and a child watch on the manager. The anchor is the open run of the session, else the run after its last run.
- A placement notice on the session and on the new manager. A former manager of a subsession gets a message from `orbh:placement`.

See [[dev-knw-foh-placement]] § Adopt.
