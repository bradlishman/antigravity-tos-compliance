# Technical Specification: Legally Integrating Google Antigravity (agy) into a Third-Party Harness

**Version:** 1.0  
**Date:** 2026-12-05  
**Audience:** AI agents implementing harness integrations  
**Status:** Based on Google Antigravity Additional Terms of Service (Section 6, updated ~2026-12-01) and official FAQ

## 1. Purpose

This specification defines the compliant method for integrating the Google Antigravity agent harness (CLI/TUI binary commonly invoked as `agy`) into a third-party coding harness or agent framework. Compliance is functional, not based on a whitelist. The goal is to use Antigravity entitlements (Google AI Pro/Ultra or free) without violating the Terms of Service.

## 2. Governing Rules (Exact Policy Summary)

Per the Antigravity FAQ and Terms:

**Prohibited:**
- Using Antigravity entitlements or credentials (such as OAuth tokens) directly inside third-party software, tools, or services outside the official Antigravity runtime.
- Modifying or bypassing the Antigravity runtime.
- Repurposing the Antigravity harness as a raw model proxy for an external agent loop or inference backend.
- Sharing, pooling, or reselling individual entitlements across multiple users.
- Using internal APIs (e.g., for usage/quota data outside the supported CLI interface).

**Permitted:**
Running the **unmodified** Antigravity harness through its supported interfaces, including:
- Wrapping it with a third-party UI (e.g., via Agent Client Protocol / ACP).
- Calling it as a tool or subagent from another harness.
- Using the Antigravity CLI in headless mode (`agy -p`).
- Configuring it through supported customization and extension mechanisms (custom agents, MCP servers, skills, rules, hooks, plugins, or supported prompt extensions).

Violations may suspend Antigravity access (with appeal path) but do not affect the broader Google account.

**Staff clarification (Rody Davis):**
- Do not modify the harness or binary.
- Only use ACP or headless CLI `-p` method.
- Cannot use internal APIs.
- Cannot use account pooling.

## 3. Compliant Integration Patterns

### Pattern A: ACP (Recommended for interactive / editor-style integration)
- Launch the **unmodified** official `agy` (or the official `antigravity-acp` binary from the ACP Registry) as a subprocess.
- Communicate exclusively over the Agent Client Protocol (JSON-RPC over stdio or the documented ACP transport).
- The host harness must not inject its own system prompts, tool definitions, or conversation history in a way that turns Antigravity into a raw model backend. Antigravity remains the agent.
- Authentication must occur inside the official Antigravity runtime (native OAuth flow for `oauth-personal`, Gemini API key, Enterprise, etc.). The host must never extract, store, or proxy OAuth tokens.
- Human user drives the session (interactive use). Autonomous background loops that treat `agy` as a pure model endpoint are higher risk.

**Reference implementation:** T3 Code — it installs/manages the official ACP runtime and performs independent sign-in.

### Pattern B: Headless CLI (`agy -p`)
- Spawn the unmodified `agy` binary with the `-p` (print/headless) flag.
- Pass prompts via stdin/arguments or the documented headless interface.
- Capture structured output (including `agy -p "/usage"` for quota).
- Suitable for tool/subagent calls from another harness.
- Same constraints: no binary modification, no token proxying, no treating it as a raw model proxy.

### Pattern C: Extensions only
- Use official extension points (MCP servers, skills, hooks, plugins, custom agents) **inside** a running unmodified Antigravity instance.
- Do not wrap or proxy the model endpoint.

## 4. Non-Compliant Patterns (Do Not Implement)

| Pattern | Why it violates |
|---------|-----------------|
| Extract OAuth tokens from Antigravity and use them in another tool | Explicitly prohibited — credentials outside official runtime |
| Proxy/shim that spoofs Cloud Code Assist or Antigravity OAuth | Same as above (historical Oh My Pi approach) |
| Treat `agy` / ACP as a raw model backend while the outer harness owns the agent loop, system prompt, and tool protocol | "Repurposing the harness as a raw model proxy" |
| Modify the binary, patch the runtime, or intercept internal APIs | Explicitly prohibited |
| Account pooling / rotation / shared entitlements | Explicitly prohibited |
| Automated multi-account rotation under consumer OAuth | Prohibited |

## 5. Implementation Checklist for an Agent

1. **Obtain the official binary only**
   - Use the official installer, ACP Registry binary, or user-provided path to the genuine `agy` executable.
   - Never ship a modified binary or a reimplementation of the protocol that talks to Google’s model endpoints with Antigravity credentials.

2. **Authentication**
   - Trigger the official sign-in flow inside the Antigravity process.
   - Support the documented methods: Google account OAuth (`oauth-personal`), Gemini API key, Gemini Enterprise, Vertex/Agent Platform.
   - Never read, log, or forward tokens outside the official process.

3. **Invocation**
   - Prefer `agy acp` (or equivalent official ACP entry point) for interactive clients.
   - Prefer `agy -p` for tool/subagent or scripted calls.
   - Pass only user prompts and supported parameters. Do not inject outer-harness system prompts that override Antigravity’s agent identity.

4. **Process boundary**
   - Spawn as a subprocess. Communicate via documented ACP or CLI interfaces only.
   - Do not attach debuggers, LD_PRELOAD, or other runtime interception.

5. **Quota and telemetry**
   - Query usage only via `agy -p "/usage"` (or equivalent documented command).
   - Do not scrape internal endpoints.

6. **Multi-user / commercial**
   - Consumer OAuth is for the individual user’s own interactive use.
   - For third-party paid products, direct users to Gemini API key or Enterprise rather than embedding consumer Antigravity logins.

7. **Verification**
   - Confirm the binary hash or signature matches the official distribution when possible.
   - Document the integration method in code comments or README so it is auditable.

## 6. Example Pseudocode (Compliant Headless Subagent Call)

```bash
# Spawn unmodified official binary
agy -p --output-format json <<'EOF'
User request that Antigravity should handle as the agent
EOF
```

For ACP:
```text
# Launch: agy acp
# Then speak JSON-RPC per Agent Client Protocol spec
# Auth happens inside the agy process
```

## 7. Testing & Compliance Self-Check

Before shipping:
- [ ] Binary is the official, unmodified `agy` / `antigravity-acp`.
- [ ] No OAuth token is ever read or written by the host code.
- [ ] Communication is only via ACP or `agy -p`.
- [ ] No internal Google APIs are called.
- [ ] No account pooling logic exists.
- [ ] The outer harness does not treat Antigravity purely as a model completion endpoint (system prompt + tool loop owned by outer agent).

## 8. References

- Official FAQ: https://antigravity.google/docs/faq/
- Terms: https://antigravity.google/terms/
- ACP documentation: https://antigravity.google/docs/cli/acp
- Headless: https://antigravity.google/docs/cli/headless
- Staff clarifications (Rody Davis, Dec 2026) on required methods

**Disclaimer:** This specification is derived from publicly available Google documentation and staff statements as of December 2026. Google’s terms and enforcement can change. Always consult the current official Terms of Service. This is not legal advice.
