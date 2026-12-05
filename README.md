# Antigravity ToS Compliance

Specification, analysis skill and audits for integrating Google Antigravity (`agy`) into third-party harnesses under the Antigravity Additional Terms of Service §6 (updated 2026-12-01).

## Contents

- [`skills/antigravity-tos-analyzer/`](skills/antigravity-tos-analyzer/): skill that audits harness source code for Antigravity ToS compliance.
  - [`references/integration-spec.md`](skills/antigravity-tos-analyzer/references/integration-spec.md): rules, compliant patterns and checklist for implementing `agy` support.
  - [`references/tos-criteria.md`](skills/antigravity-tos-analyzer/references/tos-criteria.md): red and green flags to look for in source code, plus known examples.
- [`audits/`](audits/): reports produced with the skill.

## Audits

Source-only reviews. The harnesses were not run.

| Harness | Source | Verdict | Main findings |
|---|---|---|---|
| [T3 Code](audits/2026-12-05-t3code.md) | `pingdotgg/t3code@0398b711` | Needs-review | Runs the unmodified `agy acp` with sign-in inside agy. Risks: the usage probe copies agy's OAuth token file; `SSH_CONNECTION` is spoofed; a quota-driven fallback can move new threads to another Antigravity account. |
| [Oh My Pi](audits/2026-12-05-oh-my-pi.md) | `can1357/oh-my-pi@v19.4.4` | Non-compliant | The old Cloud Code Assist proxy is removed. The current `antigravity-cli` provider exports and refreshes agy's OAuth tokens, spoofs `SSH_TTY`, injects OMP's system prompt and tools so agy only completes, and rotates credentials on quota errors. |
| [OpenCode](audits/2026-12-05-opencode.md) | `anomalyco/opencode@v1.19.6` + 3 plugins | Core: compliant by absence. Plugins: non-compliant | Core has no `agy` or Antigravity OAuth path. OpenCode only serves ACP; Google access uses API keys or Vertex. Its ecosystem docs list `opencode-antigravity-auth`, `opencode-google-antigravity-auth` and `opencode-gemini-auth`. Those plugins embed Antigravity or Gemini CLI OAuth clients, send OpenCode's loop to `daily-cloudcode-pa` with spoofed user agents, read internal quota APIs, and rotate accounts. |
| [AlgoDroid](audits/2026-12-05-algodroid.md) | `Algodyne-Corporation/algodroid@7bab05b7` | Needs-review (agy paths compliant). **Fixed** in [algodroid#362](https://github.com/Algodyne-Corporation/algodroid/pull/362) (`5bad4d4d`), deployed | `/agy` and `antigravity_run` spawn the user's unmodified `agy` in headless JSON mode as a subagent: plan mode and sandbox by default, no skip-permissions, no token access. Residual risk was that `antigravity/*` was documented and tested as a quota-failover lane id, and the gateway catalog had no Antigravity exclude. Both are now rejected. |
| [ai-gateway](audits/2026-12-05-ai-gateway.md) | `Algodyne-Corporation/ai-gateway@2f714928` | Non-compliant (latent). **Fixed** in [ai-gateway#1440](https://github.com/Algodyne-Corporation/ai-gateway/pull/1440) (`ae3efe82`), deployed | Before the fix: no `agy` spawn, but the usage collector read Antigravity OAuth tokens and called `daily-cloudcode-pa` `v1internal` quota endpoints with a spoofed Antigravity user agent, and probed the local language server with a scraped CSRF token. Example configs aliased `omp/google-antigravity/*` as raw chat and image routes. After the fix: usage comes from `agy usage --json`, and Antigravity models are never listed. Requests for them get 403 `antigravity_terms_forbidden`, and enabled profiles that would execute one fail config validation. |

## Usage

Copy `skills/antigravity-tos-analyzer/` into your agent skills path. The specification travels with it.

**Not legal advice.** Always re-read the current [Antigravity Terms](https://antigravity.google/terms/) and [FAQ](https://antigravity.google/docs/faq/).
