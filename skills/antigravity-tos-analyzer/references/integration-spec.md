# Technical Specification: Integrating Google Antigravity (`agy`) into a Third-Party Harness

**Version:** 1.1
**Sources read:** 2026-12-10 (Terms update announced 2026-12-01; §6 re-verified word for word 2026-12-10)
**Audience:** AI agents implementing or auditing harness integrations

## 1. Purpose

How a third-party harness runs Google Antigravity (`agy`) with a user's Antigravity entitlements (free, Google AI Pro/Ultra, Gemini Enterprise) without breaching the Antigravity Additional Terms of Service. Compliance is functional: there is no whitelist of approved harnesses.

## 2. Governing Rules

### 2.1 Terms §6 (verbatim, https://antigravity.google/terms/)

> Do not abuse, harm, interfere with, or disrupt the Service. This includes, but is not limited to: (a) using entitlements or credentials (such as OAuth tokens) provided by the Antigravity service directly within third-party software, tools, or services outside the official Antigravity runtime; (b) modifying or bypassing the Antigravity runtime, or repurposing the Antigravity harness to act as a raw model proxy for an external agent loop or inference backend; or (c) sharing, pooling, or reselling individual entitlements across multiple users. However, running the unmodified Antigravity harness through its supported interfaces—such as wrapping it with a third-party user interface (e.g., via agent client protocol), calling it as a tool or subagent from another harness, using the Antigravity CLI in headless mode, or configuring it through supported customization and extension mechanisms (such as custom agents, MCP servers, skills, rules, hooks, plugins, or supported prompt extensions)—is permitted. Violations may result in suspension of your Antigravity access with an appeal path for re-enablement. This will have no impact on your broader Google account.

### 2.2 Other Terms sections that bind integrations

- **Preamble:** access through Gemini for business, Gemini Team Standard, Google Cloud Platform or Google Workspace is governed by the terms your administrator accepted for that service.
- **§4:** the user is solely responsible for actions an AI Agent takes, including autonomous runs started from a harness.
- **§8:** selecting a third-party model (for example Claude) as the main agent model binds the user to that model's terms; for Anthropic, https://www.anthropic.com/legal/commercial-terms.

### 2.3 FAQ (https://antigravity.google/docs/faq/)

- Restates §6 under "Can I use third-party software (such as Claude Code, OpenClaw, or OpenCode) with my Antigravity account?" and adds: to connect a third-party agent **directly** to Gemini models, use a Gemini API key (Google AI Studio) or Gemini Enterprise Agent Platform, not Antigravity credentials.
- As of 2026-12-10 the FAQ entry's title lists "Hermes, OpenClaw, OpenCode, or Claude Code" and opens with a new sentence: a Google AI Ultra plan can be used **independently of your Antigravity login** for Gemini inference in participating third-party apps (such as Hermes, OpenClaw, OpenCode) when signing in with Google; see the FAQ link "using Google AI Ultra plans in participating apps". That is a separate, Google-sanctioned route and does not make Antigravity credentials usable outside the Antigravity runtime. The rest of the entry restates §6 and ends: violations may suspend Antigravity access with an appeal path and have no impact on the broader Google account.
- "Can I use Antigravity CLI headless mode from another harness or share accounts?": unmodified `agy -p`, including as a tool or subagent from another harness, is permitted; raw-model-proxy use and sharing, pooling or reselling entitlements are not.

### 2.4 Staff guidance (not part of the Terms)

Rody Davis (Google Antigravity), 2026-12-01, https://x.com/rodydavis/status/2127794616963580208:

- Do not modify the harness or binary.
- Use only ACP or the headless CLI `-p` method.
- Do not use internal APIs.
- Do not pool accounts.

Follow-up, https://x.com/rodydavis/status/2127795079528214756: reading usage through internal APIs is not supported; use the CLI (`agy -p "/usage"`).

The Terms prohibit pooling "across multiple users". The staff guidance is read as also covering one user combining several accounts' allowances. Treat that as a requirement.

Google forum replies, https://discuss.ai.google.dev/t/section-6-b-clarification-technical-boundary-between-permitted-headless-agy-cli-hooks-mcp-and-prohibited-raw-model-proxy/210790 (2026-12-08) and https://discuss.ai.google.dev/t/open-source-local-harness-that-spawns-the-official-agy-binary-as-worker-processes-under-the-users-own-ai-pro-login-within-the-terms/207032 (2026-12-09):

- Unmodified `agy` with `PreToolUse` hooks and local MCP servers is permitted.
- Unmodified `agy -p` as a child process of a local single-user harness is permitted on Google AI Pro and Ultra, including several processes in parallel or unattended; they share the user's plan quota.
- Never read, store or forward OAuth tokens; do not use `agy` as a raw model proxy or inference backend; do not pool or share accounts across users.
- Google does not disclose its automated enforcement criteria, and false-positive 403 suspensions have been reported.
- An open question on a pre-revision (2026-11-13) answer, whether `agy acp` as a model backend inside a third-party agent harness is permitted, was unanswered on 2026-12-09.

## 3. Compliant Integration Patterns

### Pattern A: ACP (interactive or editor-style clients)

- Launch the unmodified `agy acp` as a subprocess and speak Agent Client Protocol v1 (JSON-RPC over stdio). The server identifies itself as `Antigravity ACP Server`. Docs: https://antigravity.google/docs/ide/extensions/acp.
- The ACP Registry lists the same server under agent id `antigravity-acp` (command `agy_acp_server.par`, with a sha256 per platform archive): https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json.
- Authentication happens inside the Antigravity process: cached credentials from an interactive `agy` sign-in, `agy acp --login`, or an ACP auth method (`oauth-personal`, `oauth-business`, `gemini-api-key`, `agent-platform`, `terminal-login`). The host never reads, stores or forwards OAuth tokens. Passing `GEMINI_API_KEY` in the agent's environment is the documented API-key route.
- The host may send user prompts and use Antigravity's own customization (rules, skills, custom agents via `--agent`, MCP servers, `--ide-mcp-port`). Antigravity runs its own agent loop, tools and permission requests.
- Model availability: the ACP server offers Claude and GPT only to JetBrains IDEs, Android Studio, Android Performance Analyzer, Zed and Xcode. Other ACP clients get Gemini models.

### Pattern B: Headless CLI (`agy -p`)

- Spawn the unmodified `agy` with `-p`/`--print` for one turn, or `--input-format stream-json --output-format stream-json` for a multi-turn process fed over stdin. Docs: https://antigravity.google/docs/cli/headless.
- Headless mode reuses cached credentials. Sign in once interactively first. Without a terminal and without credentials, a run exits with `authentication required`.
- Suitable for tool or subagent calls and CI. Antigravity remains the agent: it runs its own tools and returns its result.

### Pattern C: Extensions only

- Extend a running, unmodified Antigravity through its supported mechanisms: custom agents, MCP servers, skills, rules, hooks, plugins, supported prompt extensions.

## 4. Non-Compliant Patterns

| Pattern | Rule broken |
|---|---|
| Extract Antigravity OAuth tokens and use them in another tool | Terms §6(a) |
| Proxy or shim that spoofs Cloud Code Assist / Antigravity auth to reach the models | Terms §6(a), §6(b) |
| Outer harness owns the agent loop, system prompt and tool protocol and uses `agy` (ACP or `-p`) only for completions | Terms §6(b): raw model proxy |
| Modify or patch the binary, or intercept the runtime (debugger, `LD_PRELOAD`, traffic rewriting) | Terms §6(b) |
| Call internal or undocumented Google endpoints (quota, usage, models) | Terms §6(b) bypassing; staff guidance |
| Share, pool, resell or rotate entitlements across users or accounts | Terms §6(c); staff guidance |

## 5. Implementation Checklist

1. **Binary**
   - Use the official installer, the ACP Registry archive, or a user-supplied path to the genuine `agy`.
   - Never ship a modified binary or a reimplementation that talks to Google's model endpoints with Antigravity credentials.
   - Where the registry archive is used, check its sha256 against the registry entry.
2. **Authentication**
   - Sign-in runs inside the Antigravity process (Pattern A methods).
   - Never read, log or forward tokens outside it.
3. **Invocation**
   - Use `agy acp` for interactive clients and `agy -p` (or stream-json headless) for tool, subagent and scripted calls.
   - Send prompts and supported parameters only.
4. **Process boundary**
   - Run Antigravity as a subprocess and talk to it only through documented ACP or CLI interfaces.
5. **Quota**
   - Read usage with `agy usage`, or `agy -p "/usage"`.
   - Both return a text report of tab-separated rows. Under `--output-format json` (`agy usage --json`), the report is in the `response` string of the JSON envelope.
   - `/usage` cannot be sent inside a `--input-format stream-json` session; run it as its own invocation.
6. **Accounts**
   - One user's own entitlements per integration.
   - Several instances signed in to different accounts must not be combined or rotated to stretch allowances.
   - A product serving other users directs each user to their own sign-in, a Gemini API key, or Gemini Enterprise.
7. **Auditability**
   - State the integration pattern in the harness's README or code comments.

## 6. Examples (verified against `agy` 1.5.24)

Single headless turn. The prompt is the value of `-p`, so pass it right after the flag or as `-p='…'`. `agy -p --output-format json` makes `--output-format` the prompt and errors.

```bash
agy -p "Review the diff in this workspace and list defects" --output-format json
```

Multi-turn headless process fed over stdin:

```bash
printf '%s\n' '{"event":"user","message":{"content":"Review the diff in this workspace"}}' \
  | agy --input-format stream-json --output-format stream-json
```

ACP: the client launches `agy acp` with the project directory as working directory and speaks ACP v1 JSON-RPC over stdio. Authentication happens inside the `agy` process.

## 7. Pre-Ship Self-Check

- [ ] Binary is the official, unmodified `agy` or the registry's `antigravity-acp` archive.
- [ ] Host code never reads or writes an Antigravity OAuth token.
- [ ] Communication is only via ACP or headless `agy`.
- [ ] No internal Google endpoints are called; usage comes from `agy usage` or `agy -p "/usage"`.
- [ ] No pooling, sharing or rotation of entitlements across users or accounts.
- [ ] Antigravity runs its own agent loop; the host does not use it as a completion endpoint.
- [ ] Third-party model use (Terms §8) and administrator terms (Terms preamble) are accounted for.

**Disclaimer:** Derived from Google's published Terms, FAQ and docs and staff statements, as read on 2026-12-10. Terms and enforcement can change; re-read the sources above before relying on this. Not legal advice.
