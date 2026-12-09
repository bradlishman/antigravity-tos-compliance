---
name: antigravity-tos-analyzer
description: "Analyze open-source coding harness or agent source code for compliance with Google Antigravity Terms of Service when integrating agy, and guide compliant agy integrations. Use when checking if a harness (T3 Code, OpenCode, Pi, Claude Code wrappers, etc.) can legally call the Antigravity CLI/ACP binary, or when adding agy support to a harness."
type: workflow
lifecycle: active
---

# Antigravity ToS Analyzer

Determine whether a harness's Google Antigravity (`agy` / ACP) integration complies with the Antigravity Additional Terms of Service §6. For a new integration, the same files tell you how to build it compliantly.

## Files

- `references/integration-spec.md`: the rules (§2: Terms §6 verbatim, other binding Terms sections, FAQ, staff guidance), compliant patterns (§3), violations (§4), checklist (§5), verified invocation examples (§6).
- `references/tos-criteria.md`: red and green flags in source code, severities, search terms, known examples.

## Workflow

1. **Check the current ToS before every audit or integration.** This step is mandatory; never audit against the snapshot alone.
   - Fetch https://antigravity.google/terms/. Compare §6 word for word with the verbatim quote in `integration-spec.md` §2.1 (a programmatic string comparison, not a skim). Scan the preamble, §4 and §8 against §2.2.
   - Fetch https://antigravity.google/docs/faq/ and compare the two third-party entries ("Can I use third-party software…" and "Can I use Antigravity CLI headless mode from another harness…") with §2.3.
   - Search recent news, e.g. `Antigravity terms of service update`, limited to the past month. Look for changes or staff guidance not yet in §2.4.
   - In the report, state the date checked and the result: **unchanged**, or **changed**, quoting the new text.
   - If anything changed:
     - the live text wins;
     - judge the harness against it;
     - update `integration-spec.md` §2 (new quote and "Sources read" date) and any affected rows in `tos-criteria.md`;
     - flag every prior audit in `audits/` whose verdict the change could affect.
2. **Obtain the source.** Clone or locate the harness repository. Find the integration with the search terms in `tos-criteria.md`.
3. **Classify the pattern.** ACP subprocess, headless `agy`, extensions only, or none (`integration-spec.md` §3).
4. **Check every row** of the checklist below. Quote evidence as `path` + symbol (and line where it helps).
5. **Verdict.**
   - Any High red flag: **Non-compliant**.
   - Only Needs-review items: **Needs-review**.
   - Supported pattern, no red flags: **Compliant**.
   - Name anything source cannot settle (runtime-downloaded binaries, server-side logic).

## Checklist

| Check | Compliant if | High red flag if |
|---|---|---|
| Binary | Spawns unmodified `agy` or the registry `antigravity-acp` archive | Ships a patched/forked binary or reimplements Google model calls with Antigravity credentials |
| Auth | Sign-in runs inside the Antigravity process; host never touches tokens | Reads, stores, proxies or spoofs OAuth tokens / Cloud Code Assist auth |
| Interface | ACP JSON-RPC or headless `agy` only | Internal or undocumented Google endpoints, UI scraping |
| Agent ownership | Antigravity runs its own loop and tools | Outer harness owns system prompt, tool protocol and loop; `agy` only completes |
| Accounts | One user's own entitlements | Pooling, sharing, or rotating across users or accounts |
| Runtime | No interception | `LD_PRELOAD`, debugger attach, traffic rewriting |
| Quota | `agy usage` or `agy -p "/usage"` | Internal usage APIs |

## Report Format

```markdown
# Antigravity ToS Analysis: [Harness Name]

**Verdict:** Compliant | Non-compliant | Needs-review
**Date:** YYYY-MM-DD
**Pattern:** ACP | Headless | Extensions only | None
**Sources reviewed:** [repo@commit, files]
**ToS checked:** YYYY-MM-DD, §6 and FAQ unchanged | changed (quote)

## Summary
[2-3 sentences]

## Evidence
### Compliant aspects
- ...
### Violations / Risks
- [High | Needs-review] Description: `path` `symbol` quote

## Recommendations
1. ...

## Uncertainties
- ...

Based on Antigravity Terms §6 and FAQ as read on [date]. Not legal advice.
```
