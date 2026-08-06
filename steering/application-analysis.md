---
inclusion: manual
---

# Application Analysis Guide

Detailed guidance for performing deep application assessment using CAST Imaging tools.

## Assessment Strategy

Always perform assessment in parallel waves to minimize time. Group independent calls together.

---

## Wave 1: Foundation (run in parallel)

```
stats(application)
architectural_graph(application, mode="nodes", level="layer")
architectural_graph(application, mode="nodes", level="component")
object_profiles(application)
packages(application)
inter_applications_dependencies(application)
application_database_explorer(application)
```

## Wave 2: Quality & Flows (run in parallel)

```
quality_insights(application, nature="cve")
quality_insights(application, nature="structural-flaws")
quality_insights(application, nature="iso-5055")
quality_insights(application, nature="cloud-detection-patterns")
quality_insights(application, nature="green-detection-patterns")
transactions(application)
data_graphs(application)
advisors(application, focus="list")
```

## Wave 3: Drill Down

```
architectural_graph(application, mode="links", level="component")
architectural_graph(application, mode="nodes", level="sub-component")
transaction_profiles(application)
data_graph_profiles(application)
application_iso_5055_explorer(application)
```

For each advisor found in Wave 2:
```
advisors(application, focus="rules", advisor_id=<id>)
```

## Wave 4: Violation Details

For each quality insight found, get violations (without locations first):
```
quality_insight_violations(application, nature="cve")
quality_insight_violations(application, nature="structural-flaws")
quality_insight_violations(application, nature="cloud-detection-patterns")
```

Then for top violations (by severity/count), get locations:
```
quality_insight_violations(application, nature="cve", id=<id>, include_locations=True)
quality_insight_violations(application, nature="structural-flaws", id=<id>, include_locations=True)
```

## Wave 5: Code Inspection

For top 5 transactions:
```
transaction_details(application, transaction_id=<id>, focus="type_graph")
transaction_details(application, transaction_id=<id>, focus="complexity")
```

For representative violation objects (up to 5 per category):
```
object_details(application, filters="id:eq:<id>", focus="code")
object_details(application, filters="id:eq:<id>", focus="inward")
object_details(application, filters="id:eq:<id>", focus="outward")
```

---

## Interpreting Results

### Technology Stack Detection

From `stats` response look for:
- `technologies` array — lists all detected languages and frameworks
- `elementTypes` — breakdown by object type (Java Class, Python Function, etc.)
- `size` — lines of code, file count, object count

From `packages` look for:
- Library names and versions — flag EOL/vulnerable versions
- High usage libraries (interaction count) — prioritize for upgrades

### Architecture Analysis

From `architectural_graph` nodes at component level:
- Count components per layer — many components in one layer = potential refactoring
- Look for components named after legacy tech (Struts, EJB, JSF, etc.)

From `architectural_graph` links at component level:
- High link count between components = high coupling
- Bidirectional links = circular dependency concern

### Quality Posture

CVE severity mapping:
- `CRITICAL` (CVSS 9.0-10.0) — immediate action required
- `HIGH` (CVSS 7.0-8.9) — high priority
- `MEDIUM` (CVSS 4.0-6.9) — plan to fix
- `LOW` (CVSS 0.1-3.9) — track

Structural flaws to prioritize:
- SQL Injection (CWE-89) — critical security
- Cross-Site Scripting (CWE-79) — critical security
- Resource leaks (CWE-404) — stability
- Null pointer dereference (CWE-476) — reliability
- Error handling gaps — reliability

Cloud blockers to flag:
- Hardcoded IP/URLs — blocks cloud deployment
- Stateful sessions — blocks horizontal scaling
- Local file system usage — blocks containerization
- Platform-specific APIs — blocks portability

### Advisor Intelligence

Advisors provide migration-specific rules. Always check:
- Rule name — describes the specific anti-pattern
- Violation count — scope of the issue
- `advisor_occurrences(application, id=<rule_id>)` — exact object locations

---

## Red Flags That Drive Modernization

| Finding | Modernization Pattern |
|---------|----------------------|
| Java < 11 | Language Version Upgrade |
| .NET < 6 | Language Version Upgrade |
| Node.js < 18 LTS | Language Version Upgrade |
| Spring Boot < 3 | Framework Version Upgrade |
| Angular < 15 | Framework Version Upgrade |
| Struts 1.x/2.x (vulnerable) | Framework Migration |
| CVEs in dependencies | CVE Remediation |
| SQL Injection / XSS flaws | Structural Flaw Fixes |
| >10 cloud blockers | Cloud Blocker Resolution |
| Stateful sessions | State Externalization |
| No Dockerfile | Containerization |
| Dead code > 10% | Dead Code Removal |
| Methods with cyclomatic > 20 | Complexity Reduction |
| High inter-component coupling | Coupling Fixes |

---

## Sizing the Work

Use these rules of thumb when estimating:

- **Per CVE fix**: 2-4 hours (dependency upgrade) or 1-3 days (code change)
- **Per structural flaw**: 1-4 hours depending on type
- **Per cloud blocker**: 2-8 hours depending on type
- **Dead code class removal**: 30 min - 2 hours (including regression check)
- **Complex method refactor**: 2-8 hours
- **Language version upgrade**: 2-10 days depending on deprecated API count
- **Framework migration**: 5-30 days depending on scope
