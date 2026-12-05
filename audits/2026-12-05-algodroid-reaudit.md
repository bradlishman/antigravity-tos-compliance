# Antigravity ToS Analysis: AlgoDroid (re-audit)

**Verdict:** Compliant, with two low-severity hardening notes (Needs-review only if you count them)
**Date:** 2026-12-05
**Pattern:** Headless (`agy -p`, one process per turn, used as a tool or subagent)
**Sources reviewed:** `Algodyne-Corporation/algodroid@bf7906f47aa7e7578fccbb137dd23b3433825f3b` (main, includes #363). Depth-1 clone, so I could not confirm `5bad4d4d` is an ancestor; I confirmed the fix by file content instead. Files: `src/services/antigravity/runner.ts`, `src/tools/antigravity-tools.ts`, `src/commands/agy.ts`, `src/llm-proxy/laneFailover.ts`, `src/telemetry/turnTelemetry.ts`, `tools/gateway-models/{catalog,settings,main}.ts`, `tools/sync-gateway-models.ts`, `README.md`, tests. I also ran repo-wide greps for `antigravity|agy|cloudcode|v1internal|\.gemini|oauth2.googleapis|SSH_TTY|SSH_CONNECTION|retrieveUserQuota|fetchAvailableModels`.

## Summary
All prior findings are fixed. Antigravity is now refused as a lane or gateway route at both entry points, and the `agy` subagent path is unchanged and compliant. The grep found no token reads, internal Google endpoints, env spoofing or account rotation. Remaining gaps are narrow and latent, because the live catalog publishes no Antigravity route.

## Evidence
### Compliant aspects
- **Runner:** `runner.ts` `buildAgyRunArgs` emits `--output-format=json --mode=… -p=<prompt>`. `buildAgyEnvironment` uses an allowlist and sets `HOME` so `agy` finds its own sign-in. Prompts go through verbatim. There is no ACP, system-prompt injection, usage API or token read.
- **Lane failover:** `laneFailover.ts` has `ANTIGRAVITY_ID = /antigravity/i`, and `isLaneModelId` has `if (ANTIGRAVITY_ID.test(trimmed)) return false;`. `buildLaneLadder`, `canRotate` and `next` all go through it. `tests/laneFailover.test.ts` "Antigravity is never a model lane" covers `antigravity/x`, `omp/antigravity-cli/x` and `custom:gw-omp-antigravity-cli-x`.
- **Catalog:** `catalog.ts` `antigravityRefusal` is applied in `refusalThroughAliases`, which follows the `profile_id` chain. `select()` skips any route in the resulting `refused` map before the `selection.all`, include, usage and `pulled` checks. `pulled` also excludes refused targets, so a short alias cannot resurrect a refused route.
- **Telemetry and docs:** the `antigravity/` provider label is gone from `turnTelemetry.ts`. `README.md` states "Antigravity as a subagent only … never as a model lane, fallback or gateway route" and names the `agy -p` pattern.
- **Live catalog:** `list_models` today contains no id matching `antigravity` or `agy`.
- **Deployed tree:** `~/.local/share/algodroid` has the same bytes as main for `catalog.ts`, `laneFailover.ts`, `runner.ts`, `antigravity-tools.ts`, `agy.ts`, `turnTelemetry.ts` and `settings.ts`. The bundle `dist/chunk-b08xqv05.js` and `dist/chunk-mdrpm7pq.js` contain `z=/antigravity/i; function w(e){… }`, the compiled `isLaneModelId`.

### Violations / Risks
- **[Needs-review, low]** `settings.ts` `sessionAliases` re-adds `previousModels(...).get(old)`, the entry from the previous sync, for any session-referenced `custom:gw-*` id. This happens after `collect()` in `main.ts` (`models = [...models, ...sessionAliases(...)]`), so it skips `antigravityRefusal`. A stale `custom:gw-omp-antigravity-cli-*` entry written by an old sync could stay listed indefinitely. This is latent: the gateway publishes no such route.
- **[Needs-review, low]** The matcher tests only `item.id` and the `profile_id` chain. `gateway.provider`, `gateway.worker_id`, a bare `agy` id with no `profile_id`, and `router:*` or pool ids are not inspected. A route that hides Antigravity behind an opaque id would pass. `isLaneModelId` also checks only the id string, not `ModelEntry.model`.
- **[Informational]** `PowerlineStatusLine.tsx` `SLUG_PREFIX` still lists `antigravity` as a display-label prefix. It affects labels only.

## Prior findings
| Prior finding | Status | Evidence |
|---|---|---|
| Lane failover accepts `antigravity/*` | Fixed | `isLaneModelId` rejection, plus tests |
| Tests and docs use `antigravity/*` fallback ids | Fixed | The only `antigravity/` fixtures left are negative tests |
| Telemetry labels `antigravity/` as a provider | Fixed | The label no longer appears in `turnTelemetry.ts` |
| Gateway catalog has no Antigravity exclude | Fixed (see the `sessionAliases` and matcher-gap notes above) | `antigravityRefusal`, `refusalThroughAliases` |
| Add the `agy -p` pattern statement to the README | Fixed | `README.md` line 40 |
| Optional: `agy usage` for quota | Not applicable | No usage reader exists, which is compliant |

## Per-path verdicts
| Path | Verdict |
|---|---|
| `/agy` and `antigravity_run` / `antigravity_models` | Compliant |
| `runner.ts` spawn, env and credentials | Compliant |
| Lane failover ladder and rotation | Compliant |
| Gateway sync (`select`, `collect`) | Compliant |
| `sessionAliases` carry-over | Needs-review (low) |
| Matcher coverage of non-id fields and opaque pools | Needs-review (low) |
| Deployed tree `~/.local/share/algodroid` | Contains the fix |

## Recommendations
1. Filter `sessionAliases` output through `antigravityRefusal`, checking both `id` and `model`.
2. Extend the refusal to also check `gateway.provider`, `worker_id` and the literal `agy`. In `isLaneModelId`, resolve the entry's `model` as well as its id.
3. Remove `antigravity` from `SLUG_PREFIX`.

## Uncertainties
- I could not verify the `5bad4d4d` ancestry in the depth-1 clone.
- I did not execute any tests.
- Gateway-side routing (pools, router policies, mesh peers) and `agy` behavior are outside this repo; the gateway audit covers them.
- User-authored `customModels` entries are not filtered, by design.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `tools/gateway-models/settings.ts`, `tools/gateway-models/catalog.ts`, `src/llm-proxy/laneFailover.ts`
