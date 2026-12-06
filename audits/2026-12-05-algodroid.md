# Antigravity ToS Analysis: AlgoDroid (fifth audit)

**Verdict:** Compliant. No §6 violations. Two hardening gaps remain, and each needs a deliberate operator or user action to become a violation.
**Date:** 2026-12-05
**Pattern:** Headless (`agy -p`, one process per turn, used as a tool or subagent)
**Sources reviewed:** `Algodyne-Corporation/algodroid@9a125544ac248b353e7ecb6d752b4bb1fc83d30d` (main, #369), depth-1 clone. Files read: `tools/gateway-models/{antigravity,catalog,settings,main}.ts`, `packages/utils/src/models/{antigravity,liveGatewayModels}.ts`, `src/llm-proxy/laneFailover.ts`, `src/services/antigravity/runner.ts`, `src/tools/antigravity-tools.ts`, and `src/services/algobot/{client,syncCore}.ts`. I also ran repo-wide greps for Google endpoints, token files, `SSH_*`, `LD_PRELOAD`, ACP and rotation. I ran a throwaway matcher probe in the temp clone, and I did not run `agy`, the harness or any network call.

## Summary
The `agy` path is unchanged and sound: no ACP, no token read, no Google endpoints, no env spoofing and no rotation. #369 closes the token-boundary, `display_name`/`aliases` and fresh-refresh findings. What remains is opaque routes and user-authored entries, which no in-repo matcher can see. The live gateway catalog publishes no Antigravity route.

## Evidence
### Compliant aspects
- **Runner:** `buildAgyRunArgs` emits `--output-format=json --mode=… -p=<prompt>`. `buildAgyEnvironment` is an allowlist and sets `HOME` to `realHome()`, so `agy` uses its own sign-in. The prompt is sent verbatim, and AlgoDroid's model calls `antigravity_run` as a tool.
- **Confirmation:** `accept-edits` and `auto` modes are HIGH risk and need confirmation.
- **Token boundary:**
  - `namesAntigravity` uses `/anti[-_ ]?gravity|(?<![a-z0-9])agy(?![a-z])/i`.
  - My probe matched `agy`, `agy2`, `agy.v1`, `agy@work`, `agy-main`, `omp/agy9/m`, `AGY`, `anti-gravity`, `Anti Gravity` and `google-antigravity`.
  - It passed `agyle`, `zagy` and `stagy`.
- **Catalog fields:** `antigravityRefusal` calls `findNamedString`, a recursive scan of every string in the item (depth 8). My probe refused items whose only signal was `display_name: "Foo (Antigravity)"` or `aliases:["agy.v1"]`.
- **Fresh refresh:** `validateModels` ends with `value.filter((entry) => !entryNamesAntigravity(entry))`. `apply()` and `retainActiveModels` also skip matching entries. The `kept` filter drops every `custom:gw-*` entry in a layer before the merged list is rebuilt.
- **Other gates:** `keepAllowed` is applied in `sessionAliases` and again in `main.ts`. `isLaneModelId` rejects matching ids, and `buildLaneLadder` runs `resolvesToAntigravity` over the custom model's id, model, display name, provider and URL. Its caller passes `getCustomModels()`.
- **Local state:** the cached catalog (1,032 ids, no `router:`, `pool:` or `mesh` ids) and `~/.algodroid/settings.json` have no Antigravity or `agy` strings.

### Hardening gaps (b): none is a violation today
- **[Needs-review, low] Opaque ids.** A `router:*` or pool id whose item and `profile_id` chain contain no Antigravity string passes every matcher. My probe showed `router:fast` and `pool:p1` pass. This becomes a violation only if the gateway operator publishes such an id with Antigravity behind it. The fix belongs on the gateway side, which the gateway audit owns.
- **[Needs-review, low] User `customModels`.** Entries without a `custom:gw-` prefix are never filtered, and `--model` ids are not scanned. The user would have to write an entry that points at an Antigravity-backed endpoint. The matcher only sees names, so a non-naming `baseUrl` is not caught. `fallbackModels` ids are checked by name only.
- **[Informational] Residual regex edges.**
  - Not matched: a digit before `agy` (`0agy`), non-ASCII or Unicode lookalikes (`ａｇｙ`, a non-breaking hyphen in `anti‑gravity`), and `anti__gravity`.
  - These need adversarial naming.
- **[Informational] `ALGODROID_REAL_HOME`.** This is the intentionally dropped guard.
  - **Source:** `realHome()` in `client.ts` returns it before `passwdHome()`. `buildAgyEnvironment` copies it into the child's `HOME`.
  - **Who sets it:** the launcher, tests and AlgoBot bridge, and it is read from the process environment only. The model and tool inputs cannot set it. `runSchema` has no `HOME`, `env` or `binary` field.
  - **Risk:** it becomes §6(c) only if an operator points it at another person's home that holds a signed-in `agy`, and that needs file access. The host never reads the credentials. The same holds for `ALGODROID_AGY_BIN`, where a user could point at a modified binary.
  - **Judgment:** low risk. Dropping the guard is defensible, since the launcher and tests depend on the variable.

## Prior findings (all four audits)
| Finding | Status | Evidence |
|---|---|---|
| Lane failover treats `antigravity/*` as a lane | Fixed | `isLaneModelId` rejects it |
| Tests, docs and telemetry label `antigravity/` | Fixed | Only negative fixtures remain; telemetry label gone |
| No catalog exclude | Fixed | `antigravityRefusal` via `refusalThroughAliases` |
| README missing the `agy -p` statement | Fixed | README lines 39–42 (carried from audit 3, not re-read) |
| `sessionAliases` carry-over bypasses the exclude | Fixed | `keepAllowed(oldIds.flatMap(aliasFor))` |
| Matcher misses `provider`, `worker_id`, `owned_by` | Fixed | Recursive scan of the whole item |
| `isLaneModelId` ignores the entry's `model` | Fixed | `resolvesToAntigravity` and `entryNamesAntigravity` |
| `SLUG_PREFIX` lists `antigravity` | Fixed | Not found in a repo-wide grep (carried from audit 3) |
| Id-only `agy` token, and `agy2`, `agy.v1`, `agy@work`, `anti-gravity` | Fixed | Regex above; probe confirmed |
| Catalog `display_name` and `aliases` | Fixed | `findNamedString` |
| Fresh live-refresh models not filtered | Fixed | `validateModels` filter |
| Carry-over `knownModels` and `retainActiveModels` | Fixed | `entryNamesAntigravity` guards |
| Opaque `router:` and pool ids | Still present | Probe passes them; gateway-side |
| User `customModels` and `--model` | Still present | By design |
| `ALGODROID_REAL_HOME` guard | Dropped | Low risk, judged above |

## Per-path verdicts
| Path | Verdict |
|---|---|
| `/agy`, `antigravity_run`, `antigravity_models`, runner | Compliant |
| Lane failover | Compliant |
| Gateway sync, `select`, `sessionAliases` | Compliant |
| Live refresh (`validateModels`, `apply`) | Compliant |
| Opaque pool, router and mesh ids | Needs-review (low, gateway side) |
| User `customModels` and `--model` | Needs-review (low, by design) |
| Deployed tree `~/.local/share/algodroid` | Byte-identical to main (see Uncertainties) |

## Recommendations
1. Have the gateway publish a refusable `provider` or `profile_id` for pool and router ids that front Antigravity.
2. Optionally widen the regex to normalize Unicode and strip `0`-`9` before `agy`.
3. Optionally scan the user's `customModels` once at startup and warn.

## Uncertainties
- **Deployed tree:** `cmp` shows `~/.local/share/algodroid` is identical to main for all eight `tools/gateway-models/*.ts` files, `liveGatewayModels.ts`, `antigravity.ts`, `laneFailover.ts`, `runner.ts`, `antigravity-tools.ts` and `agy.ts`. I did not check the compiled bundles.
- I did not run tests, the live gateway or `agy`.
- The clone is depth 1, so I did not check #369's ancestry; the SHA is the fix.
- Gateway routing and `agy` behavior are outside this repo.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `tools/gateway-models/antigravity.ts`, `packages/utils/src/models/liveGatewayModels.ts`, `src/services/algobot/client.ts`
