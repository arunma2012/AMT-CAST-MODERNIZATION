---
inclusion: manual
---

# Modernization Paths Guide

Detailed data collection requirements and transformation plan structure for each modernization pattern.

---

## Pattern 1: Language Version Upgrade

### Triggers
- Language runtime is EOL (Java 8/11, Python 3.7/3.8, Node.js 14/16, .NET 4.x/5)
- Deprecated API usages detected by advisors
- Security vulnerabilities in the runtime itself

### Data to Collect

```
# Get all deprecated API usages
quality_insight_violations(application, nature="iso-5055", include_locations=True)
advisors(application, focus="violations", advisor_id=<lang-upgrade-advisor>, rule_id=<rule>)

# Get packages with EOL versions
packages(application)

# Get affected objects
object_details(application, filters="<deprecated-type>", focus="code")
object_details(application, filters="<deprecated-type>", focus="inward")  # callers

# Check cross-app impact
inter_applications_dependencies(application)
```

### Plan Structure

```markdown
## Language Version Upgrade: [Current] → [Target]

### Deprecated API Usages ([count] occurrences across [files] files)
| File | Line | Current API | Replacement |
|------|------|-------------|-------------|
| path/to/File.java | 42 | javax.xml.bind.* | jakarta.xml.bind.* |
...

### Dependency Updates Required
| Library | Current | Target | Reason |
|---------|---------|--------|--------|
| spring-core | 4.3.30 | 5.3.x | Java 17 compatibility |
...

### Build Configuration Changes
- Update Java compiler source/target: 8 → 17
- Update Maven/Gradle wrapper version
- Update CI/CD pipeline JDK version

### Verification
- Re-run `quality_insight_violations` for iso-5055 to confirm deprecated APIs removed
- Run `packages` to confirm version updates
```

---

## Pattern 2: Framework Version Upgrade

### Triggers
- Framework version is EOL or has known CVEs
- Migration advisor rules triggered
- Breaking changes in newer version affect current usage

### Data to Collect

```
# Get framework-specific violations
advisors(application, focus="violations", advisor_id=<framework-advisor>, rule_id=<rule>)
advisor_occurrences(application, id=<rule_id>)

# Get all objects using old framework APIs
objects(application, filters="type:contains:<FrameworkClass>")
object_details(application, filters="name:contains:<deprecated-annotation>", focus="code")

# Get transaction impact
transactions(application)
transaction_details(application, transaction_id=<id>, focus="nodes")

# Package versions
packages(application)
```

### Plan Structure

```markdown
## Framework Version Upgrade: [Framework] [Current] → [Target]

### Breaking Changes Impact ([count] objects affected)
| Change | Affected Objects | Files |
|--------|-----------------|-------|
| @RequestMapping split | 23 methods | 8 controllers |
...

### Configuration Migration
- application.properties changes: [list]
- Bean definition changes: [list]
- Security config changes: [list]

### Transaction Impact ([count] transactions affected)
| Transaction | Impacted Objects | Risk |
|-------------|-----------------|------|
| /api/checkout | 12 objects | HIGH |
...

### Verification
- Re-run `transactions` to confirm all endpoints still registered
- Check `quality_insight_violations` for new framework-related flaws
```

---

## Pattern 3: Framework Migration

### Triggers
- Framework is fundamentally deprecated (Struts 1, EJB 2, JSF 1, jQuery spaghetti)
- Critical CVEs with no patch in current framework version
- Migration to microservices or modern architecture

### Data to Collect

```
# Get full architecture map
architectural_graph(application, mode="nodes", level="component")
architectural_graph(application, mode="links", level="component")

# Get all framework-specific objects
objects(application, filters="type:contains:<OldFramework>")
object_profiles(application)

# Get transactions (these map to new controllers/endpoints)
transactions(application)
transaction_details(application, transaction_id=<id>, focus="graph")

# Get data flows (these map to new service layer)
data_graphs(application)
data_graph_details(application, data_graph_id=<id>, focus="graph")

# Get complete dependency tree
packages(application)
inter_applications_dependencies(application)
```

### Plan Structure

```markdown
## Framework Migration: [Source] → [Target]

### Current Architecture ([framework]-based)
[Based on architectural_graph findings]

### Target Architecture ([new-framework]-based)
[Proposed new structure based on existing transactions/data flows]

### Migration Mapping ([count] components)
| Current Component | Type | Target Component | Notes |
|------------------|------|-----------------|-------|
| com.app.action.* | Struts Action | @RestController | Direct mapping |
| struts-config.xml | Config | @SpringBootApplication | Auto-config |
...

### Transaction → Controller Mapping ([count] endpoints)
| Transaction | Current Class | New Controller | Method |
|-------------|--------------|---------------|--------|
| POST /checkout | CheckoutAction | CheckoutController | checkout() |
...

### Data Flow → Service Mapping ([count] data graphs)
| Data Graph | Current DAO | New Service | Repository |
|-----------|-------------|-------------|------------|
| ORDERS | OrderDAO | OrderService | OrderRepository |
...

### DO NOT MODIFY (cross-app interfaces)
[Only if inter_applications_dependencies found consumers]
- [list shared interfaces/contracts]

### Verification
- Re-run `transactions` to confirm same endpoint count
- Check `data_graphs` to confirm same data flows
- Run `architectural_graph` to confirm new component structure
```

---

## Pattern 4: CVE Remediation

### Triggers
- CVE quality insights found (especially CRITICAL/HIGH)
- Vulnerable dependency versions in packages list

### Data to Collect

```
# Get all CVEs with severity
quality_insights(application, nature="cve")
quality_insight_violations(application, nature="cve")

# For each CVE, get affected objects with locations
quality_insight_violations(application, nature="cve", id=<cve-id>, include_locations=True)

# Get code snippets for code-level CVEs (not just dependency CVEs)
object_details(application, filters="id:eq:<object-id>", focus="code")

# Get transactions that use vulnerable objects
transactions_using_object(application, filters="id:eq:<object-id>")

# Get all packages with versions
packages(application)
package_interactions(application, component=<library>, version=<version>)
```

### Plan Structure

```markdown
## CVE Remediation Plan

### Critical CVEs ([count])
| CVE ID | Library | Current Version | Fix Version | CVSS | Affected Objects |
|--------|---------|----------------|-------------|------|-----------------|
| CVE-2021-44228 | log4j-core | 2.14.1 | 2.17.1 | 10.0 | 47 |
...

### High CVEs ([count])
[same structure]

### Dependency Upgrade Plan
| Library | Current | Target | Breaking Changes |
|---------|---------|--------|-----------------|
| log4j-core | 2.14.1 | 2.17.1 | None |
...

### Code-Level Fixes Required ([count] objects)
[For CVEs requiring code changes, not just dependency upgrades]
| File | Line | Vulnerability | Fix |
|------|------|--------------|-----|
| src/UserInput.java | 142 | CVE-XXXX (input not sanitized) | Add input validation |
...

### Transaction Impact
[Transactions using vulnerable objects - for regression testing priority]
| Transaction | Vulnerable Objects | Risk |
|-------------|------------------|------|
| POST /login | 3 | CRITICAL |
...

### Verification
- Re-run `quality_insight_violations(nature="cve")` to confirm count drops to 0
- Run `packages` to confirm new versions
```

---

## Pattern 5: Structural Flaw Fixes

### Triggers
- Structural flaw quality insights found
- ISO-5055 violations in security characteristics
- CWE violations (SQL injection, XSS, resource leaks, etc.)

### Data to Collect

```
# Get all structural flaws
quality_insights(application, nature="structural-flaws")
quality_insight_violations(application, nature="structural-flaws")

# Per flaw type, get locations
quality_insight_violations(application, nature="structural-flaws", id=<flaw-id>, include_locations=True)

# Get code for each violation
object_details(application, filters="id:eq:<id>", focus="code")
object_details(application, filters="id:eq:<id>", focus="inward")  # callers for context

# Get ISO-5055 security characteristic
application_iso_5055_explorer(application, characteristic_id="ISO-5055-Security")
```

### Plan Structure

```markdown
## Structural Flaw Remediation Plan

### SQL Injection (CWE-89) — [count] occurrences
| File | Line | Method | Fix Pattern |
|------|------|--------|-------------|
| UserDAO.java | 87 | findUser() | Parameterized query |
...

### Cross-Site Scripting (CWE-79) — [count] occurrences
[same structure]

### Resource Leaks (CWE-404) — [count] occurrences
[same structure]

### Fix Patterns Reference
- SQL Injection: Replace string concatenation with PreparedStatement / parameterized queries
- XSS: Add output encoding (OWASP Encoder), validate input
- Resource Leak: Add try-with-resources, ensure close() in finally block
- Error Handling: Add specific exception handlers, avoid empty catch blocks

### Verification
- Re-run `quality_insight_violations(nature="structural-flaws")` — count should reach 0
- Re-run `application_iso_5055_explorer(characteristic_id="ISO-5055-Security")`
```

---

## Pattern 6: Dead Code Removal

### Triggers
- Significant number of uncalled methods/classes
- Advisor rules for dead code triggered
- High object count relative to transaction coverage

### Data to Collect

```
# Find objects with no inward calls
object_details(application, filters="type:contains:Method", focus="inward")
# Look for objects with 0 callers

# Cross-check with transactions
transactions_using_object(application, filters="id:eq:<object-id>")

# Get full object context before marking dead
object_details(application, filters="id:eq:<id>", focus="intra")
object_details(application, filters="id:eq:<id>", focus="code")

# Check for reflection/dynamic invocation patterns
source_file_details(application, file_path=<path>, nature="inventory")
```

### Plan Structure

```markdown
## Dead Code Removal Plan

### Dead Methods ([count] methods across [files] files)
| Class | Method | File | Line | Reason Dead |
|-------|--------|------|------|-------------|
| UserHelper | formatLegacyDate() | UserHelper.java | 234 | 0 callers, 0 transactions |
...

### Dead Classes ([count] classes)
[same structure]

### Caution — Verify Before Removing
Objects that appear dead but need manual verification:
- Reflection-invoked methods (check for Class.forName, Method.invoke patterns)
- Serialization callbacks (readObject, writeObject)
- Framework callbacks (@EventListener, @Scheduled)
- JNI methods

### Removal Order
Remove leaf nodes first (methods with no callees), then classes.
[List in dependency order]

### Verification
- Re-run `object_profiles` — object count should decrease
- Confirm `transactions` count unchanged
```

---

## Pattern 7: Complexity Reduction

### Triggers
- Methods with cyclomatic complexity > 15-20
- High complexity concentration in critical transactions
- Maintainability concerns from ISO-5055

### Data to Collect

```
# Get most complex objects
objects(application, filters="type:contains:Method")  # sorted by complexity descending

# Get top complex objects' details
object_details(application, filters="id:eq:<id>", focus="code")
object_details(application, filters="id:eq:<id>", focus="inward")
object_details(application, filters="id:eq:<id>", focus="outward")

# Check which transactions they belong to
transactions_using_object(application, filters="id:eq:<id>")

# Get complexity-focused transaction view
transaction_details(application, transaction_id=<id>, focus="complexity")
transaction_details(application, transaction_id=<id>, focus="complexity_graph")
```

### Plan Structure

```markdown
## Complexity Reduction Plan

### Top Complexity Hotspots
| Method | Class | File | Cyclomatic | Transactions | Priority |
|--------|-------|------|-----------|--------------|----------|
| processOrder() | OrderService | OrderService.java | 67 | checkout, order-update | CRITICAL |
...

### Refactoring Strategies
| Method | Current Complexity | Strategy | Target Complexity |
|--------|------------------|----------|------------------|
| processOrder() | 67 | Extract sub-methods: validateOrder(), applyDiscount(), calculateTax() | <15 each |
...

### Verification
- Re-run `objects` sorted by complexity — hotspot methods should show lower complexity
- Run `transaction_details(focus="complexity")` — complexity scores should improve
```

---

## Pattern 8: Cloud Readiness

### Triggers
- Cloud blocker quality insights found
- Target: AWS ECS/EKS/Lambda/Fargate deployment
- Stateful sessions incompatible with auto-scaling

### Data to Collect

```
# Get all cloud blockers with locations
quality_insights(application, nature="cloud-detection-patterns")
quality_insight_violations(application, nature="cloud-detection-patterns")
quality_insight_violations(application, nature="cloud-detection-patterns", id=<id>, include_locations=True)

# Get code for each blocker type
object_details(application, filters="id:eq:<id>", focus="code")

# Get database schema (for state externalization planning)
application_database_explorer(application)

# Get all hardcoded config objects
objects(application, filters="name:contains:Config")
object_details(application, filters="name:contains:Config", focus="code")

# Check existing containerization
source_files(application, file_path="Dockerfile")
source_files(application, file_path="docker-compose")
```

### Plan Structure

```markdown
## Cloud Readiness Plan

### Target: [AWS ECS/EKS/Lambda/Fargate + region]

### Cloud Blockers ([count] total)

#### Hardcoded Configurations ([count])
| File | Line | Type | Current Value | Cloud Solution |
|------|------|------|--------------|----------------|
| AppConfig.java | 45 | File path | /opt/app/uploads | S3 bucket via env var |
| DBConfig.java | 12 | DB URL | jdbc:oracle://10.0.1.5 | RDS via AWS Secrets Manager |
...

#### Stateful Sessions ([count])
| File | Line | Session Type | Cloud Solution |
|------|------|-------------|----------------|
| SessionManager.java | 78 | HttpSession | AWS ElastiCache (Redis) |
...

#### Local File System Usage ([count])
| File | Line | Usage | Cloud Solution |
|------|------|-------|----------------|
| FileUploadService.java | 123 | File.createTempFile() | S3 multipart upload |
...

### State Externalization Plan
| Current | Cloud Target | AWS Service |
|---------|-------------|-------------|
| HttpSession | Distributed cache | ElastiCache Redis |
| Local file uploads | Object storage | S3 + pre-signed URLs |
| Scheduled jobs | Managed scheduler | ECS Scheduled Tasks / Lambda |

### Containerization
```dockerfile
# Generated Dockerfile structure (to be customized)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/*.jar app.jar
ENV JAVA_OPTS=""
HEALTHCHECK --interval=30s CMD curl -f http://localhost:8080/health || exit 1
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

### Environment Variables Required
| Variable | Description | Source |
|----------|-------------|--------|
| DB_URL | Database connection | AWS Secrets Manager |
| S3_BUCKET | Upload bucket name | ECS Task Definition |
...

### Verification
- Re-run `quality_insight_violations(nature="cloud-detection-patterns")` — count should reach 0
- Check `objects` for remaining hardcoded values
- Confirm Dockerfile exists via `source_files`
```
