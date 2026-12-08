---
description: "Release sessions from a managed or a sibling placement (or release this session with --self): they then have no manager and stand beside no session; check the placement and the notices"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
orbh-fleet:
  - placement-1123
  - shard-update-1209
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Release Session

Make one or more sessions free: they then have no manager and stand beside no session. Use it when a managed session or a sibling must stand alone, or when this session leaves its manager.

# Input

- The sessions (ids or prefixes), or `--self` for the calling session
- (Optional) `--reason "<why>"`

# Actions

1. **Read each session.** Run `flint orbh placement <id>`.
   - A subsession refuses. For its manager or a person, the code is `is-a-sub`: they run `flint orbh promote <id> --free` in place of a release. For `--self`, the code is `not-authorized`: a subsession cannot change its own placement. Send a message to its manager (the `Next:` line names `flint orbh message send <manager> "<text>"`).
   - The manager, the session itself, or a person can release it. A different session gets `has-manager` or `not-authorized`.
2. **Release.**

   ```bash
   flint orbh release <id>… [--reason "<why>"]
   flint orbh release --self [--reason "<why>"]       # in the session itself
   ```

3. **Read the output.**

   ```
   released: session c126bcf9 (Interactive I) · was managed of f656bb19 · now free
   obligation: none · next: flint orbh message send c126bcf9 "<text>"
   ```

   A session that is free already prints `unchanged: … is already free. Nothing changed.` and exits 0.
4. **Check.** `flint orbh placement <id>` shows `placement: free`, and the past placement in the history. The Page of the former manager no longer counts the session in its `MANAGED` block.

- **A write that stopped.** When a named session has a placement write that stopped after step 3, the verb completes it first and prints `completed: session <id> … · a stopped write is complete now (…)`. Then it does the move. `flint orbh placement <id>` shows such a write on a `pending:` line, and `flint orbh placement <id> --complete` completes it alone.

# Output

- `metadata.placement` of each session: `free`, `via release`, with `by` when a session ran it
- One new entry in `placementHistory` for the placement that ended
- A placement notice on the session and on the former manager (or on the session that it was beside)

See [[dev-knw-foh-placement]] § Release.
