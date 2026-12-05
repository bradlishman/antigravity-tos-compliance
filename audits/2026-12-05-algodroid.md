# Antigravity ToS Analysis: AlgoDroid

**Verdict:** Needs-review. The shipped `agy` code paths are compliant; one latent, minor risk is in the lane-failover documentation and tests.
**Date:** 2026-12-05
**Pattern:** Headless (`agy` print mode, one process per turn, invoked as a tool or subagent)
**Sources reviewed:** `Algodyne-Corporation/algodroid@7bab05b7550b45e0bb5bc5de33da08cdd9090648` (main). Files:
- `src/services/antigravity/runner.ts`
- `src/tools/antigravity-tools.ts`
- `src/commands/agy.ts`
- `src/llm-proxy/laneFailover.ts`
- `src/agent/shouldConfirmExecution.ts`
- `src/exec/tool-groups.ts`
- `src/extensions/builtin/reflexes/index.ts`
- `src/telemetry/turnTelemetry.ts`
- `src/components/PowerlineStatusLine.tsx`
- `tools/gateway-models/catalog.ts`
- `tests/antigravity.test.ts`
- `docs/slash-commands.md`
- `README.md` ("Where the model list comes from")
- A repo-wide `rg` over `src/`, `packages/`, `scripts/` and `tools/`.

I did not re-fetch the live Terms or FAQ; this relies on the spec as read 2026-12-05.

## Summary
AlgoDroid delegates to the user's own unmodified `agy` binary in headless print mode. AlgoDroid's own model chooses to call `antigravity_run` or `/agy`; `agy` then runs its own loop. The code contains no token access, internal Google endpoints, usage API, account switching or system-prompt injection. The only residual risk is that `antigravity/*` is documented and tested as a quota-driven fallback lane. Nothing in the repo serves it.

## Evidence
### Compliant aspects
- **Binary:**
  - `findAgyBinary` resolves `ALGODROID_AGY_BIN`, then PATH, then `<realHome>/.local/bin/agy`. It never downloads, patches or wraps the binary.
  - Nothing verifies provenance, but a user-supplied path is allowed by the spec.
- **Spawn and flags:**
  - `buildAgyRunArgs` emits `--output-format=json --mode=<plan|accept-edits|auto> --print-timeout=Ns [--sandbox] [--model=] [--effort=] [--resume=] -p=<prompt>`, run through `spawn(binary, args, { stdio: ['ignore','pipe','pipe'] })`.
  - It never passes `--dangerously-skip-permissions`, `--ide-mcp-port` or `--agent`. There is no ACP, no stream-json and no custom agent files.
  - The `-p=` form is the spec-endorsed spelling.
  - The test `buildAgyRunArgs defaults to read-only plan + sandbox` pins flag-injection safety.
- **Agent ownership:**
  - The user prompt or the model's delegated task goes to `-p` verbatim.
  - There is no `_meta.antigravity.systemPrompt`, no AlgoDroid system prompt or tool protocol sent to `agy`, and no completion-only use of `agy`.
  - `agy` returns its own result as `status`, `response` and `conversation_id`, which matches the "tool or subagent" carve-out.
- **Credentials:**
  - Nothing reads `~/.gemini` or the antigravity token file.
  - The grep hits for oauth, `.gemini`, `refresh_token` and `accounts.google` are unrelated: MCP OAuth, the `.gemini` agent-dir constant `src/utils/constants.ts`, and the agent-browser doc.
  - There are no `SSH_TTY` or `SSH_CONNECTION` spoofs.
- **Environment:**
  - `buildAgyEnvironment` passes an allowlist (PATH, locale, proxy and cert vars, XDG) and strips AlgoDroid secrets.
  - It sets `HOME = realHome()` so `agy` finds its own cached sign-in. `agy` authenticates itself; the host never touches tokens.
- **Endpoints and accounts:**
  - No `cloudcode-pa`, `daily-cloudcode-pa`, `v1internal` or `oauth2.googleapis.com` anywhere.
  - Single account only, with no rotation logic.
- **Permission gating:**
  - `antigravityToolRisk` marks `accept-edits` and `auto` as HIGH, and `shouldConfirmExecution.ts` requires confirmation for them.
  - Read-only exec mode removes the tool: `tool-groups.ts` has `defaults.delete('antigravity_run')`.
  - `plan` and `--sandbox` are the defaults.

### Violations / Risks
- **[Needs-review, low]** Lane failover treats `antigravity/*` as a first-class lane.
  - `src/llm-proxy/laneFailover.ts` says `isLaneModelId` accepts "direct ToS-bound hosted model ID (… `antigravity/*` …)".
  - `TurnLaneRotation.next` rotates onto the next rung on any quota or admission refusal.
  - Tests such as `tests/laneFailover.test.ts` and `tests/localHostedRouting.test.ts` use `fallbackModels: ['antigravity/claude-opus-4-6', …]`.
  - `turnTelemetry.ts` `resolveProviderLabel` has `if (model.startsWith('antigravity/')) return 'antigravity'`.
  - I found no in-repo resolver, client or proxy that serves an `antigravity/*` model.
    - The runner is not wired to the ladder, so today this is a naming convention.
    - If a user maps that id to anything that calls Antigravity entitlements as a model endpoint, that would be §6(b) raw model proxy use. Chaining two Antigravity accounts into the ladder would be §6(c).
- **[Needs-review, informational]** Indirect gateway reach.
  - AlgoDroid's model list comes from ai-gateway `GET /v1/models`.
  - `tools/gateway-models/catalog.ts` `DEFAULT_INCLUDE` has `omp/gemini/*` and no Antigravity or `antigravity-cli` pattern.
  - `gateway-models.json` includes, `ALGODROID_ALL_MODELS=1`, or runs seen in the last 14 days could admit an `omp/antigravity-cli/*` route if the gateway publishes one.
  - The prior Oh My Pi audit found that provider Non-compliant. AlgoDroid has no Antigravity-specific filter against it.
  - The live gateway config I opened has an `antigravity-main` profile that is `enabled = false`.
  - I did not query the live catalog. Gateway internals are left to the gateway audit.

## Per-path verdicts
| Path | Verdict |
|---|---|
| `/agy` command (`agy.ts`) | Compliant |
| `antigravity_models` / `antigravity_run` tools | Compliant |
| Runner (`runner.ts`) | Compliant |
| Env/credential handling | Compliant |
| Usage / quota / status line | Compliant (no usage reader exists; status line and telemetry only label the provider; token counts come from `agy`'s own JSON) |
| Reflex guidance (`reflexes/index.ts`) | Compliant (nudges the model to delegate) |
| Lane failover and the `antigravity/*` convention | Needs-review |
| Gateway-routed Antigravity models | Needs-review |

## Recommendations
1. Drop `antigravity/*` from the `laneFailover.ts` comments, tests and telemetry label, or state that it is not backed by Antigravity entitlements. If a lane is ever added, route it through `agy -p` as a delegation, never as a model endpoint.
2. Add an explicit exclude for `*antigravity*` routes in `tools/gateway-models/catalog.ts`, matching the audit of `omp`'s Antigravity provider.
3. Add `agy usage --json` (or `agy -p "/usage"`) if quota display is wanted. Do not read internal APIs.
4. Add the "Headless `agy -p`" pattern statement to the README, per spec §5.7.

## Uncertainties
- The flags `--mode`, `--sandbox`, `--print-timeout`, `--effort`, `--resume`, `--model` and the `agy models` subcommand are not among the spec's verified examples; I could not confirm they exist in `agy`.
- `agy` internals and server-side behavior are unreadable.
- Whether `agy` bills or limits parallel `antigravity_run` calls from one user's AlgoDroid subagents is unknown.
- I did not check what a user's `settings.json` `fallbackModels` or custom models contain.
- Whether the live gateway catalog publishes any Antigravity route is unknown.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-05. Not legal advice.

Top 3 files to open: `src/llm-proxy/laneFailover.ts`, `src/services/antigravity/runner.ts`, `tools/gateway-models/catalog.ts`

## Integrator verification (2026-12-05)
- `agy` 1.5.24 `--help` lists every flag the runner emits: `--mode`, `--sandbox`, `--print-timeout`, `--effort`, `--model`, `--output-format`, `-p`/`--print`, and `--resume` (alias for `--conversation`). It also lists the `models` subcommand.
- Live gateway catalog (`list_models`, 2026-12-05): no `antigravity` or `agy` route is published, so the gateway-reach path is latent.

## Remediation (2026-12-05)
Fixed in [algodroid#362](https://github.com/Algodyne-Corporation/algodroid/pull/362) (`5bad4d4d`), closing #361, and deployed to `~/.local/share/algodroid`. The post-deploy check reported a healthy daemon with 69 models.
- `isLaneModelId` rejects any id containing `antigravity`, in any letter case, so the lane ladder and rotation never use an Antigravity lane.
- `tools/gateway-models/catalog.ts` `antigravityRefusal` keeps Antigravity routes out of the model list under every admission path, including `ALGODROID_ALL_MODELS=1`, includes, recent runs and aliases.
- `antigravity/*` is removed from the lane docs, the tests and the telemetry provider label.
- `/agy` and `antigravity_run` are unchanged.
