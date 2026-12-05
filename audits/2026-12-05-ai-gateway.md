# Antigravity ToS Analysis: ai-gateway (Algodyne model router)

**Verdict:** Non-compliant
**Date:** 2026-12-05
**Pattern:** None. The gateway never spawns `agy`. It exposes Antigravity entitlements as a raw chat route through omp, and it reads Antigravity OAuth tokens itself for metering.
**Sources reviewed:** `/home/adreno/coding/ai-gateway@2f714928ce61787559dc647a79e2ebc0739660b8` (main). I read the Rust crates, `config/*.toml`, ADRs 0021/0027/0028, `docs/`, `scripts/install-legion-hermes.sh`, and the live `~/.ai-gateway/gateway.toml` (names and kinds only). Excluded: `apps/benchmarks`, `target/`, `node_modules`.

## Summary
No code path spawns `agy`; the former `agy` PTY worker was removed (ADR 0027 §2). Two paths are High. The usage collector reads Antigravity OAuth tokens and calls the internal `daily-cloudcode-pa` endpoint with a spoofed user agent. Separately, `omp/google-antigravity/...` model ids, plus the image upstream, are proxied verbatim to external clients, which is the §6(b) raw-model-proxy pattern. Whether it really is that pattern depends on omp internals not in this repo.

## Evidence
### Compliant aspects
- **No `agy` process in the gateway.** `docs/worker-support.md` and ADR 0027 §2: "Antigravity `agy` PTY … their adapter scripts … are removed." The repo has no `agy acp`, `agy -p`, `stream-json`, `--ide-mcp-port`, `--agent`, `--dangerously-skip-permissions`, or `systemPrompt` injection for Antigravity.
- **No token refresh or auth spoofing.** There is no `oauth2.googleapis.com`, no `SSH_TTY` or `SSH_CONNECTION` spoof, no `v1internal:streamGenerateContent`, no `fetchAvailableModels`, and no patched or forked binary. `collectors/antigravity.rs` `agy_file_token` only fails closed on an expired token.
- **Isolation guards.** `isolation_manifest.rs` `ANTIGRAVITY_HAZARDS`: "execution is unsupported until a supervised PTY session holds this profile lease." `omp-job` is the only execution path, and `validate_omp_selected_accounts_are_unbound` blocks an enabled profile that claims an account omp does not pin.
- **No gateway-side pooling.** No `[[pools]]` or failover entry names Antigravity in the example configs or the live config.

### Violations / Risks
- **[High] Direct token use and an internal endpoint, for quota.**
  - `crates/gateway-usage/src/collectors/antigravity.rs` reads `~/.gemini/antigravity-cli/antigravity-oauth-token` via `agy_file_token` (`OAUTH_RELATIVE`).
  - `cloud_token` falls back to OMP's `google-antigravity` credential from `~/.omp/agent/agent.db` (`omp::omp_metering_credential`).
  - `cloud_post` then does `.bearer_auth(token).header("User-Agent", ANTIGRAVITY_USER_AGENT)`. `ANTIGRAVITY_USER_AGENT` is `"antigravity/hub/2.8.0 (aidev_client; …)"`, an Antigravity client UA the gateway is not.
  - Targets: `CLOUD_ENDPOINT = "https://daily-cloudcode-pa.googleapis.com"`, `/v1internal:loadCodeAssist` and `/v1internal:retrieveUserQuotaSummary`.
  - The module doc says "same path as Oh My Pi `/usage`". `collectors/auth.rs` `inspect_antigravity` documents the token path. The supported route is `agy usage` or `agy -p "/usage"`.
  - Whether this runs in production is unconfirmed. In the live config the only Antigravity profile (`antigravity-main`, worker `omp-meter`, `[profiles.usage] provider = "antigravity"`) is `enabled = false` ("no usable OMP identity"). The collector is still registered at `collectors/mod.rs:316`, so this is a latent High that a config change enables.
- **[High] Local language-server fallback.** `collect_local` finds `agy` language-server ports via `ps` and `lsof` (`antigravity_pids`). It then calls `RetrieveUserQuotaSummary` and `GetUserStatus` over HTTPS on `127.0.0.1`, authenticating with the `--csrf_token` taken from the process command line. The client is built with `danger_accept_invalid_certs(true)`. These are internal, undocumented interfaces and not `agy usage`.
- **[High, if omp serves Cloud Code Assist] Raw-model-proxy route (§6(b)).**
  - ADR 0028 forwards `/v1/chat/completions`, `/v1/responses` and `/v1/messages` bodies "verbatim except `model`" to the `omp` upstream. The ADR states "No allowlist: every provider omp serves is reachable."
  - `config/gateway.example.toml`, `gateway.linux.example.toml` and `gateway.legion.hermes.toml` alias `antigravity = "omp/google-antigravity/gemini-4-argon"`. The client's own tools and system prompt pass through, so the external agent owns the loop.
  - `upstream_proxy/accounting.rs` maps `"google-antigravity" => UsageProvider::Antigravity`.
  - The live config has no `antigravity` alias, but `[[upstreams]] id="omp"` has no allowlist, so `omp/google-antigravity/*` is reachable.
- **[High, same condition] Image upstream.** Live `[[upstreams]] id="omp-images"` has `images = true`. `scripts/install-legion-hermes.sh:136` grants a scoped client token `"google-antigravity/gemini-3.1-flash-image"` and `"google-antigravity/gemini-3-pro-image"`. These Antigravity image models are served to any gateway client over `/v1/images/*`. `scripts/patch-omp-image-carrier.py` also patches the installed omp bundle, which is a modified runtime on that lane.
- **[Needs-review] Account rotation delegated to omp.** ADR 0027 §2: "omp's own account ranking (`auth.accountPolicies`) selects the OAuth account for both chat and jobs." The gateway adds no pooling logic. If omp holds several Antigravity logins and ranks or rotates them, that is §6(c) behavior. The example `antigravity-main` profile is labeled with a personal Gmail account (in the live config), and the example profiles bind `omp_identity_key = "email:…"`.
- **[Needs-review] Credential copying scaffolding.** `isolation_manifest.rs` defines per-profile private `GEMINI_HOME` trees with `ANTIGRAVITY_CREDENTIAL_FILES` (`antigravity-oauth-token`, `oauth_creds.json`). This is the multi-account layout, but the docs mark lifecycle and execution unsupported (`docs/local-multi-account-system.md:997`).
- **[Needs-review] `gemini-cli` worker.** `config/gateway.mac-local.example.toml` (disabled) runs `gemini --skip-trust --output-format json -p {prompt}`. This is the Gemini CLI, not `agy`, and it is outside Antigravity §6. It is still a Google subscription lane under separate terms.

### Per-path verdicts
| Path | Verdict |
|---|---|
| `agy` spawn (ACP, `-p`, PTY) | None present (removed) |
| Own OAuth handling: `collectors/antigravity.rs`, `omp.rs` | Non-compliant (High) |
| `daily-cloudcode-pa` quota calls | Non-compliant (High) |
| Local language-server fallback | Non-compliant (High) |
| Chat proxy `omp/google-antigravity/*` | Non-compliant if omp is a Cloud Code Assist proxy (High); unproven |
| `omp-images` Antigravity image models | Non-compliant if same (High); unproven |
| Account rotation (omp ranking) | Needs-review |
| Isolation manifest, node-agent probes (`antigravity`) | Needs-review (scaffolding, execution unsupported) |
| `gemini-cli` worker | Out of scope; Needs-review |
| Status UIs (`apps/linux-panel`, `apps/macos-status`) | Compliant (display only) |

## Recommendations
1. Replace the Antigravity collector with `agy usage --json` or `agy -p "/usage"` as its own invocation. Delete `cloud_post`, `fetch_cloud_quota`, `collect_local`, and the token readers.
2. Remove `omp/google-antigravity/*` and the `antigravity` alias from every example config. Revoke the Antigravity image grants in `install-legion-hermes.sh`, and stop patching the omp bundle for that lane.
3. Block `google-antigravity` in the omp upstream with a deny rule, since "no allowlist" is the root cause.
4. Route Antigravity work only through an unmodified `agy -p` or `agy acp` as a tool or subagent for one user.
5. Document or disable any omp multi-account ranking for Antigravity.

## Uncertainties
- What omp's `google-antigravity` provider does on the wire (Cloud Code Assist or `agy acp`) is not in this repo. Prior omp audit v19.4.4 found a non-compliant `antigravity-cli` provider, and the installed omp version is unknown.
- Whether the live omp holds more than one Antigravity login.
- Whether the Antigravity collector currently runs. The only profile is disabled, and I did not read credential files.
- Live Terms and FAQ were not re-fetched. I used `integration-spec.md` (read 2026-12-05).

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `crates/gateway-usage/src/collectors/antigravity.rs`, `docs/adr/0028-generic-native-upstreams.md`, `scripts/install-legion-hermes.sh`.

## Integrator verification (2026-12-05)
- Live gateway catalog (`list_models`, 2026-12-05): no `antigravity` or `agy` route is published.
- The `antigravity-main` usage profile is disabled. The Highs are latent code paths that a config change re-enables.
- `omp/google-antigravity/*` aliases name a provider that omp removed in 19.3.0 (see `2026-12-05-oh-my-pi.md`).
  - On the installed omp 19.4.4 those aliases resolve to nothing.
  - omp's replacement `antigravity-cli` provider (Non-compliant) would be reachable through the allowlist-free `omp` upstream if signed in.

## Remediation (2026-12-05)
Fixed in [ai-gateway#1440](https://github.com/Algodyne-Corporation/ai-gateway/pull/1440) (`ae3efe82`), closing #1438 and #1439, and deployed on Legion. `/version` reports `source_revision` `ae3efe82`, and the previous binary is kept in `~/.ai-gateway/install-backups/`.
- **Usage collector:** runs `agy usage --json` and parses its report. The token readers, `daily-cloudcode-pa` `v1internal` calls, spoofed user agent and language-server/CSRF probing are deleted.
- **One matcher:** a single function, `gateway_types::is_antigravity`, decides what counts as an Antigravity model.
  - Upstream listing drops Antigravity rows and aliases. Chat, responses, messages, images, inference and mesh requests get 403 `antigravity_terms_forbidden` before any upstream is contacted.
  - Config validation refuses enabled profiles whose model, command or args name Antigravity. The `agy` meter worker is exempt, and disabled profiles are never rejected.
- **Configs and docs:** example configs, `install-legion-hermes.sh`, ADR 0027/0028 and the docs no longer alias or grant Antigravity models.
- **Live checks after deploy** (none invoked `agy`):
  - The live config passes `config check` with the new binary.
  - `list_models` lists 1059 models, 0 of them Antigravity.
  - `POST /v1/chat/completions` with `omp/google-antigravity/gemini-4-argon` returns 403 `antigravity_terms_forbidden`.
  - The Antigravity usage profile stays disabled in the live config, which the fix did not change.
