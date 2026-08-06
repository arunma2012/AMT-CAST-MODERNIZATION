# CAST Imaging Power - Onboarding Flow Guide

This document describes the complete onboarding flow for the AMT-CAST-Modernization Power.

---

## Step 0: Verify Connection

When the power is first activated, Kiro checks if CAST Imaging is reachable by calling `applications`.

**If the call fails** — Kiro prompts the user:

> "I need your CAST Imaging connection details to proceed. Please provide:
> 1. **CAST Imaging URL** — base URL of your instance (e.g. `https://imaging.yourcompany.com`)
> 2. **API Key** — from your CAST Imaging profile
> 3. **Tenant** — optional, leave empty for single-tenant setups"

Credentials are stored in `~/.kiro/settings/mcp.json` locally and never shared.

**If the call succeeds** — skip straight to Step 1.

---

## Step 1: List Applications

Kiro calls `applications` and presents whatever is in the user's CAST Imaging instance:

> "You have **N applications** in your CAST Imaging instance:
> 1. AppName1 — analyzed on [date]
> 2. AppName2 — analyzed on [date]
> ...
>
> Which application would you like to assess?"

The user picks one by name or number.

---

## Step 2: Deep Assessment

Kiro runs a full parallel assessment of the selected application across:
- Architecture (layers, components, dependencies)
- Quality posture (CVEs, structural flaws, ISO-5055, cloud blockers)
- Transactions and data flows
- Database schema
- External packages and versions
- Migration/modernization advisors

---

## Step 3: Assessment Summary

Kiro presents a structured summary with specific counts and locations drawn entirely from CAST Imaging data — no generic advice.

Example shape of the summary:
```
## Assessment Summary: <AppName>

### Technology Stack
- Language/Runtime: [detected from analysis]
- Frameworks: [detected from analysis]
- Databases: [detected from analysis]

### Application Size
- [X] objects, [Y] transactions, [Z] data graphs

### Quality Posture
- CVEs: [X] critical, [Y] high
- Structural Flaws: [X] total
- ISO-5055 Violations: [X] total
- Cloud Blockers: [X] total

### Advisors
- [Advisor name]: [N] rules triggered
```

---

## Step 4: Targeted Probing

Kiro asks specific questions based on what was actually found — not a generic menu.

Examples:
- *"I found 3 data-flow-confirmed SQL injection vulnerabilities across 2 DAO files. Want to generate a remediation plan for these?"*
- *"The app uses Java 8 with 24 deprecated API usages across 18 files. Are you targeting Java 17 or 21?"*
- *"I found 12 hardcoded network resources and 5 cloud blockers. Are you targeting AWS deployment?"*
- *"There are 65 unreferenced methods and 53 orphaned JSP pages. Want to plan a dead code removal?"*

---

## Step 5: Pattern Selection

Based on user answers, one or more modernization patterns are selected:

| Category | Patterns |
|----------|---------|
| Technology Upgrade | Language version, Framework version, Framework migration |
| Security Remediation | CVE remediation, Structural flaw fixes |
| Code Refactoring | Dead code removal, Complexity reduction, Coupling fixes |
| Cloud Readiness | Cloud blocker resolution, State externalization, Containerization |

---

## Step 6: Transformation Plan

Kiro drills deeper with pattern-specific data collection, then generates a full plan:

```markdown
# Modernization Plan: <AppName>
Pattern: <selected>
Generated: <date>

## Executive Summary
## Scope
## Current State (CAST Imaging Data)
## Target State
## Transformation Strategy
  ### Phase 1 ...
  ### Phase 2 ...
## Risk Assessment
## CAST Imaging Verification Checkpoints
## Estimated Effort
```

Every file path, line number, and count in the plan comes from CAST Imaging — nothing is fabricated.

---

## Step 7: Review & Execute

The plan is presented for review. The user:
1. Reviews the plan — especially any DO NOT MODIFY sections (shared interfaces)
2. Edits phases to match their timeline
3. Executes changes in their preferred workflow
4. Uses the CAST Imaging verification checkpoints to confirm each phase is complete

---

## Error Handling

| Error | Response |
|-------|----------|
| Cannot reach CAST Imaging URL | Prompt to verify URL and network access |
| Invalid API key (401) | Prompt to regenerate key from CAST Imaging profile |
| No applications found | Check if applications have been analyzed in CAST Imaging |
| Specific insight not configured | Note it in the summary and continue with what is available |

---

## Key Principles

1. **Data drives decisions** — every finding backed by real CAST Imaging data
2. **No hardcoded app names** — always list and let the user choose
3. **No fabrication** — if data is missing, say so and skip that section
4. **Human oversight** — user reviews and approves before any code changes
5. **All violations counted** — none skipped; repeated patterns grouped with counts
