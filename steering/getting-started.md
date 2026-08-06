---
inclusion: auto
---

# CAST Imaging Modernization: Getting Started

## What This Power Does

This power performs end-to-end application modernization assessment using CAST Imaging structural analysis. It follows a structured workflow:

**Assessment Phase**: Deep analysis → Pattern detection → Data-driven probing  
**Planning Phase**: Focused data collection → Transformation plan generation  
**Handoff Phase**: Present plan → User reviews and approves before execution

---

## Workflow

### Step 0: Verify CAST Imaging MCP Configuration

Before doing anything else, verify the CAST Imaging MCP server is accessible:

1. Attempt to call `applications` to test the connection
2. **If the call fails**, prompt the user for credentials:

   > "I need your CAST Imaging connection details to proceed. Please provide:
   > 1. **CAST Imaging URL** — base URL of your CAST Imaging instance (e.g., `https://imaging.example.com`)
   > 2. **CAST Imaging API Key** — your API key for authentication
   >
   > Credentials are stored only in your local MCP configuration and never sent elsewhere."

3. Once credentials are provided, instruct user to add to `.kiro/settings/mcp.json`:

```json
{
  "mcpServers": {
    "imaging": {
      "type": "http",
      "url": "<cast_imaging_url>/mcp/",
      "headers": {
        "x-api-key": "<your_api_key>"
      }
    }
  }
}
```

4. Retry `applications` call to confirm connection
5. **If call succeeds on first attempt**, skip this step

---

### Step 1: Application Selection

- Call `applications` to list all available applications
- Present the list to the user with delivery dates
- Let the user select one (or ask if they want a portfolio overview first)
- Confirm selection before proceeding

---

### Step 2: Deep Assessment

Gather ALL of the following for the selected application. Make parallel calls where possible:

| Tool | What It Provides |
|------|-----------------|
| `stats` | Size, complexity, technologies, element counts |
| `architectural_graph` (nodes + links, layer → element-type) | Full architecture structure |
| `quality_insights` (all 5: cve, structural-flaws, iso-5055, cloud, green) | Complete quality posture |
| `packages` | External dependencies with versions |
| `transactions` + `transaction_profiles` | API/UI endpoints and business flows |
| `data_graphs` + `data_graph_profiles` | Data entity interactions |
| `inter_applications_dependencies` | Cross-application coupling |
| `application_database_explorer` | Database tables |
| `application_iso_5055_explorer` | ISO-5055 characteristics |
| `object_profiles` | Object type distribution |
| `advisors` (list + rules for each) | Migration/modernization rules |

Then drill deeper:
- `transaction_details` (type_graph + complexity) for top 5 largest transactions
- `quality_insight_violations` (without locations first for summaries, then `include_locations=True` per rule in severity order)
- `object_details` (focus="code") for up to 5 representative objects per violation category
- `source_files` + `source_file_details` (nature="inventory") to verify file/object matches

---

### Step 3: Present Assessment Summary

Synthesise findings into a structured summary with SPECIFIC counts and locations:

```
## Assessment Summary: [AppName]

### Technology Stack
- Language/Runtime: [e.g., Java 8, .NET 4.8, Node.js 14]
- Frameworks: [e.g., Spring MVC 4.3, Hibernate 5.2]
- Databases: [e.g., Oracle 12c, MySQL 5.7]
- Key dependencies: [with versions]

### Application Size
- [X] objects, [Y] transactions, [Z] data graphs
- [N] files across [M] components

### Architecture
- [X] layers, [Y] components
- High coupling areas: [specific components]

### Quality Posture
- CVEs: [X] critical, [Y] high, [Z] medium
  - Top: [library name + version + CVE IDs]
- Structural Flaws: [X] total
  - Top types: [flaw type: count]
- ISO-5055 Violations: [X] total
- Cloud Blockers: [X] total
  - [type: count, e.g., hardcoded configs: 15]
- Green Patterns: [X] issues

### Advisors
- [Advisor name]: [N] rules triggered, [M] violations
```

---

### Step 4: Data-Driven Probing

**CRITICAL**: Never present a generic menu of modernization options.  
Ask targeted questions based on SPECIFIC findings from the assessment:

**Examples of good probing questions:**

- "I found 12 critical CVEs — 8 in Apache Struts 1.3.10 (CVE-2017-5638, CVE-2018-11776). The framework itself is vulnerable. Do you want to upgrade Struts 2.5 or migrate entirely to Spring Boot?"

- "The app runs on Java 8 which is EOL. I found 23 deprecated API usages (javax.* packages removed in Java 17) across 14 files. Your target JDK version?"

- "I found 47 cloud blockers: 15 hardcoded file paths (`/opt/app/config/*`), 12 stateful sessions, 20 hardcoded URLs (`http://internal-svc:8080`). Are you targeting AWS deployment? Which compute target — EC2, ECS, Lambda?"

- "There are 3 high-complexity methods with cyclomatic complexity >50 that are also involved in 8 critical transactions. Want to refactor these as a priority?"

- "I found 156 methods with zero callers across 12 classes. These appear to be dead code. Want to remove them?"

---

### Step 5: Determine Modernization Pattern(s)

Based on user answers, identify ONE or more patterns:

**Technology Upgrade:**
- Language Version Upgrade (e.g., Java 8 → 17)
- Framework Version Upgrade (e.g., Spring Boot 2 → 3)
- Framework Migration (e.g., Struts → Spring Boot)

**Security Remediation:**
- CVE Remediation (vulnerable dependency upgrades, code-level fixes)
- Structural Flaw Fixes (SQL injection, XSS, resource leaks, error handling)

**Code Refactoring:**
- Dead Code Removal
- Complexity Reduction
- Coupling Fixes
- Idiom Modernisation

**Cloud Readiness:**
- Cloud Blocker Resolution
- State Externalization (local files→S3, sessions→Redis)
- Containerization (Dockerfile, manifests, health checks)

If multiple patterns apply, treat as **Combined Multi-Pattern** modernization.

---

### Step 6: Gather Pattern-Specific Intelligence

After pattern selection, drill deeper to get exact data for the transformation plan:

**For Technology Upgrades:**
- Get all objects using deprecated APIs: `object_details` (focus="intra", filter by deprecated type)
- Get exact file paths and line numbers: `quality_insight_violations` with `include_locations=True`
- Get dependency graph: `packages` with full version info
- Check cross-app consumers: `inter_applications_dependencies`

**For Security Remediation:**
- Get CVE violations with locations: `quality_insight_violations` (nature="cve", include_locations=True)
- Get structural flaw locations: `quality_insight_violations` (nature="structural-flaws", include_locations=True)
- Get code snippets: `object_details` (focus="code") for each violation object
- Check affected transactions: `transactions_using_object` for vulnerable objects

**For Code Refactoring:**
- Dead code: `objects` with zero-caller filter + `object_details` (focus="inward")
- Complexity: `objects` sorted by cyclomatic complexity (top 20)
- Coupling: `architectural_graph` (links) to identify high-coupling paths
- `transaction_details` (focus="complexity") for top 5 transactions

**For Cloud Readiness:**
- Cloud blockers with exact locations: `quality_insight_violations` (nature="cloud-detection-patterns", include_locations=True)
- Code snippets for each blocker: `object_details` (focus="code")
- Database tables: `application_database_explorer`
- Session/state management objects: `objects` (filter by type and name pattern)

---

### Step 7: Generate Transformation Plan

Produce a fully-structured transformation plan document:

```markdown
# Modernization Plan: [AppName]
**Pattern**: [Selected pattern(s)]
**Generated**: [Date]
**Based on CAST Imaging Analysis**

## Executive Summary
[2-3 sentences: what's being modernized, why, and expected outcome]

## Scope
- **Application**: [AppName]
- **Pattern(s)**: [list]
- **Files impacted**: [count]
- **Objects impacted**: [count]

## Current State (CAST Imaging Data)
[Specific findings that drove this plan - all backed by real data]

## Target State
[What the application will look like after modernization]

## Transformation Strategy

### Phase 1: [First priority]
**Rationale**: [why this first, based on findings]
**Changes**:
- File: `path/to/file.java` (lines X-Y)
  - Change: [specific transformation]
  - Reason: [CVE-XXXX / flaw type / deprecated API]

[... per file, per change ...]

### Phase 2: [Next priority]
[same structure]

## Risk Assessment
- **High Risk**: [specific items + mitigation]
- **Medium Risk**: [specific items]
- **Low Risk**: [specific items]

## Cross-Application Impact
[Only if inter_applications_dependencies found consumers]
### DO NOT MODIFY (shared interfaces):
- [List objects that other applications depend on]

## CAST Imaging Verification Checkpoints
After each phase, verify using CAST Imaging:
- Re-run `quality_insight_violations` to confirm fixes applied
- Check `inter_applications_dependencies` to confirm no new couplings
- Review `architectural_graph` to confirm structural improvements
- Validate `packages` to confirm dependency updates

## Estimated Effort
- Phase 1: [X days/hours]
- Phase 2: [Y days/hours]
- Total: [Z days]
```

**Rules for plan generation:**
- Every data point MUST come from CAST Imaging — no fabrication
- Every file path MUST be verified against source_files results
- Every count MUST match what was retrieved
- If data wasn't gathered for a section, omit it entirely
- If cross-app consumers found, MUST include DO NOT MODIFY section

---

### Step 8: Present Plan & Next Steps

Present the generated transformation plan and explain:

1. **Review** the plan carefully — especially the DO NOT MODIFY sections
2. **Edit** any sections that don't match your actual intent
3. **Prioritize** phases based on your project timeline
4. **Execute** changes using your preferred development workflow
5. **Verify** each phase using the CAST Imaging verification checkpoints

---

## Key Principles

1. **Data drives decisions** — Every recommendation backed by specific CAST Imaging findings
2. **Probing, not menus** — Ask targeted questions referencing actual data
3. **Specificity over generality** — "14 files using javax.servlet" not "deprecated APIs found"
4. **File paths are mandatory** — Transformation needs exact locations
5. **No fabrication** — Never invent data; if data is missing, say so and gather it
6. **All violations accounted for** — None may be skipped; group repeated patterns with counts
7. **Human oversight** — User reviews and approves plan before any code changes
8. **Cross-app awareness** — Always check inter-app dependencies before recommending changes
