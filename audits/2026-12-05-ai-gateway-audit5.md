# Antigravity ToS Analysis: ai-gateway (fifth audit, post-#1443)

**Verdict:** Needs-review. No High red flag found; I found no actual §6 violation.
**Date:** 2026-12-05
**Pattern:** Extensions only. The usage collector runs unmodified `agy usage --json`. The gateway spawns no `agy` for chat or jobs. The benchmark lane runs headless `agy --print` in a lane-owned HOME.
**Sources reviewed:** `Algodyne-Corporation/ai-gateway@1c56d17f4846cae074ddbb3ba2f8747ab01e0937` (shallow clone, read only).

**Live checks (no `agy`, no POST):**
- Both `localhost:8789` and `adreno-macpro:8789` report `source_revision` `1c56d17f…`.
- `list_models` returns 1058 rows. None names `antigravity` or an `agy` token.
- In `gateway.toml`, `rg` hits are line 45 (comment) and profile `antigravity-main` (keys `id`, `display_name`, `provider`).
- That profile has `enabled = false` and `[profiles.usage].omp_identity_key`. Worker `omp-meter` is also disabled.
- `[mesh.credentials]` has `canonical_vault = true`. No `[adaptive]` section.
- `auth_credentials` providers: alibaba-token-plan, anthropic, cursor, deepseek, devin, muse-code, nvidia, openai-codex, openrouter, xai-oauth, zai. No Antigravity or Google row.

## Summary
Source has no token reads, Google endpoints, language-server probing or Antigravity chat route. Name gates now cover the vault bundle, merges, mesh catalogues, node-agent probes, router policies, adaptive proxy and `environment`/`probe_args`/`operator_model_id`. Every remaining gap is **(b)** and needs a deliberate operator config edit, custom script, or omp-side change.

## Per-path verdicts
| Path | Verdict |
|---|---|
| Usage collector (`collectors/antigravity.rs`, `.args(["usage","--json"])`) | Compliant |
| Token, endpoint and language-server code | None; repo grep finds only test negatives and a path list |
| Chat, Responses, Messages, images, inference (`send_to`, `inference.rs`) | Compliant by name and listing gate |
| Config validation (`validation/antigravity.rs`) | Compliant; (b) wrapper-script gap |
| Credential mesh bundle (`vault.rs`, `replica.rs::strip_antigravity`, `merge.rs`) | Compliant |
| Credential mesh broker and seed | (b) gap |
| Node-agent (`config.rs::validate_no_antigravity`) | (b) gap |
| Second-door check (`same_base_url`) | (b) gap |
| Benchmark lane (`firecracked-gemini-agent.sh`) | Compliant (Pattern B) |

## Prior findings
| Finding | Status | Evidence |
|---|---|---|
| Token reads, `v1internal`, spoofed UA | Fixed | Collector runs only `agy usage --json`. |
| Language-server and CSRF probing | Fixed | Absent. |
| `omp/google-antigravity/*` chat proxy | Fixed | `refuse_antigravity` runs first in `send_to`. |
| Image grants | Fixed | No Antigravity scope in `install-legion-hermes.sh`. |
| omp account rotation | Fixed at gateway | No route reaches omp for Antigravity. |
| Isolation scaffolding | Still present, benign | `ANTIGRAVITY_CREDENTIAL_FILES` is a path list. HOME pin now correct. |
| Benchmark OAuth copy | Fixed | "never copies, reads, or writes an agy credential". |
| `agy` exemption meter-only | Fixed | `validate_agy_meter`. |
| Wrapper commands (`env agy`, `sh -c`) | Fixed | `names_agy` word match. Test: `a_wrapped_or_argument_borne_agy_probe_is_refused`. |
| Node-agent example and manifests | Partially fixed | Wrapper probes are caught only when bound to an enabled profile (see N1). |
| Static matching skips `environment`, `probe_args`, `operator_model_id`, router `model_id` | Fixed | `worker_invocation_fields`, `antigravity_reference`, `RouterPolicy::parse`. Residual below (G5). |
| Vault replicating Antigravity rows | Partially fixed | Bundle, install and merge strip them. Broker and seed do not (see C1). |
| `same_base_url` loopback aliasing | Partially fixed | `same_loopback_port` covers `127/8`, `::1`, `localhost.`, mapped IPv6. Not numeric aliases (see U1). |
| Listing gate trusts omp `owned_by` | Still present, inherent | `listing.rs::names_antigravity` can only check omp's labels. |
| `/adaptive/*` bypass | Fixed | `adaptive/proxy.rs` name check. `validate_no_second_door_to_omp` covers adaptive upstreams. |
| Pool `member_catalog` id not rechecked | Fixed | `gateway-core/src/routing.rs:49`. |
| Mesh peer rows | Fixed | `drop_antigravity` at `mesh/discovery.rs:222`. |
| Doc drift (ADR 0021) | Fixed | |
| Live line-45 comment; disabled `antigravity-main` with `omp_identity_key` | Still present, low risk | Operator-owned. The key is inert: no collector reads omp rows for Antigravity (`omp_provider_for_usage` omits it). If the profile were enabled, the disabled `omp-meter` worker means a meter only, via `agy usage --json`. The comment is cosmetic. The `omp-images` token scope lives in omp and I did not read it. |

## Hardening gaps (b)
- **C1, mesh broker and seed.**
  - `strip_antigravity` runs on served bundles, installs and merges. The leader's `omp auth-broker serve` opens the replica or canonical `agent.db` directly and serves omp clients (ADR 0030 Context). Live `canonical_vault = true`, so an Antigravity row in the local vault would be served unfiltered.
  - `transition.rs::seed` publishes `seed_vault` without stripping.
  - ADR 0030 never mentions the exception.
  - Not reachable today: no Antigravity row exists.
  - Side effect: canonical-mode `replace_in_place` overwrites a follower's vault with the stripped copy.
- **N1, node-agent probe scope.**
  - `validate_no_antigravity` checks only probes whose `profile_id` is an enabled profile.
  - A probe with no `profile_id`, or bound to a disabled profile, or only to a `model_id`, may run `agy` or a wrapper. `validate_profile_binding` allows `(None, None)`.
  - It runs a command but returns no completion, so this is low.
- **U1, URL aliases.**
  - `split_base_url` canonicalizes only strict IP literals, `localhost` and `.`.
  - `http://127.1:4000`, `http://2130706433:4000`, `http://0x7f000001:4000` and `http://127.0.0.1:4000\x` pass `is_valid_base_url` and compare unequal.
  - [INFERENCE] reqwest's `url` crate then connects to `127.0.0.1:4000`. I could not run it.
  - A non-omp upstream or `adaptive.*.upstream` doing this skips only the listing gate. The name gate still applies.
  - A tunnel or LAN/DNS alias to omp has the same effect.
- **G5, gate limits.**
  - Name gates see only the forwarded top-level `model` and omp's listing labels.
  - An omp role or alias resolving to an `antigravity-cli` model under a neutral label is invisible. Other body fields are not inspected.
  - `names_agy` is not applied to model ids or `owned_by`, so a provider named `agy` would pass.
  - `routing.rs:49` and policy `profile_id` or `fallback_order` skip `operator_model_id` and `names_agy`.
  - An enabled worker via a script file (`ai-helper.sh` that execs `agy`) or built shell strings is undetectable by name.
- **Benchmark lane (low).** It uses one lane HOME. A second account there, or a different user's account, would raise a §6(c) question.

## Recommendations
1. Strip Antigravity rows in `seed()`, or refuse to start the broker when its vault holds one. Add the exception to ADR 0030.
2. Apply `validate_no_antigravity` to every probe, bound or not.
3. Canonicalize numeric hosts and reject `\` in `is_valid_base_url`. Better: refuse a second door by resolved address.
4. Apply `names_agy` to model ids and `owned_by`.

## Uncertainties
- omp's broker payloads, role/alias resolution and extra body fields are not in this repo.
- I did not read omp token scopes or credential contents.
- The live Terms and FAQ were not re-fetched; I used `integration-spec.md`, read 2026-12-05.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `crates/gateway-server/src/handlers/cred_mesh/transition.rs`, `crates/gateway-node-agent/src/config.rs`, `crates/gateway-types/src/config/upstreams.rs`.
