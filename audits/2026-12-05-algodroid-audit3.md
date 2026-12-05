# Antigravity ToS Analysis: AlgoDroid (third audit)

**Verdict:** Compliant, with three low-severity, latent Needs-review hardening gaps.
**Date:** 2026-12-05
**Pattern:** Headless (`agy -p`, one process per turn, used as a tool or subagent)
**Sources reviewed:** `Algodyne-Corporation/algodroid@9fa0cf67c31033e9eca8d44464c5ec7f7b4ac1a0` (main, #367; depth-1 clone, so I did not check that #364 is an ancestor).
- **Files read:** `src/services/antigravity/runner.ts`, `src/tools/antigravity-tools.ts`, `src/commands/agy.ts`, `src/llm-proxy/laneFailover.ts`, `tools/gateway-models/{catalog,settings,main,types}.ts`, `tools/sync-gateway-models.ts`, `packages/utils/src/models/liveGatewayModels.ts`, README, and the reflex, exec-group and confirmation code.
- **Repo-wide `rg`:** `antigravity|agy|cloudcode|v1internal|\.gemini/|oauth2.googleapis|retrieveUserQuota|fetchAvailableModels|SSH_TTY|SSH_CONNECTION|LD_PRELOAD|keyring|acp`. It found no Google endpoints, token reads, env spoofing or rotation.
- **Deployed-tree check:** `cmp` shows `~/.local/share/algodroid` is byte-identical to main for `tools/gateway-models/{catalog,settings,main}.ts` and `src/llm-proxy/laneFailover.ts`. It also matches for `runner.ts`, `antigravity-tools.ts`, `agy.ts` and `liveGatewayModels.ts`.
- **Local state:** `~/.algodroid/settings.json` and `~/.cache/algodroid/gateway-catalogue.json` contain no `antigravity` or `agy` ids.
- **Synthetic probe:** I ran `antigravityRefusal`, `select` and `antigravityEntryRefusal` on made-up routes in a throwaway script. I did not run the harness or `agy`.

## Summary
The `agy` subagent path is unchanged and sound. Antigravity is refused as a lane, a catalog route and a carried-over session alias. The prior `sessionAliases` hole is fixed. What remains is narrow: matchers that key on the string "antigravity", and one live-refresh path that does not re-filter.

## Evidence
### Compliant aspects
- **Runner:**
  - `buildAgyRunArgs` emits `--output-format=json --mode=… -p=<prompt>`, and `agy models` is the only other invocation.
  - `buildAgyEnvironment` is an allowlist, with `HOME = realHome()` so `agy` uses its own sign-in.
  - There is no ACP, no token read, no system-prompt injection and no usage API.
- **Agent ownership:** `/agy` and `antigravity_run` send the prompt verbatim. The result is `agy`'s own `status`, `response` and `conversation_id`.
- **Confirmation:** `accept-edits` and `auto` modes are HIGH risk and require confirmation. `antigravity_run` is removed in read-only exec mode.
- **Lane failover:** `ANTIGRAVITY_ID = /antigravity/i` rejects matching ids in `isLaneModelId`. `buildLaneLadder` also calls `resolvesToAntigravity`, which checks a custom model's `model`, `displayName`, `provider` and `baseUrl`.
- **Catalog:** `antigravityRefusal` checks `id`, `owned_by`, `provider`, `worker_id`, `profile_id` and `account_label`, plus a `^agy(-|$)` token on provider and worker. `refusalThroughAliases` follows `profile_id`. My probe confirmed `select(all:true)` drops an `agy` alias to `omp/antigravity-cli/x` and a second alias to that `agy`.
- **Final gate:** `keepAllowed` is applied inside `sessionAliases` and again over the merged list in `main.ts`.
- **README:** line 39–42 states the "subagent only" pattern.

### Violations / Risks (all latent: the live catalog publishes no Antigravity route)
- **[Needs-review, low] Id-only `agy` matching.** The `agy` token is tested only on `gateway.provider` and `gateway.worker_id`.
  - `catalog.ts` `antigravityRefusal` uses `/antigravity/i` on `item.id`, so a bare `agy`, `agy-main` or `custom:gw-agy-…` id with no other signal is listed. The probe confirmed this.
  - `antigravityEntryRefusal` and `isLaneModelId` have no `agy` token at all.
  - A route whose provider is `cloudcode` or `google-gemini-cli` is also not matched. Gemini CLI has separate terms, so this is informational.
- **[Needs-review, low] Live refresh does not re-filter carried-over entries.** In `packages/utils/src/models/liveGatewayModels.ts`, `apply()` seeds `knownModels` from any `custom:gw-*` entry in settings layers, and `retainActiveModels` re-publishes it as "· unavailable" for an active session. The sync output is filtered, but that carry-over is not. It needs a stale Antigravity entry in a settings layer, and none exists today.
- **[Needs-review, low] Gateway-opaque routes are unchecked.** Router, pool and mesh-peer ids such as `router:*` or `pool:*` that front an Antigravity profile pass the matchers, as the probe showed. User-authored `customModels` entries and `--model` ids that skip sync are not filtered, by design. The gateway audit owns these.

## Prior findings
| Finding (original or re-audit) | Status | Evidence |
|---|---|---|
| Lane failover treats `antigravity/*` as a lane | Fixed | `isLaneModelId` rejection |
| Tests and docs use `antigravity/*` fallbacks | Fixed | Only negative tests remain |
| Telemetry labels `antigravity/` | Fixed | No match in `turnTelemetry.ts` |
| No Antigravity exclude in the catalog | Fixed | `antigravityRefusal` and `refusalThroughAliases` |
| README missing the `agy -p` statement | Fixed | README lines 39–42 |
| `sessionAliases` carry-over bypasses the refusal | Fixed | `return keepAllowed(oldIds.flatMap(aliasFor))` |
| Matcher ignores `provider`, `worker_id`, bare `agy` | Partially fixed | Provider, worker and `owned_by` are covered. The `agy` token is not applied to ids, entries or lanes, and the opaque-route gap remains. |
| `isLaneModelId` ignores the entry's `model` | Partially fixed | `resolvesToAntigravity` covers custom models. `isLaneModelId` is still id-only. |
| `SLUG_PREFIX` lists `antigravity` | Fixed | No match in `PowerlineStatusLine.tsx` |
| Optional `agy usage` | N/A | No usage reader exists |

## Per-path verdicts
| Path | Verdict |
|---|---|
| `/agy`, `antigravity_run`, `antigravity_models` | Compliant |
| `runner.ts` spawn, env, credentials | Compliant |
| Lane failover | Compliant (`agy` token gap noted) |
| Gateway sync and session aliases | Compliant |
| Live refresh `apply` and `knownModels` | Needs-review (low) |
| Opaque pool, router and mesh ids | Needs-review (low) |
| Deployed tree | Matches main |

## Recommendations
1. Apply `antigravityEntryRefusal` in `LiveGatewayModels.apply` and `retainActiveModels`.
2. Add the `^agy(-|$)` token to `item.id`, to `antigravityEntryRefusal`, and to `isLaneModelId` / `resolvesToAntigravity`.
3. Have the gateway publish a refusable `provider` for Antigravity-backed pool and router ids.

## Uncertainties
- I did not run tests, the live catalog or `agy`.
- I did not confirm whether AlgoBot bridge Bots or the daemon expose `antigravity_run` to other users; I found no multi-user serving path.
- Gateway-side routing and `agy` behavior are outside this repo.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `packages/utils/src/models/liveGatewayModels.ts`, `tools/gateway-models/catalog.ts`, `src/llm-proxy/laneFailover.ts`
