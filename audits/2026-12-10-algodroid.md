# Antigravity ToS Analysis: AlgoDroid (sixth audit)

**Verdict:** Compliant. No §6 violations. Three hardening gaps and several informational items remain; each needs a deliberate operator, user or gateway action, or is a defect in a safeguard rather than a breach.
**Date:** 2026-12-10
**Pattern:** Headless (`agy -p`, one process per turn, as a tool or subagent) **and, new since 9a125544, ACP** (`agy acp --stdio`, an interactive UI client in the TUI `/agy acp` and a Desktop view)
**Sources reviewed:** `Algodyne-Corporation/algodroid@b12199c2a63bcf1d1ad40558493b1207933a080d` (main, #616, committed 2026-12-10 08:21 JST), full-history clone, `git diff 9a125544..HEAD` (214 commits, 1,999 files). Files read in full: `src/services/antigravity/{acpClient,acpSessionManager,acpTypes,localMcpBridge}.ts`, `src/commands/agy.ts`, `tools/desktop-main/src/agy-acp-ipc.ts`, `src/services/mission-engine/roleRouter.ts`, `tools/gateway-models/antigravity.ts`. Read at the relevant symbols: `runner.ts`, `antigravity-tools.ts`, `laneFailover.ts`, `liveGatewayModels.ts`, `catalog.ts`, `settings.ts`, `main.ts`, `agy-acp-view.ts`, `tools/desktop-main/src/main.ts`, README. I ran repo-wide greps for Google endpoints, token and credential paths, `SSH_*`, `LD_PRELOAD`, `GEMINI_API_KEY` and Antigravity references. I ran a regex-only probe in `/tmp`, and I did not run `agy`, the harness, the tests, any sign-in or any Google endpoint, and I read no credential contents.
**ToS checked:** 2026-12-10, **§6 unchanged** (programmatic whitespace-normalized string comparison of the live https://antigravity.google/terms/ against the verbatim quote in `integration-spec.md` §2.1: MATCH; preamble, §4 and §8 text consistent with §2.2). **FAQ changed, additively** (see below). No new Terms text found in the past month's news.

## ToS currency check (SKILL step 1)
- **Terms §6:** identical to the snapshot. Ends "Violations may result in suspension of your Antigravity access with an appeal path for re-enablement. This will have no impact on your broader Google account."
- **FAQ entry 1** (the live title is now "Can I use third-party software (such as Hermes, OpenClaw, OpenCode, or Claude Code) with my Antigravity account?"). It opens with a sentence not in the snapshot: "A Google AI Ultra plan can be used independently of your Antigravity login for Gemini inference in participating third-party apps (such as Hermes, OpenClaw, OpenCode, and others) when signing in with Google." It then repeats the Gemini API key / Gemini Enterprise Agent Platform route and a §6 restatement ("you may not use Antigravity entitlements or credentials (such as OAuth tokens) directly inside third-party software, tools, or services outside the official Antigravity runtime"). That is a separate Google-sanctioned route and does not loosen §6.
- **FAQ entry 2** (headless from another harness): unchanged. "running the unmodified Antigravity CLI in headless mode (`agy -p`)—including calling it as a tool or subagent from another harness—is permitted".
- **News and staff guidance:** coverage of the 2026-12-01 update only (9to5Google, InfoWorld). New Google forum replies, 2026-12-08 and 2026-12-09, confirm that unmodified `agy` with `PreToolUse` hooks and local MCP is permitted, and that unmodified `agy -p` from a local single-user harness is permitted, including several processes in parallel or unattended, on shared quota. Google withholds its enforcement criteria, and one poster reports a false-positive 403. An ACP-as-model-backend question from a harness author was unanswered.
- **Effect on prior audits:** `integration-spec.md` §2.3 and §2.4 updated. None of the other audits (t3code, oh-my-pi, opencode, ai-gateway) depended on the changed FAQ wording, and their verdicts are unaffected. The new staff replies reinforce them.

## Summary
The headless `agy -p` path and the catalog, lane and token-boundary safeguards from audit 5 are unchanged and all still hold. Since 9a125544 AlgoDroid added an ACP client, an ACP session manager, a loopback MCP bridge, `/agy acp`, a Desktop ACP stage and a mission-engine router. The ACP code is a textbook Pattern A: it launches the unmodified `agy acp`, never authenticates, advertises no client capabilities so `agy` runs its own tools, answers permission requests only from a person, and does not route `agy` as a model. The new findings are defects in surrounding safeguards: an unscrubbed child environment, a weaker second matcher, and a README that still says `agy -p` only.

## Evidence
### Compliant aspects
- **Binary and invocation.** `acpClient.ts` `buildAgyAcpArgs` emits `acp --stdio` plus the documented `--sandbox`, `--process-per-session` and `--add-dir`. `assertNoForbiddenFlags` runs before `spawn` and refuses `--dangerously-skip-permissions`, `--cloud_code_endpoint`, `--override_user_agent_name` and `--use_stubby_auth` (`AGY_ACP_TOS_POLICY.forbiddenFlags`). `findAgyAcpBinary` takes `ALGODROID_AGY_BIN`, `PATH` or `~/.local/bin/agy`; nothing is downloaded or patched.
- **Auth.** There is no `authenticate` call and no credential read. The only handshake is `initialize` with `clientCapabilities: {}` and `clientInfo: { name: 'algodroid' }`, so AlgoDroid neither impersonates Zed or JetBrains nor takes over tool execution. `rg` for `antigravity-cli|oauth_creds|\.gemini|oauth2.googleapis|cloudcode|v1internal|retrieveUserQuota|fetchAvailableModels` finds nothing outside tests and docs. The only Google API host in the repo is the public Gemini API key route (`packages/utils/src/llm/constants.ts` `generativelanguage.googleapis.com`), which is unrelated to `agy`.
- **Agent ownership.** `acpClient.ts` `handleServerRequest` answers only `session/request_permission` and returns `-32601` for every other server request (no `fs/*`, no `terminal/*`). `agy` therefore owns its loop, tools and permissions. Prompts are the user's text: `agy-acp-ipc.ts` `manager.prompt(request.sessionId, request.text)` and `agy.ts` `manager.prompt(activeSessionId, options.prompt)`. AlgoDroid injects no system prompt.
- **Permissions fail closed.** `resolvePermission` returns `cancelled` for anything but an explicit selected option offered by `agy`. `acpSessionManager.ts` `awaitPermission` hands each request to the UI; `respondPermission` rejects an `optionId` that was not offered. `agy.ts` `denyPermission` always cancels in the slash path ("never auto-approved"). `agy-acp-ipc.ts` cancels when no window is attached (`failClosedWithoutWindows`). Only the main window may call the channels (`isMainWindowSender`).
- **MCP bridge.** `localMcpBridge.ts` is a loopback-only (`127.0.0.1`) HTTP MCP server with a random 32-byte bearer token (`randomBytes(32)`, `timingSafeEqual`), four read-only tools, path confinement and size limits, and it closes with the session. That is the "MCP servers" customization §6 expressly permits. The bearer token is the bridge's own and is not an Antigravity credential.
- **Mission engine.** `roleRouter.ts` `assertAllowedMissionModel` and `filterAllowedMissionLanes` refuse `agy` as an unattended mission role. Nothing in `src/services/mission-engine/` calls `agy`.
- **Headless runner unchanged.** `runner.ts` differs only in a destructuring tidy-up of `parseAgyModelsOutput`. `antigravity-tools.ts`, `laneFailover.ts`, `liveGatewayModels.ts`, `tools/gateway-models/antigravity.ts`, `settings.ts` and `packages/utils/src/models/antigravity.ts` have no diff. `buildAgyEnvironment` is still an allowlist that sets `HOME` to `realHome()`.
- **Account model.** One user's own sign-in. There is no usage-API reader, no quota-driven switching and no account rotation. Concurrent ACP sessions are separate `agy` processes under the same login, the shape Google confirmed on 2026-12-09.
- **Local state.** `~/.algodroid/settings.json`: 0 Antigravity or `agy` strings. The cached `~/.cache/algodroid/gateway-catalogue.json` (≈969 KB): 0 hits for the Antigravity regex and no `router:`, `pool:` or `mesh` ids.

### Hardening gaps (b): none is a §6 violation today
- **[Needs-review, low] ACP child environment is not scrubbed.**
  - `acpClient.ts` `buildAgyAcpEnv(baseEnv = process.env)` copies the whole parent environment and deletes only `ALGODROID_SESSION_ID`, `ALGODROID_CONTEXT_FILE` and `ALGODROID_VIEW_FILE`. The test pins `expect(env).toEqual({ PATH: '/bin' })` for a three-key input only.
  - Contrast `runner.ts` `buildAgyEnvironment`, which allowlists keys and states it strips "AlgoDroid launch secrets (`WP_STAMP_KEY`, gateway/provider API keys, `ALGODROID_*`)". The ACP path loses that boundary and also does not set `HOME` to the real home. Under the launcher's isolated `HOME`, `agy acp` would look for its sign-in there, so it likely fails with `Authentication required` (functional, not a ToS issue).
  - Why it is not a violation: the host does not read, store or forward Antigravity tokens, and `GEMINI_API_KEY` in the agent environment is the documented route. It becomes a §6(a)-adjacent concern only if an operator exports an Antigravity credential into the AlgoDroid process environment.
  - Fix: reuse the `buildAgyEnvironment` allowlist for ACP, and pass `GEMINI_API_KEY` explicitly if wanted.
- **[Needs-review, low] A second, weaker matcher in the mission router.**
  - `roleRouter.ts` `FORBIDDEN_UNATTENDED = /(?:^|[^a-z0-9])(?:agy|antigravity)(?:[^a-z0-9]|$)|agy[-_:/]?acp/i` is not the shared `namesAntigravity` (`/anti[-_ ]?gravity|(?<![a-z0-9])agy(?![a-z])/i`) that audit 5 settled on.
  - My probe (regex only): the mission matcher passes `agy2`, `agy9`, `omp/agy9/m`, `anti-gravity`, `Anti Gravity`, `antigravity2` and `AntigravityPro`, all of which the shared matcher refuses. The shared matcher in turn passes `agyacp`, which the mission one catches.
  - Mitigations: mission lanes come from the already-filtered catalog (`validateModels`, `antigravityRefusal`), and `isForbiddenUnattendedLane` also scans `canonicalModelKey` and `displayName`. A naming-evasion case would need an operator-authored lane.
  - Fix: import `entryNamesAntigravity` and `namesAntigravity` from `@algodyne/utils/models/antigravity` instead of the local regex.
- **[Needs-review, low] Opaque ids and user `customModels`** (carried from audit 5, still present). A `router:*` or pool id that names no Antigravity string, and user-written `customModels` or `--model` ids, pass every name-based matcher. The Antigravity regex is unchanged (`tools/gateway-models/antigravity.ts`). The live gateway catalogue currently contains none. The fix belongs to the gateway.
- **[Informational] README is stale.** `README.md` line 40: "Antigravity is used only as the unmodified `agy` CLI in headless mode (`agy -p`) as a subagent (`/agy`, `antigravity_run`)". HEAD also ships ACP (`/agy acp`, Desktop "Antigravity (ACP)" stage). Spec §5.7 asks the harness to state its pattern. `AGY_HELP` and `AGY_ACP_TOS_POLICY` in code do state it, so this is a documentation gap only.
- **[Informational] ACP flag use is unverified against `agy`.** The documented `agy acp` flags (https://antigravity.google/docs/ide/extensions/acp) do not list `--stdio`, which `buildAgyAcpArgs` always passes. The same page says `--process-per-session` is "Required for HTTP MCP servers that your editor configures", but the manager never sets `processPerSession`, so the loopback bridge may not reach `agy`. Both are functional questions I could not settle without invoking `agy`.
- **[Informational] Desktop sandbox default.** `/agy acp` defaults `sandbox = true`; the Desktop view's checkbox (`data-agy-sandbox`) has no `checked`, so sessions start unsandboxed. Every permission request still goes to the person.
- **[Informational] Regex edges and env overrides** (carried). Not matched by the shared regex: `0agy`, Unicode lookalikes, `anti__gravity`. `ALGODROID_REAL_HOME` and `ALGODROID_AGY_BIN` are read from the process environment only; model and tool inputs cannot set them (`runSchema` has no `HOME`, `env` or `binary` field). Pointing them at another person's home or a modified binary needs operator file access.

## Prior findings (audit 5 and earlier), re-checked at b12199c2
| Finding | Status | Evidence |
|---|---|---|
| Lane failover treats `antigravity/*` as a lane | Fixed (holds) | `laneFailover.ts` `isLaneModelId`: `if (namesAntigravity(trimmed)) return false;` |
| Tests, docs and telemetry label `antigravity/` | Fixed (holds) | `rg 'antigravity/'` matches only `@/services/antigravity/…` import paths; README and docs only say "never a model lane" |
| No catalog exclude | Fixed (holds) | `catalog.ts` `antigravityRefusal`, `refusalThroughAliases` (line 393) |
| README missing the `agy -p` statement | Fixed, but now **incomplete** | README line 40 present; omits ACP (see gap above) |
| `sessionAliases` carry-over bypasses exclude | Fixed (holds) | `settings.ts:83` `keepAllowed(oldIds.flatMap(aliasFor))`; `main.ts:109` |
| Matcher misses `provider`, `worker_id`, `owned_by` | Fixed (holds) | `catalog.ts` `findNamedString` recursive scan |
| `isLaneModelId` ignores the entry's `model` | Fixed (holds) | `laneFailover.ts` `resolvesToAntigravity` over `entryNamesAntigravity` |
| `SLUG_PREFIX` lists `antigravity` | Fixed (holds) | `PowerlineStatusLine.tsx:122` has no `antigravity` |
| Id-only `agy` token, `agy2`, `agy.v1`, `agy@work`, `anti-gravity` | Fixed in the shared matcher (holds); **mission router weaker, see above** | regex probe |
| Catalog `display_name` and `aliases` | Fixed (holds) | `findNamedString` |
| Fresh live-refresh models not filtered | Fixed (holds) | `liveGatewayModels.ts:121` `value.filter((entry) => !entryNamesAntigravity(entry))` |
| Carry-over `knownModels` and `retainActiveModels` | Fixed (holds) | `liveGatewayModels.ts:272,294` |
| Opaque `router:` and pool ids | Still present (gateway side) | Regex unchanged (`tools/gateway-models/antigravity.ts:17`); cached catalogue has no `router:`, `pool:` or `mesh` ids |
| User `customModels` and `--model` | Still present (by design) | no change |
| `ALGODROID_REAL_HOME` guard | Still dropped, low risk | `client.ts:52` `process.env.ALGODROID_REAL_HOME \|\| passwdHome()`; `ALGODROID_AGY_BIN` read in `runner.ts:77` and `acpClient.ts:66` |
| `catalog.ts` glob rewrite (#since 9a125544) | Not a regression | `globMatches` replaced regex with a non-regex matcher; it governs include/exclude patterns, not the Antigravity refusal |

## Per-path verdicts
| Path | Verdict |
|---|---|
| `/agy`, `antigravity_run`, `antigravity_models`, headless runner | Compliant |
| `/agy acp`, `AgyAcpClient`, session manager | Compliant (env scrub gap, low) |
| Desktop Antigravity (ACP) stage, `agy-acp-ipc.ts` | Compliant |
| Loopback MCP bridge | Compliant (supported MCP customization) |
| Lane failover, gateway sync, `sessionAliases`, live refresh | Compliant |
| Mission engine router | Compliant; weaker matcher (low) |
| Opaque pool, router and mesh ids; user `customModels` and `--model` | Needs-review (low, gateway side or by design) |
| Deployed tree `~/.local/share/algodroid` | Identical to main (see Uncertainties) |

## Recommendations
1. Make `buildAgyAcpEnv` an allowlist (reuse `buildAgyEnvironment`), set `HOME` to the real home, and update the test that currently pins only the three stripped keys.
2. Replace `roleRouter.ts` `FORBIDDEN_UNATTENDED` with the shared `namesAntigravity` and `entryNamesAntigravity`.
3. Update the README `Antigravity as a subagent only` bullet to name both patterns (headless `agy -p` and the interactive ACP client).
4. Verify `--stdio` and `--process-per-session` against an installed `agy` (outside this read-only audit); drop `--stdio` if it is not a supported flag, and pass `--process-per-session` when an MCP bridge is attached.
5. Have the gateway publish a refusable `provider` or `profile_id` for pool and router ids that front Antigravity (carried).

## Uncertainties
- **Deployed tree.** `~/.local/share/algodroid/current` → `releases/cb78680433d99f22` (deployed 2026-12-10 08:22 JST, one minute after the HEAD commit). `diff -rq` of `src`, `packages`, `tools`, `scripts`, `tests` and `docs` against the b12199c2 clone shows no difference. The listed Antigravity, ACP, mission, gateway-model, launch and README files are byte-identical under `cmp`. The bundles under `dist/` contain the ACP client (`session/request_permission`, `tos_violation`) and the mission-router message (`chunk-2map573p.js`). The deployed build does not lag. I did not diff the full compiled bundles against a fresh build.
- I did not run `agy`, the tests, the Desktop app or the live gateway, so ACP flag acceptance, whether the bridge reaches `agy`, and runtime sign-in behavior under the launcher `HOME` are unverified.
- Google's automated enforcement is undisclosed; a source audit cannot rule out a false-positive suspension.
- Whether a client that executes `agy` tool calls itself would count as a raw proxy is unresolved at Google (open forum question). AlgoDroid does not do that (`clientCapabilities: {}`).
- Gateway routing, the contents of the live gateway catalogue beyond the cached file, and `agy` behavior are outside this repo.

Based on Antigravity Terms §6 and FAQ as read on 2026-12-10. Not legal advice.

Top 3 files to open: `src/services/antigravity/acpClient.ts`, `src/services/mission-engine/roleRouter.ts`, `src/commands/agy.ts`
