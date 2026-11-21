---
description: "Profiles — pre-configured runtime targets: discovery, exact-name resolution, the live profile set per runtime, and guidance on which profile to pick for which kind of task"
orbh-sessions:
  - "[[d1f03280-e10d-413f-a040-70c3a84feb66]]"
  - "[[1e7717cf-c6b0-4706-a149-ed479bd341cd]]"
  - "[[10efdd60-cf13-4cb2-b344-63803ba0b538]]"
  - "[[25f11f9b-67f7-46e6-ad6d-3089b3131066]]"
  - "[[1ac0e8bb-a7d6-47b6-983d-d40af40b06f8]]"
  - "[[65e535a9-3f77-404f-80b7-32bd43e9ca77]]"
  - "[[78241877-1d07-40de-882e-06a58eb86e19]]"
  - "[[3aa03722-903e-417a-aa51-1dc28bc6f162]]"
  - "[[419ba025-bf1e-4db4-b74a-79f0f862cf19]]"
  - "[[7105ef37-eaed-41b3-9485-2d04ebef1905]]"
orb:
  - "@v1/nuucognition/session/9dec72c8-9976-4f52-a467-adc0f1647f4d#flint/nuu-orbh"
---

# Knowledge: Orbh Profiles

Profiles are pre-configured runtime targets — a bundle of model + reasoning effort + harness args under a short code. A target is `runtime/profile`, e.g. `claude/o55mx` or `codex/s61xh`. `request` and `job run --agent` create collected subagents; bare `launch` creates an uncollected peer; `i` creates an interactive session. All accept these targets.

## Resolution Rules

- Profile resolution is **exact** — there is no fuzzy matching; an unknown profile name **errors**.
- Profile names are **short codes**, not `runtime/tier` slugs. WRONG names like `claude/opus-max`, `codex/high`, `claude/sonnet`, `codex/medium` **do not resolve** and will error.
- **No target** (`flint orbh i`, `flint orbh launch "<prompt>"`, `flint orbh request "<prompt>"`) selects the first available target of the **default target list** (see below).
- A **bare runtime** (`flint orbh launch claude "<prompt>"`) selects the first target of the default target list for that runtime (`claude` → `claude/o55h`). When the list has no target of that runtime, the launch uses the profile `<runtime>/default`. When that profile does not exist, the session gets no profile args.
- `flint orbh ping <runtime>` and the library launches (`ping` of `@nuucognition/orbh`) do not read the default target list: a bare runtime uses `<runtime>/default` directly.
- The set evolves as model families ship — **always confirm live** with `flint orbh profiles`.

## The `default` and `small-default` Profiles

Two profile names have a fixed use. Each is an ordinary profile entry of a runtime, so `profiles.json` can override it per runtime.

| Profile | Used by |
|---------|---------|
| `<runtime>/default` | A bare runtime target with no default-list target of that runtime, `flint orbh ping <runtime>`, and every library launch on a bare runtime |
| `<runtime>/small-default` | Small utility launches. Now: the throwaway ping of `flint orbh auth refresh` |

A small utility launch uses `<runtime>/small-default`. When that profile does not exist, it uses the bare runtime, so `<runtime>/default`, then no profile. `resolveSmallDefaultTarget(runtime, profiles)` of `@nuucognition/orbh` gives that target. The shared `default.json` defines both profiles for `claude`, `codex`, and `muse`. The maintainer of the shared layer chooses their models.

`flint orbh auth refresh` pings all stale accounts in parallel. Each account has its own home and its own refresh token, so two pings never trade the same token. The progress line and the `target` field of `--json` name the target of each ping.

```bash
flint orbh profiles                              # List all profiles, grouped by runtime
flint orbh profiles claude                       # Filter to one runtime
flint orbh runtimes                              # Which runtimes are installed on this machine
flint orbh launch claude/o55mx "<prompt>"         # Launch a peer with an explicit profile
flint orbh request -q codex/s61xh "<prompt>"      # Dispatch a collected subagent
```

## The Default Target List

A launch with no target takes the first **available** target of an ordered list. The shipped list is `claude/o55h`, then `codex/a6h`. A target is available when its runtime CLI is installed, its profile exists, the account of the launch exists and has no active limit marker, and its login is not known to be expired (only Claude has a local login check). The command prints `Target: <target> (default list)` and one `<target> skipped: <reason>` line for each target before it, on stderr. When no target is available, it refuses (exit 1) with the install or login command of the first target.

Three layers own the list. The highest layer with a list applies, and it replaces the lower list (no merge):

| Layer | Where | Write |
|-------|-------|-------|
| Flint | `[orbh] default = ["codex/a6h", "claude/o55h"]` in `flint.toml` | `flint orbh profiles default set --flint <target>...` / `unset --flint` |
| Machine | `defaultTargets` in `~/.nuucognition/orbh/settings.json` (`ORBH_SETTINGS_PATH` overrides the file) | `flint orbh profiles default set <target>...` / `unset`, or step 4 of `flint setup` |
| Shipped | `claude/o55h`, `codex/a6h` | — |

```bash
flint orbh profiles default [--json] [-p <dir>]          # The list, the layer of each entry, the state of each target, the selected target
flint orbh profiles default set codex/a6h claude/o55h    # The machine layer
flint orbh profiles default set --flint claude/o55h      # The Flint layer of this Flint
flint orbh profiles default unset [--flint]              # Remove a layer; the output names the list that applies then
```

Rules:

- **An explicit target never falls back.** When it is not available, the launch refuses before it makes a session: `The target <t> is not available: <reason>. An explicit target does not fall back.`
- **The account is checked.** The check uses the account of the launch: `--account`, else the account of a dispatcher of the same runtime, else the agent mind or the worker account, else the default account. An account never moves to another runtime.
- **Launch only (v1).** The selection happens once, when a session launches. A running or resumed session keeps its target; a limit in the middle of a turn does not switch it.
- `flint orbh agent`, `flint orbh worker`, the workflow `--target default` (the default), and the NUU Flint plugin (an empty profile) use the list too.
- Skip reasons and their next commands: `<cli> is not installed` → `npm install -g @anthropic-ai/claude-code` / `npm install -g @openai/codex`; `the profile <t> does not exist` → `flint orbh profiles <runtime>`; an unknown account → `flint orbh auth list <runtime>`; `the account <runtime>/<name> is limited until <time>` → `flint orbh auth usage <runtime>`; an expired Claude login → `claude auth login` (with `CLAUDE_CONFIG_DIR` of the account home for an account).

## The Machine Config

The machine config (schema `orbh-machine-config/1`) is the read model of the profiles, the accounts, and the default targets of one machine. `flint orbh machine-config --json` prints it, and `GET /orbh/machine-config` of the Flint server serves the same JSON. An app reads it to show the targets that this machine can start (for example the Generic Launcher, `@nuucognition/orbh-launcher`). It reads only local files and holds no path, email, token, usage number, or account home id.

| Field | What it holds |
|-------|---------------|
| `machine` | `name` and `displayName` (the NUU config), `platform`, `arch`, `flintVersion` |
| `runtimes` | Each runtime of a harness, and each runtime that has profiles but no harness: `runtime`, `label`, `available` (its CLI is found; never a path) |
| `profiles` | The effective profile set (`profiles.json` over `default.json`): `runtime`, `name`, `target`, and `title`, `description`, `model`, `effort`, `isDefault` when set |
| `accounts` | The accounts of each runtime with account homes: `runtime`, `name`, `isDefault` (the default of the machine), `manualOnly`. A deactivated account is left out |
| `defaultTargets` | The machine layer, else the shipped list (`layer`: `machine` or `shipped`; never the Flint layer), each target with `available`, and `selected`: the first available target, or null |
| `launcher.sessionProfiles` | The ordered allow-list of the launcher (`sessionProfiles` in `~/.nuucognition/orbh/settings.json`). Empty means all profiles |

`hash` is the sha256 of the canonical JSON of every field except `readAt` and `hash`. The same config gives the same hash. A change of a profile, an account, the default target list, or the allow-list changes it.

## The Live Profile Set (verify with `flint orbh profiles`)

As observed on 2026-09-16, regenerated from live `flint orbh profiles` after `flint orbh profiles update` reported the shared layer already up to date. The Opus 5.5 row was added on 2026-09-27. The Haiku 5.5, Sonnet 5.5, GPT-6.1 Sol, and Grok 4.7 rows were added on 2026-10-08 from the shared `default.json`. On 2026-11-10, the Fable 5.2, GPT-6.1 Terra, and GPT-6 Luna rows were added, and the Opus 4.8, Opus 5, Sonnet 5, Fable 5, and GPT-5.6 rows were removed. On 2026-11-21 (NUU Orbh Task 775), the `agy` runtime and the GPT-6.2 Astra and Sol rows were added to the shared layer (commit `f0afddc` of `NUU-Cognition/orbh-profiles`). The code pattern is `<model-family><effort>`: `f52` = Fable 5.2, `f51` = Fable 5.1, `o55` = Opus 5.5, `s55` = Sonnet 5.5, `h55` = Haiku 5.5, `a62` = GPT-6.2 Astra, `a6` = GPT-6 Astra, `s62` = GPT-6.2 Sol, `s61` = GPT-6.1 Sol, `t61` = GPT-6.1 Terra, `l6` = GPT-6 Luna, `g47`/`g46`/`g45` = Grok 4.7/4.6/4.5. The `agy` codes are in § `agy`. Effort suffixes are `l` (low), `m` (medium), `h` (high), `xh` (xhigh), `mx` (max), `u` (ultra — Terra only), `uc` (ultracode — Claude Code multi-agent mode at xhigh).

Runtime availability on this machine (`flint orbh runtimes`, 2026-11-21): `agy`, `claude`, `codex`, `cursor`, `grok`, `hermes`, `kimi`, `muse`, `opencode`, and `thin` are installed. `droid` is a registered name but is **not installed**. `cursor`, `droid`, `hermes`, `kimi`, and `muse` have **no profiles** in the shared layer — do not target them with a profile.

### `claude`

| Code | Model | Effort | Notes |
|------|-------|--------|-------|
| `f52uc` / `f52mx` / `f52xh` / `f52h` / `f52m` / `f52l` | Fable 5.2 (`claude-fable-5-2`) | ultracode / max / xhigh / high / medium / low | Newest Claude — highest capability (released 2026-11-09). The API default effort is `high` |
| `f51xh` / `f51h` | Fable 5.1 (`claude-fable-5-1`) | xhigh / high | Previous Fable generation. Only these two efforts exist; there is no `f51m`, `f51mx`, or `f51uc` |
| `o55uc` / `o55mx` / `o55xh` / `o55h` / `o55m` / `o55l` | Opus 5.5 (`claude-opus-5-5`) | ultracode / max / xhigh / high / medium / low | Newest Opus. `claude/o55h` is the first target of the shipped default target list. The workflow child target (`workflow after` / `after-procedure` `--target`) is `default`: the default target list |
| `s55uc` / `s55mx` / `s55xh` / `s55h` / `s55m` / `s55l` | Sonnet 5.5 (`claude-sonnet-5-5`) | ultracode / max / xhigh / high / medium / low | Newest Sonnet. Best speed/intelligence balance; everyday default. The API default effort is `high` |
| `h55uc` / `h55mx` / `h55xh` / `h55h` / `h55m` / `h55l` | Haiku 5.5 (`claude-haiku-5-5`) | ultracode / max / xhigh / high / medium / low | Smallest and fastest Claude (released 2026-10-07). 1M context, 128K output. The API default effort is `medium`. Use it for classification, routing, extraction, and wide subagent fan-outs |

The `*uc` profiles pass `--settings {"ultracode":true}` in addition to `--effort xhigh`.

### `codex`

| Code | Model | Effort | Notes |
|------|-------|--------|-------|
| `a62mx` / `a62xh` / `a62h` / `a62m` / `a62l` | GPT-6.2 Astra (`gpt-6.2-astra`) | max / xhigh / high / medium / low | Newest Astra, the most capable Codex model; no `ultra` profile |
| `s62mx` / `s62xh` / `s62h` / `s62m` / `s62l` | GPT-6.2 Sol (`gpt-6.2-sol`) | max / xhigh / high / medium / low | Mid-tier, Astra-class model of GPT-6.2; no `ultra` profile |
| `a6mx` / `a6xh` / `a6h` / `a6m` / `a6l` | GPT-6 Astra (`gpt-6-astra`) | max / xhigh / high / medium / low | Previous Astra; no `ultra` profile. `codex/a6h` is the fallback of the shipped default target list |
| `s61mx` / `s61xh` / `s61h` / `s61m` / `s61l` | GPT-6.1 Sol (`gpt-6.1-sol`) | max / xhigh / high / medium / low | Mid-tier, Astra-class model of GPT-6.1; no `ultra` profile |
| `t61u` / `t61mx` / `t61xh` / `t61h` / `t61m` / `t61l` | GPT-6.1 Terra (`gpt-6.1-terra`) | ultra / max / xhigh / high / medium / low | Balanced everyday workhorse, lower cost than Sol. The only Codex model with an `ultra` profile. Needs Codex CLI 0.159.0 or later |
| `l6mx` / `l6xh` / `l6h` / `l6m` / `l6l` | GPT-6 Luna (`gpt-6-luna`) | max / xhigh / high / medium / low | Fast/affordable; no `ultra` profile |

### `gemini`

> [!warning] Profiles exist, the runtime does not
> `gemini` profiles are still in the registry, but `gemini` is **not** a registered runtime — `flint orbh runtimes` does not list it, and `launch --help`'s target list omits it. Do not recommend `gemini/*`. The Gemini models run through the `agy` runtime (§ `agy`).

| Code | Model | Notes |
|------|-------|-------|
| `pro` | Gemini 3.1 Pro | Complex reasoning and coding |
| `flash` | Gemini 3 Flash | Fast, lightweight tasks |

### `grok`

| Code | Model | Effort | Notes |
|------|-------|--------|-------|
| `g47xh` / `g47h` / `g47m` / `g47l` | Grok 4.7 (`grok-4.7`) | xhigh / high / medium / low | Newest Grok (Grok Build) |
| `g46xh` / `g46h` / `g46m` / `g46l` | Grok 4.6 (`grok-4.6`) | xhigh / high / medium / low | Previous generation |
| `g45h` / `g45m` / `g45l` | Grok 4.5 (`grok-4.5`) | high / medium / low | Previous generation |
| `c25` | Grok Composer 2.5 Fast (`grok-composer-2.5-fast`) | — | Fast composition |

### `opencode`

| Code | Model | Notes |
|------|-------|-------|
| `fireworks-kimi` | Kimi K2.5 Turbo | Routed through the Fireworks provider (`fireworks-ai/.../routers/kimi-k2p5-turbo`) |
| `fireworks-minimax` | Minimax 2.7 | Routed through the Fireworks provider (`fireworks-ai/.../models/minimax-m2p7`) |

The earlier `opencode/solxh`, `opencode/solh`, `opencode/k3`, and `opencode/dsfmx` profiles are gone from the shared layer.

### `agy`

The Antigravity CLI (`agy` 1.5.13). Each profile passes `--model <id>` with an exact id of `agy models`; most ids end with a reasoning level. The list on 2026-11-21 had 23 ids, and each one has a profile. A profile with a model id that has no level and an `effort` passes `--effort` too (`model: "gemini-3.8-flash"` with `effort: "low"` runs `gemini-3.8-flash-low`); agy refuses a model id with a level and a different `--effort`, so Orbh then sends no `--effort` and prints a warning.

| Code | Model | Effort | Notes |
|------|-------|--------|-------|
| `n4xh` / `n4h` / `n4m` / `n4l` | Gemini 4 Neon (`gemini-4-neon-<level>`) | xhigh / high / medium / low | Newest Gemini of agy (agy 1.5.12 and later) |
| `h4xh` / `h4h` / `h4m` / `h4l` | Gemini 4 Hydrogen (`gemini-4-hydrogen-<level>`) | xhigh / high / medium / low | |
| `a4h` / `a4m` / `a4l` | Gemini 4 Argon (`gemini-4-argon-<level>`) | high / medium / low | |
| `orn` | Orchestrator Neon (`gemini-pro-orchestrator-neon`) | — | The orchestrator model of Antigravity on Neon |
| `ora` | Orchestrator Argon (`gemini-pro-orchestrator-g1-pro`) | — | The orchestrator model of Antigravity on Argon |
| `f38h` / `f38m` / `f38l` | Gemini 3.8 Flash (`gemini-3.8-flash-<level>`) | high / medium / low | Fast and cheap |
| `o55h` / `o55m` / `o55l` | Claude Opus 5.5 through agy (`claude-opus-5-5-<level>`) | high / medium / low | Prefer `claude/o55*` for Claude work |
| `s55h` / `s55m` / `s55l` | Claude Sonnet 5.5 through agy (`claude-sonnet-5-5-<level>`) | high / medium / low | Prefer `claude/s55*` for Claude work |
| `oss120` | GPT-OSS 120B (`gpt-oss-120b-medium`) | medium | Open-weight model; 131k context |

An agy session reports its context occupancy (the Page `CONTEXT` line) from the token counts of its transcript, and works with `flint orbh ensure` (Task 775). `flint orbh auth ccusage` shows the agy usage in the rows of the agent Antigravity: ccusage reads agy itself. The former local codes (`agy/f36h`, `agy/p31h`, `agy/o46t`, `agy/s46`, …) named models that agy no longer lists, and no longer resolve.

### Runtimes without profiles

`kimi` (Kimi Code CLI), `droid`, `cursor` (Cursor Agent CLI, command `cursor-agent`), `hermes`, and `muse` (command `muse`) are registered runtime names — they appear in every target list — but the shared layer defines no profiles for them, except `muse/default` and `muse/small-default`. `flint orbh runtimes` shows each of them installed on this machine except `droid`. A bare `cursor` target launches with no profile args. Their former profile codes (`kimi/k3`, `kimi/k3mx`, …) no longer resolve.

## Choosing a Profile

Pick by task, not by habit. Workspace guidance:

| Task Type | Suggested target | Why |
|-----------|------------------|-----|
| Implement code, refactor, write tests | `codex/s61xh` (workspace default subagent; `codex/t61xh` for cheaper balanced) | GPT-6.1 Sol / Terra at xhigh |
| Research, design, review, Mesh artifacts | `claude/f52xh` (or `claude/o55mx` / `claude/f52mx`) | Strongest Claude reasoning |
| Long standing multi-stage coding session | `claude/f52uc` / `claude/o55uc` / `claude/s55uc` | Ultracode: xhigh effort + standing dynamic-workflow orchestration |
| Everyday balanced Claude work | `claude/s55h` or `claude/s55xh` | Sonnet 5.5 — speed + intelligence |
| Fast / lightweight / cheap | `claude/h55m` / `claude/h55l`, `claude/s55l`, `claude/s55m`, `codex/l6l` / `codex/s61l` | Lower cost, quick turnaround. Haiku 5.5 is the cheapest Claude model |
| Very large context (whole-repo reads, long transcripts) | All current Claude models ship 1M context | No special `[1m]` suffix needed on current models |
| Parallel batch throughput (wide fan-outs) | `claude/h55m`, `codex/s61m` / `codex/t61m` / `codex/l6m` / `claude/s55m` | Good throughput per dollar |
| Hardest single-task reasoning | `codex/a6mx` / `codex/a6xh`, `claude/f52mx`, `codex/t61u` | GPT-6 Astra or Fable 5.2 at max depth, or Terra ultra (Codex auto task delegation) |
| Second opinion / cross-model review | `grok/g46xh` / `grok/g46h`, `opencode/fireworks-kimi`, `opencode/fireworks-minimax` | Different model family, different failure modes (prefer these over `gemini/*` — see the runtime caveat above) |

Rules of thumb:

- **Default subagent for code work is `codex/s61xh`** — the standard delegation target in this workspace (see [[dev-knw-foh-orchestrator]]).
- **Claude tier pick:** Fable 5.2 is the newest and most capable, with all six efforts. Fable 5.1 stays available with only `h` and `xh`. Sonnet 5.5 for everyday speed/intelligence balance.
- **Codex tier pick:** Astra (GPT-6) for the hardest work; Sol (GPT-6.1) for hard open-ended work; Terra for everyday; Luna for clear high-volume tasks. Only Terra has `ultra`.
- **Effort is the main dial within a family.** Drop from `xh`/`mx` to `m` when the task is mechanical or you're fanning out wide; climb to `mx`/`u` only when the task genuinely needs maximum depth (or ultra's subagent delegation).
- When in doubt, run `flint orbh profiles` and read the descriptions — the live listing is the source of truth, not this table.

## Managed Claude Settings (`flint orbh claude doctor | config`)

Launch profiles pick the model and effort for one session. A second, durable layer asserts a small set of `settings.json` keys on **every Claude config home** Orbh knows about: the user's `~/.claude` plus every account home from `flint orbh auth list`. This is the Claude slice of [[(Spec) Orbh Harness Configuration Management]].

Built-in policy:

| Key | Value | Since | Why |
|-----|-------|-------|-----|
| `autoMemoryEnabled` | `false` | — | Orbh sessions must not accumulate Claude auto-memory across workspaces and accounts |
| `bashEditDiffEnabled` | `false` | 2.1.271 | Bash edit diffs append unrelated file diffs to every Bash tool result |

```bash
flint orbh claude doctor [--json] [--wide]                 # installed version + one row per home, one state per key
flint orbh claude config diff [--json]                     # same inspection; exits 1 on any drift
flint orbh claude config apply [--dry-run] [--json]        # write the keys into every home
flint orbh claude config apply --account <name>            # one account only ("user" = ~/.claude)
flint orbh claude config apply --home <path>               # one arbitrary config directory
flint orbh claude config update [--dry-run] [--json]       # bring every home up to date by force, then show doctor
```

`config update` is the one-shot verb: it force-applies to every home (refreshes each home's provenance even when no key changed, and replaces an unreadable `settings.json` after moving it aside as `settings.json.orbh-broken.<timestamp>`), then prints the doctor table and exits 1 if any home is still not in sync. `--no-force` limits it to homes that drift. `config apply --force` gives the same force behaviour for one account or path.

Key states are a **content comparison** between the policy and the file on disk, never a timestamp: `in-sync`, `drifted` (present, different value), `unmanaged` (absent), `inert` (binary older than `since`), `unreadable` (settings.json is not valid JSON). A hand edit to any home shows as `drifted` on the next `diff` or `doctor`. `apply` rewrites only the managed keys, atomically, and leaves every other key alone. It also writes `<home>/orbh-managed.json` with the apply time, Claude version, keys, and a content hash — provenance for the APPLIED column, not the source of truth.

**Launch injection.** Independently of `apply`, every Orbh launch, resume, and interactive spawn of Claude folds the managed keys into the `--settings` argument, merged with any profile-supplied settings JSON (for example the ultracode profiles' `{"ultracode":true}`) into one flag. CLI flags outrank every settings file, so an un-applied or hand-edited home cannot turn the keys back on for an Orbh session. Set `ORBH_CLAUDE_MANAGED_SETTINGS=0` in the environment to skip injection.

**Extending the policy.** Create `~/.nuucognition/orbh/policies/claude.json`:

```json
{ "settings": { "cleanupPeriodDays": 30, "bashEditDiffEnabled": null }, "since": { "cleanupPeriodDays": "2.0.0" } }
```

`settings` adds or overrides keys; `null` removes a built-in key from management. `since` marks the first Claude version that honours a key. The file is merged over the built-in policy at every read.

## Changing the Profile of an Existing Session

Which verb you want depends on **one question: same runtime, or different?**

```bash
# SAME runtime — keeps the conversation
flint orbh profiles switch <runtime/profile>

# DIFFERENT runtime — discards the native context, carries your handoff
flint orbh compact start
flint orbh compact handoff --into <runtime/profile> [--account <name>]
```

### `profiles switch` — same runtime, conversation preserved

A self-target verb, the sibling of `auth migrate` (which also takes `--session <id>` for another session; `profiles switch` does not). It closes the run at a turn boundary, commits the new profile (and the model that profile pins), and **resumes the same native session id** under the new model/effort. Nothing on disk moves; the account home is unchanged.

- **Interactive**: the pane swaps its child in place and you keep talking.
- **Headless / subagent**: nothing is respawned — the stored profile is reapplied at every spawn, so the switch lands at the session's next wake. A live turn is **killed** at a deliberate boundary (`endReason: profile-switched`) rather than refused: a running child's argv is already fixed, so leaving it alive would record a profile it is not using.
- **Cross-runtime is refused**, with the compaction commands printed. A conversation cannot cross runtimes; that is not a limitation of the verb but of what a native transcript is.
- A bare runtime is refused — the target must be an explicit `runtime/profile` registry key.

The run it ends is stamped `endReason: 'profile-switched'` — a deliberate boundary like `compacted`, `switched`, and `migrated`, so it never mints a liveness notice or enters the un-returned reaper.

### `compact handoff --into` — different runtime

Still the right verb when the runtime itself must change, and the only one that can. Full doctrine in [[dev-knw-foh-compaction]]. It also accepts `--account`, so a cross-runtime move can pick the destination account in the same step.

### Orb agents

```bash
flint orbh agent profile <name> <runtime/profile>   # declaration + live body
```

Writes `target:` in the agent's mind **and** switches the live body when the target is same-runtime. The declaration is what the agent's *next* body uses; the switch is what the *current* one does. The output always says which parts landed, because they can legitimately diverge — a cross-runtime target reaches only the next body. `--mind-only` writes the declaration alone.

### Accounts are the neighbouring case

`flint orbh auth migrate <account>` moves a session to another account of the same runtime, also preserving the conversation — see [[dev-knw-foh-cli]].

## Maintaining the Shared Layer

`~/.nuucognition/orbh/default.json` is the synced canonical shared layer, pulled from `https://github.com/NUU-Cognition/orbh-profiles.git`. `~/.nuucognition/orbh/profiles.json` is an optional local override layer; it is untouched by sync and wins for matching runtime/profile names. Never add personal profiles to `default.json` — `profiles update` overwrites it.

The header line of `flint orbh profiles` names the override path (`profiles.json`) even when that file does not exist. On this machine there is **no** `profiles.json`, so the effective set **is** the shared `default.json`. A machine with an override will show a different set; the live listing on that machine, not any table (including the one above), is the source of truth.

```bash
flint orbh profiles update      # Replace local default.json from the canonical shared layer; preserve profiles.json
flint orbh profiles push        # Publish local default.json to the shared profiles repo (maintainers only)
```
