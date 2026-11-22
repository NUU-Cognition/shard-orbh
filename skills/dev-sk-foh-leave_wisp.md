---
description: "Take a session out of its wisp (the wisp stays, with its memory and the history of the session), and check the keys, the title, and the wisp; do not run it on a real store before each process runs the new build"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
orbh-fleet: placement-1123
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Leave Wisp

Take a session out of its wisp. The wisp stays, with its state and its memory. The session can then gain a new wisp or join a different wisp. Use it when the work of a session moves away from the purpose of its wisp.

> [!warning]
> The live CLI has this verb only after a deploy of the placement build. Do not run `wisp leave` on a real store before each process runs the new build: the CLI bundle, the Flint server, the orchestrator, and each process manager. An older build ignores the event `wisp.left`, so it still shows the session in the wisp, and an older `wisp gain` can write the old wisp keys back.

# Input

- (Optional) `--session <id>`: the session that leaves. The default is the calling session.
- (Optional) `--reason "<why>"`: one line

# Actions

1. **Read the session.** Run `flint orbh wisp show --session <id>` (or `flint orbh wisp show` in the session itself). Note the wisp.
2. **Keep what the wisp needs.** A session of the wisp writes the facts that a later session of the wisp needs into `MEMORY.md` of the wisp before it leaves. After the leave, the next run of the session has no `ORBH_WISP_MEMORY_DIR`.
3. **Leave.**

   ```bash
   flint orbh wisp leave [--session <id>] [--reason "<why>"]
   ```

4. **Read the output.**

   ```
   wisp left: session 9a645bed · wisp Aspiring Windless Seahorse (556f441d) · reason: The work moved to a different wisp
   wisp: active · 1 session
   The next run of the session has no ORBH_WISP_MEMORY_DIR.
   next: flint orbh wisp gain --session 9a645bed-…, or flint orbh wisp join <wisp> --session 9a645bed-…
   ```

   When the last session leaves, the line is `wisp: active · 0 sessions (the wisp has no session now)`.
5. **Check.**
   - `flint orbh wisp show <wisp>` lists the session under `left:` with `leftAt` and the reason, not under `sessions`.
   - The session has no `wispId`, `wispAlias`, or `wispPurpose`. Its title shows its own topic.
6. **When it refuses,** read the code. `not-in-a-wisp`: the session is in no wisp. `no-session`: give `--session <id>`. A leave is permitted in each state of the wisp, also ended or consumed.

# Output

- The event `wisp.left { wispId, sessionId, at, reason?, by? }` on the wisp spool
- The entry of the session in `leftSessions` of the wisp (it stays as history)
- The keys `wispId`, `wispAlias`, and `wispPurpose` cleared on the session
- The wisp keeps its state and its memory. The kinship and the placement of the session do not change.

See [[dev-knw-foh-placement]] § Wisp Join and Wisp Leave.
