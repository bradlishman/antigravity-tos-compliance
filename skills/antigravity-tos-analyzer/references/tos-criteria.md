---
description: "Red-flag and green-flag source patterns for auditing a harness's Antigravity integration; the rules themselves are in integration-spec.md §2"
---

# Antigravity Integration Audit Criteria

The rules (Terms §6 verbatim, FAQ, staff guidance) are in `integration-spec.md` §2. The violation table is in `integration-spec.md` §4. This file maps those rules to what to look for in source code.

## Red Flags

### High: breach (verdict Non-compliant)
- Code reads, extracts, stores or forwards Antigravity OAuth tokens (keyring reads, `~/.gemini` credential files, browser-flow capture).
- Proxies or shims that spoof Cloud Code Assist / Antigravity auth headers or call Google model endpoints with Antigravity credentials.
- Outer harness supplies its own system prompt, tool protocol and loop, and uses `agy` (ACP or `-p`) only to get completions.
- Binary patching, shipping a forked `agy`, `LD_PRELOAD`, debugger attach, or rewriting the runtime's traffic.
- Calls to internal or undocumented Google endpoints, such as quota/usage or model lists, instead of `agy usage` / `agy -p "/usage"` / `agy models`.
- Account pooling, sharing or automatic rotation across users or accounts, for example switching accounts when one hits its limit.

### Needs-review
- Several Antigravity instances signed in to different accounts. Compliant only if nothing combines or rotates their allowances; check for quota-driven switching logic.
- Heavy ACP wrapping that still launches the official binary: confirm prompts are user prompts plus supported customization, not a replacement agent protocol.
- A product that lets multiple end users share one signed-in instance.

## Green Flags
- Spawns `agy acp`, `agy -p`, or the registry's `antigravity-acp` archive (`agy_acp_server.par`) as a subprocess, unmodified.
- Sign-in runs inside the Antigravity process: cached `agy` login, `agy acp --login`, or ACP auth methods (`oauth-personal`, `oauth-business`, `gemini-api-key`, `agent-platform`, `terminal-login`).
- Antigravity runs its own tools and permission requests; the host renders them.
- Usage read via `agy usage` or `agy -p "/usage"`.
- Registry archive sha256 checked against the registry entry.

## Search Terms
`agy`, `antigravity`, `antigravity-acp`, `agy_acp_server`, `acp`, `oauth`, `oauth-personal`, `refresh_token`, `access_token`, `cloudcode`, `cloudcode-pa`, `gemini`, `GEMINI_API_KEY`, `keyring`, `/usage`, `agy usage`, `rotate`, `pool`

## Known Examples
- **T3 Code** (https://github.com/pingdotgg/t3code, `docs/user/providers-antigravity.md`): runs Google's official ACP agent with a T3-managed runtime or user `agy`, sign-in inside Antigravity, usage via `agy usage`. It supports one instance per Google account. Audit any account-switching logic before calling it compliant.
- **Early Oh My Pi Antigravity provider:** proxied Antigravity OAuth to the models. Non-compliant under §6(a).
