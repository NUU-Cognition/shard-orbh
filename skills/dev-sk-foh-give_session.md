---
description: "Give all the work of a source session to one target: make the offer (the source gives itself and writes its handoff, or a person or a manager gives a source), and accept, decline, or cancel it; the obligations move only at the consume of the target"
orb:
  - "@v1/nuucognition/session/3b28b842-875b-44ba-a0fb-5bfa1664a79d#flint/nuu-orbh"
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
orbh-fleet:
  - placement-1123
  - shard-update-1209
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Give Session

Offer all the work of a source session to one target session. A give is the reverse of a consume: the source offers, and the target accepts with a consume. The obligations move only when the target consumes the source. Until then, the source owns each obligation.

# Input

- The target (a full or a partial id)
- (Optional) `--session <source>`: the source, when a person or the manager of the source gives it. The default is the calling session.

# Actions

## A. The Source Gives Itself

1. **Make the offer.** Run `flint orbh give <target>`. The output records the offer and prints the consume handoff contract (`purpose: consume`) with a fixed path: `<your spool>/scratch/consume-handoff-<target id>.md`.
2. **Write the handoff** to that path with your own tools. List each open obligation in OPEN OBLIGATIONS with the command that collects it, and each file in FILES.
3. **End the turn.** Run `flint orbh give handoff`. This verb ends the turn: it checks the handoff, stores its path in the offer, sends the target the offer message, and ends the turn as awaiting. When it refuses (`handoff-invalid`), your turn stays alive: fix the handoff and run it again. Do not do work after it.
   - `give handoff` ends the turn with a result: `give handoff written: <path> · offered to <target id>`. When the source is a subsession, that result goes to its manager, as each turn result does. The obligations stay with the source until the target consumes it.

## B. A Person or a Manager Gives a Source

1. Run `flint orbh give <target> --session <source>`. The target gets the offer message at once. The consume of the target then asks the source for its handoff in the usual handoff turn.

## C. The Target

1. **Read the offer.** The message comes from `orbh:give`: `GIVE OFFER from session <id> ('<title>'): … To accept: flint orbh consume <source id>. To decline: flint orbh give decline <source id> "<reason>".` Run `flint orbh give status` to see each open offer to you.
2. **Accept with a consume.** Follow [[dev-wkfl-foh-consume_sessions]] with the source. When the offer has a handoff that `give handoff` stored, and the source did not run after it, the consume uses that handoff with no handoff turn.
3. **Or decline.** Run `flint orbh give decline <source> "<reason>"`. The source gets a message and keeps each obligation.

## Check

- `flint orbh give status <source>` shows `offer: offered to <target> since <time> · <by> · <handoff state>`, or `declined by …` with the reason.
- After the accept: `flint orbh inspect <source>` shows `Consumed into` with `"via":"give"`, and each moved child is a subsession of the target (`flint orbh placement <child>` shows `via give`).
- To take the offer back: `flint orbh give cancel [--session <source>]`. The source, its manager, or a person can cancel. The target gets a `GIVE CANCELLED` message.
- **A stale offer.** When the target is closed, consumed, or not in the store, `give status` marks the offer `stale` and names `flint orbh give cancel --session <source>`. A stale offer does not stop a consume by a different session.
- **The handoff of the offer** is used with no handoff turn only when the source did not run after `give handoff`. When the source ran again, the consume asks it for a new handoff in the usual handoff turn.

## When It Refuses

- `offer-open`: the source has an open offer to a different target. Cancel it first: `flint orbh give cancel --session <source>`.
- `offered-to` (from a consume): only the target of the open offer can consume the source.
- `not-the-target`: only the target declines. `not-authorized`: only the source, its manager, or a person gives a source or cancels its offer.
- `closed`, `consumed-already`, `orb-agent`, `claimed`, `self`: read the text. A second give of the same open offer prints `Nothing changed` and exits 0.

# Output

- The key `offer` of the slice `core:consume` of the source: `{ toId, at, by?, state, handoff?, writtenBy?, declinedReason? }`
- One message from `orbh:give` to the target (the offer, or the cancel) or to the source (the decline)
- At the accept: the consume transfer, `consumedInto` with `via: 'give'` on the source, and the placements of its children and its managed sessions with `via give`

See [[dev-knw-foh-placement]] § Give: the Reverse of Consume.
