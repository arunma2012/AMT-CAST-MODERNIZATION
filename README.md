# AMT-CAST-Modernization — Kiro Power

> AI-powered application modernization using CAST Imaging structural intelligence. Assess legacy applications, detect modernization patterns, and generate detailed transformation plans — all driven by real code data.

---

## What This Does

This [Kiro](https://kiro.dev) Power connects to your CAST Imaging instance and guides you through end-to-end modernization of legacy applications:

- **Deep Assessment** — architecture, quality posture, transactions, data flows, dependencies
- **Pattern Detection** — identifies what needs modernizing based on actual findings
- **Data-Driven Planning** — generates file-by-file transformation plans with exact line numbers
- **No Guessing** — every recommendation is backed by CAST Imaging structural analysis

### Modernization Categories

| Category | Examples |
|----------|---------|
| **Technology Upgrade** | Java 8→17, Spring Boot 2→3, Struts→Spring Boot |
| **Security Remediation** | SQL injection, XSS, CVE fixes, hard-coded credentials |
| **Code Refactoring** | Dead code removal, complexity reduction, coupling fixes |
| **Cloud Readiness** | Hardcoded config→env vars, local files→S3, containerization |

---

## Installation

### 1. Copy the folder to your Kiro powers directory

**Windows:**
```
%USERPROFILE%\.kiro\powers\cast-imaging\
```

**macOS / Linux:**
```
~/.kiro/powers/cast-imaging/
```

**Option A — Clone directly:**
```bash
# Windows
git clone https://github.com/YOUR_USERNAME/kiro-cast-modernization-power "%USERPROFILE%\.kiro\powers\cast-imaging"

# macOS / Linux
git clone https://github.com/YOUR_USERNAME/kiro-cast-modernization-power ~/.kiro/powers/cast-imaging
```

**Option B — Download ZIP:**
1. Click **Code → Download ZIP** on this page
2. Extract and rename the folder to `cast-imaging`
3. Move it to `~/.kiro/powers/cast-imaging/`

### 2. Restart Kiro or reload powers

Use the Kiro command palette: `Reload Powers`

### 3. Activate and connect

When you first use the power, Kiro will prompt you for:

| Field | Description | Required |
|-------|-------------|----------|
| **CAST Imaging URL** | Base URL of your instance (e.g. `https://imaging.example.com`) | ✅ Yes |
| **API Key** | Generate from your CAST Imaging profile → [How to generate](https://doc.castsoftware.com/imaging/administer/profile/#generating-an-api-key) | ✅ Yes |
| **Tenant** | Only needed for multi-tenant setups, leave empty otherwise | ❌ Optional |

Credentials are stored locally in your Kiro MCP config and never shared.

---

## Quick Start

Once installed, just type in Kiro chat:

```
Assess <YourAppName> for modernization opportunities
```

Kiro will run a full deep assessment and come back with specific, data-backed questions like:

> *"I found 3 confirmed SQL injection paths, 5 reflected XSS issues, and 89 methods leaking JDBC connections. Would you like to start with security remediation or reliability fixes first?"*

### More Example Queries

```
# Assessment
Show me all applications in CAST Imaging
What are the biggest technical debt issues in <YourAppName>?

# Security
Show me all SQL injection vulnerabilities in <YourAppName>
Find reflected XSS issues in <YourAppName>

# Cloud
Is <YourAppName> ready for AWS deployment?
What cloud blockers exist in <YourAppName>?

# Refactoring
Find dead code in <YourAppName>
What are the top 10 most complex methods in <YourAppName>?

# Technology
Can I upgrade <YourAppName> from .NET 4.8 to .NET 8?
```

---

## Requirements

- [Kiro IDE](https://kiro.dev) installed
- CAST Imaging instance **≥ 3.4.0-funcrel** (recommended ≥ 3.5.9-funcrel)
- Valid CAST Imaging API key with read permissions
- Network access to your CAST Imaging instance
- Applications already analyzed in CAST Imaging

---

## Folder Structure

```
cast-imaging/
├── power.json               # Power definition & MCP server config
├── POWER.md                 # Full capability documentation
├── ONBOARDING-FLOW.md       # Onboarding walkthrough & examples
├── inputs.json              # Credential placeholders (filled at install time)
├── README.md                # This file
└── steering/
    ├── getting-started.md   # Main modernization workflow (auto-loaded)
    ├── application-analysis.md    # Deep assessment guide
    └── modernisation-paths.md     # Per-pattern data & plan templates
```

---

## Security Note

`inputs.json` in this repo contains only empty placeholders — no real credentials. Your actual credentials are stored locally in your Kiro MCP config (`~/.kiro/settings/mcp.json`) and are never committed to any repository.

---

## Documentation

- [CAST Imaging MCP Server Docs](https://doc.castsoftware.com/imaging/mcp-server/imaging/)
- [CAST Imaging API Reference](https://doc.castsoftware.com/imaging/imaging-api/)
- [Kiro Powers Documentation](https://kiro.dev/docs/powers)

---

## Author

**AMT** — Built with [Kiro](https://kiro.dev) + [CAST Imaging](https://www.castsoftware.com/imaging)

