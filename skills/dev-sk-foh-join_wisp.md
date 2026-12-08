---
description: "Join a session that is in no wisp to an active wisp, and check its wisp keys, its memory folder, and its title"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
orbh-fleet:
  - placement-1123
  - shard-update-1209
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Join Wisp

Put a session that exists, and that is in no wisp, into an active wisp. The session then acts as the wisp: it shares the memory of the wisp and shows the wisp in its title. Use it when a session continues the purpose of a wisp. To start a new session of a wisp, use [[dev-sk-foh-embody_wisp]]. To give a session a new wisp, use [[dev-sk-foh-gain_wisp]].

# Input

- The wisp: its id, an id prefix, or its alias
- (Optional) `--session <id>`: the session that joins. The default is the calling session.

# Actions

1. **Read the wisp.** Run `flint orbh wisp show <wisp>`. Its state must be `active`.
2. **Read the session.** A session is in one wisp at a time. When the session is in a different wisp, it must leave that wisp first ([[dev-sk-foh-leave_wisp]]).
3. **Join.**

   ```bash
   flint orbh wisp join <wisp> [--session <id>]
   ```

4. **Read the output.**

   ```
   wisp joined: session 9a645bed · wisp Charting Etched Treeline (242f369e) · via join
   sessions: 2
   purpose: A second wisp
   memory: <orbRoot>/spaces/flint/spools/242f369e-…/scratch/memory …
   next: flint orbh wisp show charting-etched-treeline
   ```

   A join of the wisp that the session is in already prints `… is in the wisp … already. Nothing changed.` and exits 0.
5. **Check.**
   - `flint orbh wisp show <wisp>` lists the session under `sessions`.
   - The session has `wispId`, `wispAlias`, and `wispPurpose`. Its title shows `<Wisp Name> | <purpose>`.
   - Its next run gets `ORBH_WISP_MEMORY_DIR`, and its Page has the `WISP` line. Read `MEMORY.md` of the wisp at that run.
6. **When it refuses,** read the code. `in-a-wisp`: leave the other wisp first. `not-active`: the wisp ended or was consumed; to continue its work, spawn a successor (`flint orbh spawn wisp <target> "<purpose>" --successor <wisp>`). `not-found`: no wisp has that ref.

# Output

- The event `wisp.joined` with `via: 'join'` on the wisp spool
- The keys `wispId`, `wispAlias`, and `wispPurpose` on the session
- The kinship and the placement of the session do not change

See [[dev-knw-foh-placement]] § Wisp Join and Wisp Leave, and [[dev-knw-foh-identity]] § The Wisp.
