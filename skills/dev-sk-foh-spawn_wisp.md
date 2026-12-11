---
description: "Spawn a wisp with a purpose and a relation (child, sibling, successor, or independent), start its one session, and check its origin"
orb:
  - "@v1/nuucognition/session/df2c23ae-f402-4485-b1a3-bf5005470d4e#flint/nuu-orbh"
  - "@v1/nuucognition/session/f54cbeaf-759f-457c-870b-56a50ce46df9#flint/nuu-orbh"
orbh-fleet: kinship-1020
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Spawn Wisp

Make a new wisp with its own purpose, and start its one session. A wisp has one session for its whole life. Use it for a long piece of work that needs its own name, its own purpose, and its own memory. To give a session that exists a wisp, use [[dev-sk-foh-gain_wisp]].

# Input

- The target (`runtime/profile`) of the session of the wisp, and the purpose, in one line
- (Optional) `--prompt "<first prompt>"`: the first task of the session of the wisp
- The relation: `--child` (the default), `--sibling`, `--successor <wisp>`, or `--independent`
- (Optional) `--headless` (the default is `--interactive`), `--account <name>`, `--model <model>`

# Actions

1. **Choose the relation.**
   - `--child`: the new wisp comes from your identity: your active wisp, else your session. You must run it in a session.
   - `--sibling`: the new wisp has the same kinship parents as your identity, and your identity as its anchor. You must run it in a session.
   - `--successor <wisp>`: the new wisp continues an ended wisp. End that wisp first: `flint orbh wisp end "<reason>" --wisp <wisp>`. The verb refuses while that wisp is active. It also works outside a session.
   - `--independent`: the new wisp has no kinship parent. It also works outside a session.
2. **Spawn.**

   ```bash
   flint orbh spawn wisp <target> "<purpose>" [--prompt "<first prompt>"] [--child | --sibling | --successor <wisp> | --independent] [--headless]
   ```

3. **Read the output.**

   ```
   spawned: wisp Fabled Wintry Anklet (bdf87e94-…)
   alias: fabled-wintry-anklet
   purpose: <purpose>
   relation: child (rite spawn)
   parents: session 647fed45
   memory: <orbRoot>/spaces/flint/spools/bdf87e94-…/scratch/memory
   session: 346b0343-… · headless · embody
   ```

   With the default `--interactive`, it also has `next: flint orbh attach <id>`. Give that command to the person, or put it in your result.
4. **When the session does not start,** the wisp stays with no session, and the verb exits 1. No verb gives that wisp a session later. End the wisp, and spawn a wisp again: `flint orbh wisp end "<reason>" --wisp <alias>`, then `flint orbh spawn wisp <target> "<purpose>"`. The verb prints these two commands. The session is bound to the wisp before its first run, also in the interactive mode.
5. **Check.**
   - `flint orbh wisp show <alias>` shows the wisp, its purpose, and its memory folder. `--json` adds `kinOrigin`, `kinChildren`, and `kinRelated`.
   - `flint orbh kin <alias>` shows its origin and its session.
6. **A wisp has one session.** To give the wisp more work later, send the work to that session: a message ([[dev-knw-foh-coordination]]), or a share or a give ([[dev-knw-foh-placement]]). No verb starts a second session of a wisp.

# Output

- A new wisp (a fresh UUID, a fresh alias, and the purpose) with its origin (`wisp.kinOrigin`, rite `spawn`)
- The parent side on each kinship parent, and on the anchor
- Its one session: bound to the new wisp before its first run (so the run has `ORBH_WISP_MEMORY_DIR`), with the origin `embody`/`child` and the parents [the new wisp]. Its description is "The session of the wisp <Name>.". Its first prompt names the wisp and its parent, gives the purpose and the memory folder, and then gives the `--prompt` text.
- A successor gets a fresh alias. It gets no numeral name.

See [[dev-knw-foh-kinship]] § Spawn a Wisp and § The Two Rules.
