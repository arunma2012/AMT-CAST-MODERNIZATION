# AMT-CAST-Modernization Power

Transform legacy applications into modern, cloud-ready systems using AI-powered analysis and automated transformation planning.

## Overview

This power delivers end-to-end application modernization through intelligent assessment and transformation planning. It analyzes your application using CAST Imaging's structural intelligence and guides you through:

- **Technology Upgrades** - Language/framework version upgrades and migrations
- **Security Remediation** - CVE fixes and structural flaw resolution
- **Code Refactoring** - Dead code removal, complexity reduction, coupling fixes
- **Cloud Readiness** - Cloud blocker resolution, state externalization, containerization

## Key Capabilities

### 1. Automated Assessment

Deep structural analysis of your application including:
- Architecture mapping (layers, components, dependencies)
- Quality posture (CVEs, structural flaws, ISO-5055 violations)
- Technology stack inventory
- Transaction and data flow complexity
- Database schema analysis
- External dependency audit

### 2. Pattern Detection

Identifies modernization opportunities across 4 primary categories:

| Category | Sub-Patterns | Examples |
|----------|-------------|----------|
| **Technology Upgrade** | Language Version, Framework Version, Framework Migration | Java 8→17, Spring Boot 2→3, Struts→Spring Boot |
| **Security Remediation** | CVE Remediation, Structural Flaw Fixes | Vulnerable dependencies, SQL injection, XSS |
| **Code Refactoring** | Dead Code Removal, Complexity Reduction, Coupling Fixes | Unused methods, extract methods, dependency inversion |
| **Cloud Readiness** | Cloud Blocker Resolution, State Externalization, Containerization | Hardcoded configs→env vars, local files→S3 |

### 3. Data-Driven Recommendations

Instead of generic menus, asks targeted questions based on actual findings:
- "I found 12 critical CVEs, 8 in Apache Struts 1.3.10. Upgrade Struts or migrate to Spring Boot?"
- "47 cloud blockers found: 15 hardcoded file paths, 12 stateful sessions, 20 hardcoded URLs. Target AWS?"
- "Java 8 is EOL. The app uses 23 deprecated APIs removed in Java 17. Target JDK version?"

### 4. Transformation Planning

Generates detailed modernization plans with:
- Exact file paths and line numbers for every change
- Modernization strategy with phased approach
- Risk assessment and impact analysis
- Validation checkpoints using CAST Imaging verification
- Cross-application dependency warnings

## Modernization Workflow

### Step 1: Connect & Verify
```
Connect to CAST Imaging and verify access
```

### Step 2: Select Application
```
Show me all applications
Select: MyLegacyApp for modernization assessment
```

### Step 3: Deep Assessment
```
Analyze MyLegacyApp for modernization opportunities
```

The AI will gather:
- Application statistics and architecture
- Quality insights (CVEs, flaws, cloud blockers)
- Transaction complexity analysis
- Dependency mapping
- Database schema
- Advisor findings (migration rules)

### Step 4: Pattern Identification
```
Based on findings, the AI will ask targeted questions like:
"I found 15 critical CVEs in your dependencies and Java 8 EOL issues. 
 Would you like to:
 1. Upgrade to Java 17 and update dependencies
 2. Focus on CVE remediation first
 3. Both simultaneously"
```

### Step 5: Transformation Plan Generation
```
The AI generates a detailed plan including:
- Modernization strategy document
- File-by-file transformation guidance
- CAST Imaging verification checkpoints
- Risk assessment
- Estimated effort
```

## Example Queries

**Assessment:**
```
Assess <YourAppName> for modernization opportunities
What are the biggest technical debt issues in <YourAppName>?
Show me all security vulnerabilities in <YourAppName>
```

**Technology Upgrade:**
```
Can I upgrade <YourAppName> from .NET 4.8 to .NET 8?
What's involved in migrating <YourAppName> from Java EE to Spring Boot?
List all deprecated APIs in <YourAppName> that need updating
```

**Security:**
```
Show me all critical CVEs in <YourAppName>
What structural flaws exist in <YourAppName>?
Find all SQL injection vulnerabilities in <YourAppName>
```

**Cloud Readiness:**
```
Is <YourAppName> ready for AWS deployment?
What cloud blockers exist in <YourAppName>?
Show me all hardcoded configurations in <YourAppName>
```

**Refactoring:**
```
Find dead code in <YourAppName>
What are the top 10 most complex methods in <YourAppName>?
Show me high-coupling components in <YourAppName>
```

## Supported Modernization Patterns

### Technology Upgrade
- **Language Version Upgrade**: Java 8→17, Python 3.8→3.12, Node.js 16→22
- **Framework Version Upgrade**: Spring Boot 2→3, Angular 14→18, Django 3→5
- **Framework Migration**: Struts→Spring Boot, jQuery→React, Express→Fastify

### Security Remediation
- **CVE Remediation**: Vulnerable dependency upgrades, code-level vulnerability fixes
- **Structural Flaw Fixes**: CWE violations, SQL injection, XSS, resource leaks, error handling

### Code Refactoring
- **Dead Code Removal**: Unused methods, classes, stored procedures
- **Complexity Reduction**: Extract methods, decompose conditionals, simplify hotspots
- **Coupling Fixes**: Reduce inter-component dependencies, dependency inversion
- **Idiom Modernisation**: Legacy patterns → modern language/framework idioms

### Cloud Readiness
- **Cloud Blocker Resolution**: Hardcoded configs, platform-specific APIs, stateful sessions
- **State Externalization**: Local files→S3, sessions→Redis/DynamoDB, cache→ElastiCache
- **Containerization**: Dockerfile, deployment manifests, health checks, env config

## Key Principles

1. **Data Drives Decisions** - Every recommendation backed by CAST Imaging findings
2. **Specificity Over Generality** - "14 files using javax.servlet" not "deprecated APIs found"
3. **File Paths Mandatory** - Exact locations for every transformation
4. **No Fabrication** - All data points from CAST Imaging structural analysis
5. **Comprehensive Coverage** - All violations accounted for, none skipped
6. **Human Oversight** - Review and approve plans before execution

## Setup

When you first activate this power, you'll be prompted for:

1. **CAST Imaging URL** (required)
   - Example: `https://presales-in.castsoftware.com`
   - The base URL of your CAST Imaging instance

2. **API Key** (required)
   - Generate from your CAST Imaging profile
   - See: [Generating an API key](https://doc.castsoftware.com/imaging/administer/profile/#generating-an-api-key)

3. **Tenant/Domain** (optional)
   - Only needed if you work with multiple tenants
   - Leave empty for single-tenant setups

## Requirements

- CAST Imaging ≥ 3.4.0-funcrel (recommended ≥ 3.5.9-funcrel)
- Valid API key with appropriate permissions
- Network access to your CAST Imaging instance
- Applications already analyzed in CAST Imaging

## Best Practices

- **Start with assessment** - Always run full assessment before choosing patterns
- **Be specific** - Use exact application names
- **Review thoroughly** - Always review generated plans before execution
- **Leverage advisors** - Check migration/modernization advisors for specific guidance
- **Consider dependencies** - Check cross-application impacts

## Learn More

- [CAST Imaging MCP Documentation](https://doc.castsoftware.com/imaging/mcp-server/imaging/)
- [CAST Imaging API Reference](https://doc.castsoftware.com/imaging/imaging-api/)
- [Available Toolsets Guide](https://doc.castsoftware.com/imaging/mcp-server/imaging/windows/#available-toolsets)

## Recommended AI Models

Based on modernization complexity:

- **Claude Sonnet 4.5/4.6** - Best for complex multi-pattern modernization
- **GPT-5/5.1/5.2** - Good for standard modernization workflows
- **Claude Haiku 4.5** - Fast assessment for simple patterns

---

**Note**: This power focuses on assessment and planning. Actual code transformation can be executed separately using transformation tools or manual implementation following the generated plan.


