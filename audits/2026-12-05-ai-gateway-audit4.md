# Antigravity ToS Analysis: ai-gateway (fourth audit, after #1442)

**Verdict:** Needs-review. I found no High red flag. Remaining gaps need an operator config edit, a custom wrapper script, or a host alias to exploit.
**Date:** 2026-12-05
**Pattern:** Extensions only. The collector runs unmodified `agy usage --json`. The gateway spawns no `agy` for chat or jobs. The benchmark lane runs headless `agy --print`.
**Sources reviewed:** `ai-gateway@8e1249d398cd3f95ff3d5bf433ef6cefb7175582` (shallow clone of main, source-only). Live checks were read-only with no POST:
- `/version` on Legion and adreno-macpro both report `8e1249d3…`.
- `list_models` returned 1059 rows. None match `antigravity` or `agy` in id, `owned_by` or provider.
- `gateway.toml` hits are line 45 (a comment) and lines 453/456/464 (`id`, `display_name`, `provider` of the disabled `antigravity-main` profile). Its `[profiles.usage]` block still carries an `omp_identity_key`.

## Summary
Source has no token reads, Google endpoints, language-server probing or Antigravity chat route. All outbound dispatch (`send_to`, `inference.rs::prepare`) passes the name gate. Omp upstreams also pass a listing gate. The remaining risks are name-based matching, a wrapper bypass in the node-agent, the credential-vault mesh, and URL string comparison.

## Prior findings
| # | Finding (report) | Status | Evidence |
|---|---|---|---|
| 1 | Token reads, `v1internal`, spoofed UA (1) | Fixed | `collectors/antigravity.rs`: `.args(["usage","--json"])`. No Google endpoint, `SSH_*` or `csrf` hits in code. |
| 2 | Language-server and CSRF probing (1) | Fixed | `collect_local` is gone. |
| 3 | `omp/google-antigravity/*` chat proxy (1) | Fixed | `refuse_antigravity`, then `refuse_unlisted` in `send_to`. |
| 4 | Image grants, omp bundle patch (1) | Partially fixed | `install-legion-hermes.sh` has no grant. Live `gateway.toml:45` still says "Antigravity image". The omp token scope is unread. |
| 5 | Account rotation via omp ranking (1) | Fixed at the gateway | No route reaches omp for Antigravity. Omp-side behavior is unverified. |
| 6 | Isolation scaffolding (1) | Still present, benign | `ANTIGRAVITY_CREDENTIAL_FILES` is used only for mode checks. |
| 7 | `gemini-cli` worker (1) | Unchanged | Disabled example. It is outside Antigravity §6. |
| 8 | Benchmark copies OAuth files (2) | Fixed | `firecracked-gemini-agent.sh`: "never copies, reads, or writes an agy credential". |
| 9 | `agy` exemption not meter-only (2) | Fixed | `validate_agy_meter` refuses an enabled worker, `-p`, `acp`, `{prompt}`, aliases, pools and routing defaults. |
| 10 | Name-only matcher, bare ids (2) | Fixed, with residuals | `refuse_unlisted` forwards only listed, non-Antigravity rows. See Risks 3 and 4. |
| 11 | Node-agent advertises Antigravity (2) | Partially fixed | The example is gone and `validate_no_antigravity` exists. It does not use `names_agy` (Risk 2). |
| 12 | Doc drift, ADR 0021 (2) | Fixed | ADR 0021 lines 88-91. Stale comments remain at `models.rs:55` and `:524` and `config.rs:183`. |
| 13 | Per-profile `HOME` metering (2) | Fixed | `security.rs:234` now isolates by `HOME`. |
| 14 | Wrapped `agy` evades detection (3) | Partially fixed | `names_agy` covers `env`, `sh -c` and paths in gateway-core only (Risks 1-2). |
| 15 | Listing gate keyed by upstream id (3) | Partially fixed | `validate_no_second_door_to_omp` uses `same_base_url` (Risk 3). |
| 16 | `/adaptive/openai` bypass (3) | Fixed, same residual | `names_antigravity` runs in `proxy.rs`, and the URL check covers adaptive upstreams. |
| 17 | Mesh peers (3) | Fixed at this node | `drop_antigravity` runs at probe. Both nodes run the same SHA. |
| 18 | `GEMINI_HOME` pin stale (3) | Fixed | `isolation_manifest.rs:154` says `HOME` alone. |
| 19 | Live line-45 comment (3) | Still present | Same as 4. |
| 20 | Pool `member_catalog` not re-checked (3) | Fixed | `routing.rs:49-60` rechecks `model_id` and `id`. |

## Per-path verdicts
| Path | Verdict |
|---|---|
| Usage collector (`agy usage --json`) | Compliant |
| Token, endpoint, language-server code | None remains |
| Chat, Responses, Messages, Images, `/v1/inference` proxy | Compliant (name gate plus listing gate) |
| Aliases, pools, router policies, `gateway_profile`, auto routing | Compliant by name |
| Config validation (gateway-core) | Needs-review (script wrappers) |
| Node-agent manifest | Needs-review (wrapper probes) |
| Mesh routes | Compliant here; peer-side unverifiable |
| Credential mesh (ADR 0030) | Needs-review |
| `/adaptive/*` overlay | Compliant by name; Needs-review (Low) on URL aliasing |
| Benchmark Gemini lane | Compliant (Pattern B, lane HOME signed in via `agy`) |
| Status UIs | Compliant |

## Violations / Risks
1. **[Needs-review] Credential mesh copies omp's whole vault.**
   - Live `[mesh.credentials]` has `canonical_vault = true` and priority legion then macpro.
   - `cred_mesh/vault.rs` streams `agent.db` plus the broker token over `GET /v1/mesh/credentials/vault`, and `merge.rs` reads and writes `data`. It has no provider filter and no `antigravity` hit.
   - If omp holds an Antigravity login, the gateway replicates that OAuth material to a second host. The repo shows no Antigravity row. I did not open the vault.
2. **[Needs-review] Node-agent probes accept wrappers.** `gateway-node-agent/src/config.rs` imports only `is_antigravity`. It tests `agy` by exact basename, so a probe `env agy -p …` passes. ADR 0028 says both matchers serve the node-agent.
3. **[Needs-review, Low] Static matching.**
   - `names_agy` misses obfuscation (`a''gy`) and scripts or symlinks that call `agy`. `validate_command_paths` has no command allowlist.
   - `antigravity_reference` skips worker or profile `environment`, `probe_args` and `operator_model_id`.
   - `is_antigravity` ignores a bare `agy` provider segment. Omp roles that resolve inside omp are unseen.
4. **[Needs-review, Low] `same_base_url` is string-level.** `127.0.0.2`, `[::ffff:127.0.0.1]`, a trailing-dot host, a tailnet IP or a reverse proxy to omp defeats it. The live omp and `omp-images` URLs are both `http://127.0.0.1:4000`. No other live upstream matches.
5. **[Needs-review, Low] Listing gate trusts omp's self-reported `id` and `owned_by`.** Router-policy `PolicyRoute.model_id` is not name-checked.
6. **[Needs-review, Low] Stale live config.** `antigravity-main` still carries an `omp_identity_key` bound to an omp identity, though the collector no longer reads omp.

## Recommendations
1. Exclude Antigravity rows from vault replication, or confirm the vault holds none.
2. Apply `names_agy` to node-agent probes and workers.
3. Replace `command` and `args` scanning with a command-basename allowlist for enabled workers. Scan `environment` as well.
4. Resolve and compare upstream hosts, or require omp to be loopback-only and refuse any other upstream URL on its port.
5. Fix the live comment and remove the stale identity key.

## Uncertainties
- Omp's vault contents, token scopes and provider resolution are not in this repo.
- Peer configs beyond the matching SHA are not visible.
- I did not re-fetch the live Terms or FAQ. I used `integration-spec.md`, read 2026-12-05.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `crates/gateway-server/src/handlers/cred_mesh/vault.rs`, `crates/gateway-node-agent/src/config.rs`, `crates/gateway-core/src/validation/antigravity.rs`.
