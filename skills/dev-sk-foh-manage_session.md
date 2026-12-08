---
description: "Put sessions under a manager as managed sessions: they stand under the manager and owe no result; check the placement, the MANAGED block of the manager, and the notices"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
orbh-fleet:
  - placement-1123
  - shard-update-1209
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Manage Session

Put one or more sessions under a manager as managed sessions. A managed session stands under the manager and owes no result. Use it when a manager coordinates a session but does not collect its result, for example an interactive session, an orb agent, or a lane.

# Input

- The sessions (ids or prefixes)
- (Optional) `--session <manager>`: the manager. The default is the calling session. A person must give it.
- (Optional) `--reason "<why>"`

# Actions

1. **Read each session.** Run `flint orbh placement <id>`.
   - A subsession refuses with `is-a-sub`. To keep it under the same manager as a managed session, run `flint orbh promote <id> --managed`.
   - A session that has a manager can move only by that manager or by a person (`has-manager`).
2. **Manage.**

   ```bash
   flint orbh manage <id>… [--session <manager>] [--reason "<why>"]
   ```

3. **Read the output.**

   ```
   managed: session c126bcf9 (Interactive I) · was free · now managed of f656bb19
   obligation: none · next: flint orbh message send c126bcf9 "<text>"
   ```

4. **Check.**
   - `flint orbh placement <id>` shows `managed of <manager>`, `via manage`.
   - The Page of the manager has the block `MANAGED  <n> · <label> (<work state>) …`.
   - Coordinate with the session by message. Nobody collects its result.
5. **When it refuses,** read the code. `manage-needs-manager`: give `--session <manager>`. `closed`: a closed session cannot stand under a manager, and a closed session cannot be a manager.

- **A write that stopped.** When a named session has a placement write that stopped after step 3, the verb completes it first and prints `completed: session <id> … · a stopped write is complete now (…)`. Then it does the move. `flint orbh placement <id>` shows such a write on a `pending:` line, and `flint orbh placement <id> --complete` completes it alone.

# Output

- `metadata.placement` of each session: `managed` of the manager, `via manage`
- `parentSessionId` stays null. No obligation is made.
- A placement notice on the session and on the manager

See [[dev-knw-foh-placement]] § Manage.
