---
name: antigravity-tos-analyzer
description: "Analyze open-source coding harness or agent source code for compliance with Google Antigravity Terms of Service when integrating agy. Use when checking if a harness (T3 Code, OpenCode, Pi, Claude Code wrappers, etc.) can legally call the Antigravity CLI/ACP binary."
type: workflow
lifecycle: active
---

# Antigravity ToS Analyzer

Analyze the source code of any open-source harness to determine whether its method of integrating Google Antigravity (`agy` / ACP) complies with the Antigravity Additional Terms of Service (Section 6, updated December 2026).

## When to Use

Trigger when a user asks to:
- Check if a specific harness (or its Antigravity provider) is ToS-compliant
- Review source code for Antigravity integration risks
- Determine whether a PR or feature that adds `agy` support is legal
- Compare an implementation against the official rules

## Core Workflow

1. **Obtain the source**
   - Clone or locate the repository (prefer official GitHub).
   - Identify the Antigravity / `agy` / ACP integration files (search for: `agy`, `antigravity`, `acp`, `oauth`, `gemini`, provider names).

2. **Load the compliance criteria**
   - Read `references/tos-criteria.md` for the exact rules and red-flag patterns.
   - Optionally load the full technical specification at `../agy-harness-integration-spec.md` if more context is needed.

3. **Static analysis checklist**
   Run through every item in the checklist below. For each, quote relevant code snippets with file paths and line numbers.

4. **Produce a verdict**
   Output a structured report:
   - **Overall verdict**: Compliant / Non-compliant / High-risk / Needs-review
   - **Supported pattern used** (ACP subprocess, headless `agy -p`, extensions only, or none)
   - **Red flags found** (list with evidence)
   - **Green flags**
   - **Recommendations** (what to change to become compliant)
   - **Confidence** (High / Medium / Low) and remaining uncertainties

5. **If dynamic testing is possible**
   - Note any runtime behaviors that cannot be determined from source alone (e.g., actual binary invocation).

## Analysis Checklist

| Check | Compliant if... | Red flag if... |
|-------|-----------------|----------------|
| Binary source | Spawns official unmodified `agy` or `antigravity-acp` from ACP Registry / user PATH | Ships its own binary, patches, or reimplements the protocol talking to Google endpoints with Antigravity creds |
| Auth flow | Triggers official sign-in inside the Antigravity process; never reads tokens | Extracts, stores, proxies, or spoofs OAuth tokens / Cloud Code Assist traffic |
| Invocation method | Uses ACP (JSON-RPC) or `agy -p` only | Calls internal APIs, scrapes UI, or uses undocumented endpoints |
| Agent ownership | Antigravity remains the agent; outer harness treats it as a tool/subagent | Outer harness owns system prompt, tool loop, and history; uses agy purely as a model backend |
| Account handling | Single-user interactive use | Pooling, rotation, multi-account sharing of entitlements |
| Modifications | No binary modification, no LD_PRELOAD, no runtime injection | Any patching or interception of the harness |

## Output Format

```markdown
# Antigravity ToS Analysis: [Harness Name]

**Verdict:** Compliant | Non-compliant | High-risk | Needs-review
**Date:** YYYY-MM-DD
**Sources reviewed:** [list of files]

## Summary
[2-3 sentences]

## Evidence

### Compliant aspects
- ...

### Violations / Risks
- [Severity] Description — `file:line` quote

## Recommendations
1. ...

## References
- Based on Antigravity FAQ and Terms as of Dec 2026
```

## Important Notes

- Compliance is functional. There is no whitelist.
- T3 Code is a known compliant example (runs official ACP binary + independent sign-in).
- Historical Oh My Pi OAuth proxying was non-compliant.
- Always note that terms can change and this is not legal advice.
- Prefer primary sources: https://antigravity.google/docs/faq/ and https://antigravity.google/terms/

See `references/tos-criteria.md` for the full criteria and red-flag regex patterns.
