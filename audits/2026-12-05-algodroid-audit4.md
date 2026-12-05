# Antigravity ToS Analysis: AlgoDroid (fourth audit)

**Verdict:** Compliant. Four low, latent hardening gaps remain; none breaches §6, and the live catalog publishes no Antigravity route.
**Date:** 2026-12-05
**Pattern:** Headless (`agy -p`, one process per turn, as a tool or subagent)
**Sources reviewed:** `Algodyne-Corporation/algodroid@16fa80418fc40917bb0c15f2bc0f66f766c6da9b`, main, #368, depth-1 clone. I did not run tests, the harness or `agy`, and made no Google calls.

## Deployed tree
`cmp` shows `~/.local/share/algodroid` is byte-identical to main for:
- every file in `tools/gateway-models/*.ts`
- `packages/utils/src/models/{liveGatewayModels,antigravity}.ts`
- `src/llm-proxy/laneFailover.ts`
- `runner.ts`, `antigravity-tools.ts`, `agy.ts`, `tools/sync-gateway-models.ts` and `tools/agent-env.sh`

`dist/chunk-gvzkxnp5.js` contains the compiled `agy` token regex.

## Summary
The delegation path is unchanged and compliant. One matcher, `namesAntigravity`, now gates the catalog, session aliases, live refresh and lane ladder. My probe confirmed it refuses `agy`, `agy-main`, `custom:gw-agy-x` and `omp/agy/x`, and it follows `profile_id` alias chains. Remaining gaps are boundary and field coverage.

## Evidence
### Compliant aspects
- `runner.ts` `buildAgyRunArgs` emits `--output-format=json --mode=… -p=<prompt>` only. There is no ACP and no stream-json.
- The prompt is passed verbatim, so `agy` runs its own loop.
- `buildAgyEnvironment` is an allowlist. It does not pass `GEMINI_API_KEY`, and there are no `SSH_TTY` or `SSH_CONNECTION` spoofs.
- A repo-wide `rg --hidden` found none of: `cloudcode`, `v1internal`, `oauth2.googleapis`, `retrieveUserQuota`, `fetchAvailableModels`, `.gemini/` token reads or `LD_PRELOAD`. `KeyringClient.ts` only credits gemini-cli in a header comment.
- There is no usage reader, no retry or rotation around `agy`, and no multi-user serving path. The AlgoBot bridge is a client to Bots, not a host for AlgoDroid tools.
- Read-only exec removes `antigravity_run`. `accept-edits` and `auto` are HIGH risk.
- Live state: `list_models` returns 0 `antigravity`, `agy`, `cloudcode` or `gemini-cli` ids. `~/.algodroid/settings.json`, the catalog cache and the stamp file have 0 hits.
- The `antigravity-main` gateway profile is `enabled = false` and `surface = "agent"`, which `isChatRoute` rejects anyway.

### Violations / Risks (all Needs-review, low, latent)
1. **Token boundary.** `antigravity.ts` `ANTIGRAVITY_NAME = /antigravity|(?:^|[/:_-])agy(?:$|[/:_-])/i`.
   - Probe: `omp/agy.v1/x`, `agy2` and `agy@work` are not matched.
   - `anti-gravity` and `anti_gravity` are not matched either.
2. **Unscanned catalog fields.** `catalog.ts` `antigravityRefusal` reads only `id`, `owned_by`, `provider`, `worker_id`, `profile_id` and `account_label`.
   - The live schema also carries `gateway.display_name` and `gateway.aliases`.
   - Probe: a route with a neutral id and `display_name: "Antigravity Claude"` is listed.
3. **Fresh live-refresh models are not re-filtered.** `liveGatewayModels.ts` `validateModels` and `apply()` guard carried-over and retained entries, but not freshly fetched ones. They rely on the sync script's `keepAllowed`. `ALGODROID_SYNC_SCRIPT` is set by `tools/agent-env.sh` to the repo script, so this matters only if a user overrides it.
4. **Opaque routes and user config.** `router:*` and pool ids, and user-authored `customModels` or `--model` ids, pass the matchers. That is the gateway's and the user's scope.
   - The `ALGODROID_AGY_BIN` and `ALGODROID_REAL_HOME` overrides are unverified. Pointing `ALGODROID_REAL_HOME` at another user's home would borrow that user's `agy` sign-in.

## Prior findings
| Finding (report) | Status | Evidence |
|---|---|---|
| `antigravity/*` accepted as a lane (1) | Fixed | `isLaneModelId` calls `namesAntigravity` |
| Tests and docs use `antigravity/*` fallbacks (1) | Fixed | Only negative tests remain |
| Telemetry labels `antigravity/` (1) | Fixed | No match in `turnTelemetry.ts` |
| No catalog exclude (1) | Fixed | `antigravityRefusal` via `refusalThroughAliases` |
| README lacks the `agy -p` statement (1) | Fixed | `README.md` 40–42 |
| Optional `agy usage` (1) | N/A | No usage reader exists |
| `sessionAliases` bypass (2) | Fixed | `keepAllowed` in `sessionAliases` and over the merged list in `main.ts` |
| Matcher ignores provider, worker, bare `agy` (2) | Fixed | Fields covered; `agy` token on ids (residual gaps 1–2 above) |
| `SLUG_PREFIX` lists `antigravity` (2) | Fixed | No match in `PowerlineStatusLine.tsx` |
| Id-only `agy` matching (3) | Fixed | `namesAntigravity` on all fields; probe-confirmed |
| Live refresh keeps stale entries (3) | Fixed | `entryNamesAntigravity` in `apply()` seeding and retain; fresh models see gap 3 |
| `isLaneModelId` ignores entry `model` (3) | Fixed in production | `buildLaneLadder` runs `resolvesToAntigravity` via `entryNamesAntigravity`; `isLaneModelId` itself is id-only |
| Opaque pool, router and mesh ids (3) | Still present | Gateway-owned; none published live |

## Per-path verdicts
| Path | Verdict |
|---|---|
| `/agy`, `antigravity_run`, `antigravity_models` | Compliant |
| `runner.ts` spawn, env, credentials | Compliant |
| Lane failover and rotation | Compliant |
| Gateway sync and session aliases | Compliant |
| Live refresh | Compliant (gap 3, low) |
| Matcher coverage (boundary, fields) | Needs-review (low) |
| Opaque pool, router and mesh ids | Needs-review (low) |
| Deployed tree | Matches main |

## Recommendations
1. Widen the boundary to `agy` followed by `[^a-z]` or end of string, and add `anti[-_ ]?gravity`.
2. Scan every string in the catalog item, or at least `display_name` and `aliases`.
3. Run `entryNamesAntigravity` over fresh models in `LiveGatewayModels.refresh`.
4. Have the gateway publish a refusable `provider` for Antigravity-backed pool and router routes.

## Uncertainties
- Gateway-side routing and `agy` behavior are outside this repo.
- I did not run the tests.
- Selecting a Claude or GPT model inside `agy` binds the user to that vendor's terms under §8.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `tools/gateway-models/antigravity.ts`, `tools/gateway-models/catalog.ts`, `packages/utils/src/models/liveGatewayModels.ts`
