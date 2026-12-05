---
description: "Exact Antigravity ToS criteria, red-flag patterns, and compliant vs non-compliant examples for harness analysis"
connections: []
---

# Antigravity ToS Criteria (as of 2026-12-05)

## Official Rules (FAQ + Terms Section 6)

**Prohibited:**
- Using Antigravity entitlements or credentials (OAuth tokens) directly inside third-party software outside the official Antigravity runtime.
- Modifying or bypassing the Antigravity runtime.
- Repurposing the harness as a raw model proxy for an external agent loop or inference backend.
- Sharing, pooling, or reselling individual entitlements.
- Internal APIs for usage etc.

**Permitted (unmodified harness only):**
- Third-party UI via Agent Client Protocol (ACP)
- Calling as tool or subagent from another harness
- Headless CLI (`agy -p`)
- Supported extensions (MCP, skills, hooks, plugins, custom agents, prompt extensions)

Staff rules (Rody Davis):
- Do not modify harness/binary
- Only ACP or headless `agy -p`
- No internal APIs
- No account pooling

## Red-Flag Patterns (search the source for these)

### High severity
- Code that extracts or stores OAuth tokens from Antigravity processes or browser flows
- Proxies that forward Antigravity OAuth to other endpoints
- Spoofing of Cloud Code Assist or Antigravity authentication headers
- Custom reimplementation of the model endpoint using Antigravity credentials
- Binary patching, ASAR modification, or shipping a forked `agy`
- Account rotation / multi-account pool logic tied to Antigravity entitlements

### Medium severity
- Outer harness injecting its own system prompt and full tool protocol while treating `agy` as a completion backend
- Direct calls to undocumented Google internal endpoints
- Scraping of Antigravity UI or internal state instead of ACP / `-p`

### Low / needs-review
- Heavy wrapping of ACP that still launches the official binary
- Automated non-interactive loops (evaluate context carefully)

## Green-Flag Patterns
- Spawns official `agy` or `antigravity-acp` binary as subprocess
- Uses documented ACP JSON-RPC or `agy -p`
- Auth happens inside the official process (user is prompted to sign in via official flow)
- Treats Antigravity as the agent / subagent, not as a raw model
- Usage queries via `agy -p "/usage"`

## Known Examples
- **Compliant:** T3 Code — official ACP runtime + independent sign-in
- **Non-compliant (historical):** Early Oh My Pi Antigravity provider that proxied OAuth

## Search Terms
`agy`, `antigravity`, `acp`, `oauth`, `refresh_token`, `oauth-personal`, `cloud code`, `gemini`, `modelProvider`, `agy -p`, `antigravity-acp`
