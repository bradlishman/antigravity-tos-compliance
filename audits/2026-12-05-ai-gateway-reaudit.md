# Antigravity ToS Analysis: ai-gateway (re-audit after #1440)

**Verdict:** Needs-review (up from Non-compliant). No High red flag found in source.
**Date:** 2026-12-05
**Pattern:** Extensions only for usage metering (unmodified `agy usage --json`). The gateway never spawns `agy` for chat or jobs. A benchmark harness runs headless `agy -p`.
**Sources reviewed:** `Algodyne-Corporation/ai-gateway@ae3efe82c20c153d266fb097c6c8f06b8a3dfe14` (shallow clone of main).
- Excluded from the review: `target/`, `node_modules`, benchmark result JSONs.
- Live read-only checks: `localhost:8789/version` reports `source_revision` `ae3efe82…`. `list_models` returns 1059 ids, 0 matching `antigravity` in id, `owned_by`, or provider.
- I did not read the live config or credentials, and did not POST.

## Summary
Every High from the first audit is gone from source. The collector shells out to `agy usage --json`. One matcher refuses Antigravity-named models at every upstream dispatch point. The residual risks are matcher blind spots (name-based only), an `agy` validation exemption broader than its documentation, and one benchmark script that copies Antigravity token files.

## Prior findings
| Prior finding | Status | Evidence |
|---|---|---|
| Direct token reads, `cloudcode` `v1internal` calls, spoofed user agent | Fixed | `collectors/antigravity.rs`: `Command::new(program).args(["usage","--json"])`. The module doc says "nothing here reads an Antigravity token, calls a Google endpoint, or inspects an `agy` process". Repo-wide grep for `cloudcode`, `v1internal`, `loadCodeAssist`, `retrieveUserQuota`, `oauth2.googleapis`, `ANTIGRAVITY_USER_AGENT`, `SSH_TTY`, `SSH_CONNECTION` finds no code hits. |
| Language-server probing with `--csrf_token` and `danger_accept_invalid_certs` | Fixed | `collect_local`, `antigravity_pids` and the CSRF probing are absent. `descriptor.rs` returns `None` for Antigravity credential knowledge. |
| Chat proxy `omp/google-antigravity/*` | Fixed, with a gap (see risks) | `gateway_types::is_antigravity` is called in `upstream_proxy.rs` `refuse_antigravity` (in `send_to`, covering chat, Responses, Messages, multipart images and mesh peer routes) and in `upstream_proxy/inference.rs` `prepare` (`/v1/inference`, Ollama routes). It is also applied in `listing.rs` `listed` and `models.rs` (aliases). `router_tests/antigravity_denied.rs` asserts 403 `antigravity_terms_forbidden` and that nothing reaches omp. |
| `omp-images` Antigravity image grants | Fixed | `install-legion-hermes.sh` now grants only `openai-codex/*` and `xai-oauth/grok-imagine-image`. `patch-omp-image-carrier.py` now concerns Codex `gpt-image-2` only. |
| Account rotation via omp ranking | Fixed at the gateway | Antigravity models cannot reach omp through the gateway. No `[[pools]]` or failover logic names Antigravity. |
| Isolation-manifest credential scaffolding | Still present, benign | `isolation_manifest.rs` `ANTIGRAVITY_CREDENTIAL_FILES` is used only for file mode and ownership checks (`validate_private_regular_file`). Nothing reads or copies content. |
| `gemini-cli` worker | Unchanged | Out of Antigravity scope. |

## Per-path verdicts
| Path | Verdict |
|---|---|
| Usage collector (`agy usage --json`) | Compliant |
| Token, endpoint and language-server code | None remains |
| Upstream chat, Responses, Messages and image refusal | Compliant by name; see matcher gaps |
| Config validation (`validation/antigravity.rs`) | Needs-review (`agy` exemption) |
| Node-agent example (`antigravity-primary`, command `antigravity`) | Needs-review (Low) |
| `apps/benchmarks` Gemini lane | Needs-review |
| Mesh, aliases, router policies | Compliant by name; see matcher gaps |
| Status UIs | Compliant (display only) |

## Violations / Risks
- **[Needs-review] Benchmark script copies agy OAuth files.**
  - `apps/benchmarks/scripts/firecracked-gemini-agent.sh` runs `cp "$OPERATOR_GEMINI_HOME/antigravity-cli/antigravity-oauth-token"` and `google_accounts.json` into a lane-owned `HOME`.
  - It then runs unmodified `agy --print --dangerously-skip-permissions --sandbox`, so `agy` runs its own loop (Pattern B).
  - Host-side token copying matches the T3 Code risk precedent. The earlier audit excluded `apps/benchmarks`.
- **[Needs-review] `agy` exemption is not meter-only.**
  - `validation/antigravity.rs` skips every enabled profile whose command basename is `agy`.
  - The docs and ADR 0028 say such a worker "only runs `agy usage`", but nothing enforces that. A config with an enabled `agy -p {prompt}` worker aliased to a chat model would pass validation.
  - That would be a raw-proxy route the matcher cannot see.
  - Only the example-config test (`validation.rs`) guards it.
- **[Needs-review] The matcher is name-based on the forwarded id.**
  - `upstream_target` strips the prefix without checking the upstream's model list. A request such as `omp/<bare-id>` forwards `<bare-id>` unchecked.
  - If omp resolves bare ids, role names, or `antigravity-cli` aliases itself, the gateway cannot see it.
  - Wrapper commands and scripts are likewise unseen. No test covers bare ids.
- **[Needs-review, Low] Node-agent example advertises Antigravity.**
  - `config/node-agent.example.toml` has an enabled `antigravity-primary` profile with chat, code and review capabilities, and an `antigravity` probe.
  - Remote execution is off by default, and gateway validation would catch an enabled execution profile, but `is_antigravity` is not applied to node-agent manifests.
- **[Needs-review, Low] Doc drift.** ADR 0021 and `docs/architecture.md:222` still describe an Antigravity PTY worker. `docs/worker-support.md` says it was removed.
- **[Needs-review] Per-profile `HOME` metering.** Several signed-in accounts can be metered separately, but nothing combines or rotates them.

## Recommendations
1. In `validation/antigravity.rs`, require an `agy` worker to be disabled or to run only `usage`, and refuse `-p` and `acp` args.
2. Apply the matcher to bare ids: reject any `omp/*` id not in the cached omp listing, or add a deny list at the omp client grant.
3. Replace the benchmark token copy with an `agy` sign-in inside the lane `HOME`, or document that it is a single-user, same-account copy.
4. Drop or disable the `antigravity-primary` node-agent example, and fix ADR 0021 and `architecture.md`.

## Uncertainties
- Live config and credentials were not read. I rely on the remediation note that `antigravity-main` stays disabled.
- Omp's resolution of bare ids is not in this repo, so the matcher gap is unproven.
- I did not re-fetch the live Terms or FAQ and used `integration-spec.md` (read 2026-12-05).
- Peer gateways running older binaries are out of scope.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `crates/gateway-core/src/validation/antigravity.rs`, `apps/benchmarks/scripts/firecracked-gemini-agent.sh`, `crates/gateway-server/src/handlers/upstream_proxy.rs`.
