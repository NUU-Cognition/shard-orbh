---
description: "Share context with a session that exists: send one seed (HANDOFF_ARTIFACT_V1, purpose seed) from a source to a target, with no move of obligations; check the seed, the message, and the records"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
orbh-fleet:
  - placement-1123
  - shard-update-1209
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Share Context

Send one seed of the context of a source to a session that exists. The seed is the seed of a birth, for a target that is not new. No obligation moves: the source and the target continue. Use it when a session that runs must know what a different session knows. To start a new session from context, use [[dev-sk-foh-birth_session]]. To move work, use [[dev-sk-foh-give_session]].

# Input

- The target (a full or a partial id) and the topic, in one line (at most 500 characters)
- (Optional) `--session <source>`: the source. The default is the calling session. A person must give it.
- (Optional) `--file <seed file>`: a seed that the source wrote

# Actions

1. **Choose the seed path.**
   - **You are the source, and you run now:** write the seed yourself. A share with no `--file` refuses with `seed-needed`, and it prints the contract and a draft path in your scratch folder (`share-seed-draft-<target id>.md`). Write the seed there with your own tools, then run the command that it prints, with `--file`.
   - **A different source, with no `--file`:** Orbh runs the seed turn of a birth on the source. When the source cannot run it, a distiller writes the seed from the transcript or the record (`writtenBy: reconstructed`). The distiller is a real model call: do not use it on a scratch store with no profile.
2. **Write the seed (for `--file`).** Use the contract that `seed-needed` prints: `HANDOFF_ARTIFACT_V1`, then `purpose: seed`, `writtenBy: self`, `source: <source id>`, and `for: <the topic>` (the same text as the topic of the command). The sections GOAL, DONE, OPEN, DECISIONS, NEXT, OPEN OBLIGATIONS, and FILES are required. In OPEN OBLIGATIONS, write `- none: a share moves no obligation`. Each FILES path must exist.
3. **Share.**

   ```bash
   flint orbh share <target> "<topic>" [--session <source>] [--file <seed file>]
   ```

4. **Read the output.**

   ```
   shared: session 78990192 (Source G) → session 2f2eb0de (Target T) · topic "The parser of the lane"
   seed: <orbRoot>/spaces/local/spools/2f2eb0de-…/scratch/share-seed-78990192-…-20261122T154417Z.md · written by self
   message: sent to 2f2eb0de from orbh:share · no obligation moved
   next: flint orbh peek 2f2eb0de
   ```

5. **Check.**
   - The seed file is at the `seed:` path.
   - The target has one message from `orbh:share` with the topic, the source, and the path.
   - `flint orbh inspect <source> --json` has `sharedTo`, and the target has `sharedFrom` with `writtenBy`.
6. **When it refuses,** read the code. `seed-failed`: the seed is not valid, or a FILES path does not exist; fix the seed and run again. `closed`: a closed target gets no share. `self`: the source and the target are the same session.

# Output

- The seed in the scratch folder of the target: `share-seed-<source id>-<UTC stamp>.md`
- One message to the target from `orbh:share`. It tells the target that a seed is a set of claims to check.
- `relations.sharedTo` on the source and `relations.sharedFrom` on the target (the newest 50 entries of each)
- No obligation moves

# The Target

When you get a message from `orbh:share`, read the seed and each FILES path of it before you act on a claim. A seed is a set of claims, not facts. It gives you no new task: continue your own work, and use the seed where it helps.

See [[dev-knw-foh-placement]] § Share: Send Context.
