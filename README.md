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
| AlgoDroid ([1](audits/2026-12-05-algodroid.md), [2](audits/2026-12-05-algodroid-reaudit.md), [3](audits/2026-12-05-algodroid-audit3.md), [4](audits/2026-12-05-algodroid-audit4.md), [5](audits/2026-12-05-algodroid-audit5.md)) | `Algodyne-Corporation/algodroid@9a125544` | **Compliant** (audit 5). Fixed in [#362](https://github.com/Algodyne-Corporation/algodroid/pull/362), [#364](https://github.com/Algodyne-Corporation/algodroid/pull/364), [#368](https://github.com/Algodyne-Corporation/algodroid/pull/368), [#369](https://github.com/Algodyne-Corporation/algodroid/pull/369); deployed | `/agy` and `antigravity_run` run the user's unmodified `agy` headless as a subagent. One shared matcher (`antigravity`, `anti-gravity` and an exact `agy` token) refuses Antigravity in four places: as a lane, as a gateway catalog route (every field is scanned), as a session alias, and as a live-refresh entry. Residual: opaque gateway ids and user-authored custom models are outside its view. |
| ai-gateway ([1](audits/2026-12-05-ai-gateway.md), [2](audits/2026-12-05-ai-gateway-reaudit.md), [3](audits/2026-12-05-ai-gateway-audit3.md), [4](audits/2026-12-05-ai-gateway-audit4.md), [5](audits/2026-12-05-ai-gateway-audit5.md)) | `Algodyne-Corporation/ai-gateway@3d32c200` | **No §6 violation** (audit 5); remaining gaps need deliberate misconfiguration. Fixed in [#1440](https://github.com/Algodyne-Corporation/ai-gateway/pull/1440)–[#1444](https://github.com/Algodyne-Corporation/ai-gateway/pull/1444); deployed on Legion and the adreno-macpro mesh peer | Usage comes only from `agy usage --json`. Antigravity models and `agy` ids get 403 on every route, and omp upstreams forward only models they list. Config validation refuses Antigravity or `agy` execution, including behind wrappers, through a second route to omp, or via router policies. The credential mesh never seeds, serves or merges an Antigravity login: a file watch withdraws the broker if one appears. Residual: omp-side alias resolution and opaque scripts. |

## Usage

Copy `skills/antigravity-tos-analyzer/` into your agent skills path. The specification travels with it.

**Not legal advice.** Always re-read the current [Antigravity Terms](https://antigravity.google/terms/) and [FAQ](https://antigravity.google/docs/faq/).
