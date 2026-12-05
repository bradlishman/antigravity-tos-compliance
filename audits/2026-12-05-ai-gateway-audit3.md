# Antigravity ToS Analysis: ai-gateway (third audit, after #1441)

**Verdict:** Needs-review. I found no High red flag. The gaps below can only be reached by an operator editing config.
**Date:** 2026-12-05
**Pattern:** Extensions only. The collector runs unmodified `agy usage --json`. The gateway spawns no `agy` for chat or jobs. The benchmark lane runs headless `agy --print`.
**Sources reviewed:** `Algodyne-Corporation/ai-gateway@d76956f5f4e0034624eb6987c08db38d97266765` (shallow clone of main). I did not run or build it.
**Live checks (read-only, no POST):**
- `/version` reports `source_revision` `d76956f5…`.
- `list_models` returns 1059 rows and 0 match `antigravity` or `agy` in id, `owned_by` or provider. The `omp/*` `owned_by` values are openrouter, nvidia, anthropic, zai, alibaba-token-plan, xai-oauth, openai-codex and deepseek.
- The `rg` of `gateway.toml` hit only line 45 (a comment), the `id`, `display_name` and `provider` keys of profile `antigravity-main`, and its `omp_identity_key`. The profile is `enabled = false`, and no worker names `agy`.

## Summary
Source has no token reads, Google endpoints, language-server probing or Antigravity chat route. The `agy` exemption is meter-only, node-agent manifests refuse Antigravity, and omp upstreams forward only models they list. Every refusal is matched by name or by an exact `agy` basename. Wrapper commands and non-default upstream ids can still bypass it through config.

## Prior findings
| Finding | Status | Evidence |
|---|---|---|
| Token reads, `v1internal`, spoofed UA (audit 1) | Fixed | `collectors/antigravity.rs`: `.args(["usage","--json"])`. Repo-wide grep for `cloudcode`, `v1internal`, `retrieveUserQuota`, `oauth2.googleapis`, `csrf`, `danger_accept`, `SSH_TTY` and `SSH_CONNECTION` finds only CHANGELOG history. |
| Language-server and CSRF probing | Fixed | `collect_local` and `antigravity_pids` are gone. |
| `omp/google-antigravity/*` chat proxy | Fixed | `upstream_proxy.rs` `refuse_antigravity` runs first in `send_to`. All dispatch goes through `send_to` or `inference.rs::prepare`. |
| `omp-images` Antigravity grants | Fixed | `install-legion-hermes.sh` grants no Antigravity image model. |
| Account rotation through omp ranking | Fixed at the gateway | No route reaches omp for Antigravity. No pool or failover names it. |
| Credential scaffolding | Still present, benign | `isolation_manifest.rs` `ANTIGRAVITY_CREDENTIAL_FILES` is a path list for mode checks. It reads and copies nothing. |
| `gemini-cli` worker | Unchanged | `gateway.mac-local.example.toml` `gemini-cli` is disabled. It is the Gemini CLI, not `agy`. |
| Benchmark script copies OAuth (audit 2) | Fixed | `firecracked-gemini-agent.sh`: "The script never copies, reads, or writes an agy credential". A test asserts no `antigravity-oauth-token` or `cp … .gemini`. |
| `agy` exemption not meter-only (audit 2) | Fixed, with a gap | `validation/antigravity.rs` `validate_agy_meter` requires a disabled worker with `capabilities = []` and refuses `-p`, `--print`, `acp` and `{prompt}`. It also refuses an alias, pool or routing default that targets the profile. |
| Name-only matcher, bare ids (audit 2) | Mostly fixed | `refuse_unlisted` forwards to an omp upstream only a model its `GET /v1/models` lists, with no Antigravity `owned_by`. An unavailable listing refuses. Tests are in `antigravity_denied.rs`. |
| Node-agent example advertises Antigravity (audit 2) | Fixed | `gateway-node-agent/src/config.rs` `validate_no_antigravity`. `node-agent.example.toml` has no match. |
| ADR 0021 and `architecture.md` drift (audit 2) | Fixed | ADR 0021 lines 88-91 say the gateway runs no Antigravity worker. |

## Per-path verdicts
| Path | Verdict |
|---|---|
| Usage collector (`agy usage --json`) | Compliant |
| Token, endpoint and language-server code | None remains |
| Chat, Responses, Messages, images and inference proxy | Compliant (name gate plus listing gate) |
| Aliases, router policies, `[models.*]` and `gateway_profile` pins | Compliant by name; the pool `member_catalog` id is not re-checked at runtime (very low) |
| Config validation | Needs-review (wrapper bypass) |
| Mesh peers | Needs-review (peer-side) |
| Node-agent manifests | Compliant |
| Benchmark Gemini lane | Compliant (Pattern B, single lane account) |
| `/adaptive/*` overlay | Needs-review (Low) |
| Status UIs | Compliant |

## Violations / Risks
- **[Needs-review] Wrapper commands evade `agy` detection.**
  - `validation/antigravity.rs` `is_agy` matches only a command basename equal to `agy`.
  - `is_antigravity` searches for the string `antigravity`, never `agy`.
  - An enabled worker with `command = "env"` and `args = ["agy","-p","{prompt}"]`, or `sh -c`, or `agx`, passes validation.
  - `validate_command_paths` has no command allowlist. With `tool_passthrough` that worker would act as a raw proxy.
  - I confirmed this from source only. No test covers wrappers.
- **[Needs-review] The listing gate applies by upstream id.**
  - `is_omp_upstream` accepts only ids `omp` or `omp-<x>`.
  - An upstream with another id pointing at the omp URL skips `refuse_unlisted`. Only the name check still applies.
- **[Needs-review, Low] `/adaptive/openai/*` bypasses the gates.** `adaptive/proxy.rs` forwards bytes to `adaptive.openai.upstream` without `send_to`. Pointing it at omp would bypass both gates. It is not enabled live.
- **[Needs-review, Low] Mesh peers.** `refuse_unlisted` skips routes with a `node`. A peer on an older binary can resolve an opaque alias to Antigravity.
- **[Needs-review, Low] Multi-account metering.**
  - The example configs allow several `antigravity` profiles with distinct HOMEs, and nothing combines them.
  - The `GEMINI_HOME` pin and distinct-root validation are stale, because `agy usage` ignores `GEMINI_HOME`.
- **[Needs-review, Low] Live comment.** `gateway.toml:45` still says the `omp-images` token grants "Antigravity image". The scope lives in omp's token file, which I did not read. The gateway refuses those models regardless.

## Recommendations
1. Refuse any enabled worker that has `agy`, `agx` or `antigravity` anywhere in its command or args, or that runs a shell or `env` wrapper. Prefer an allowlist of command basenames.
2. Apply `refuse_unlisted` to any upstream whose URL matches an omp upstream, not by id. Reject adaptive upstreams that point at omp.
3. Revoke or confirm the Antigravity image scope on the live `omp-images` token and fix the comment.
4. Drop the stale `GEMINI_HOME` pin for Antigravity.

## Uncertainties
- I did not read omp's token scopes or the other live upstream URLs. omp's `owned_by` for any Antigravity row is inferred from the `provider/model` id convention.
- Peer gateways' binaries and configs are not visible.
- The Terms and FAQ were not re-fetched. I used `integration-spec.md`, read 2026-12-05.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `crates/gateway-core/src/validation/antigravity.rs`, `crates/gateway-server/src/handlers/upstream_proxy.rs`, `crates/gateway-types/src/config/upstreams.rs`.
