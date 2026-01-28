# AI-Ready Code: Enterprise Architecture Guide

## Governance, Standards, and Cross-Organization Adoption

---

# The Enterprise Challenge

Your organization has:
- **Hundreds** of repositories
- **Dozens** of teams with different tech stacks
- **Compliance** requirements (SOC2, HIPAA, PCI-DSS)
- **AI tools** being adopted unevenly

**How do you enable AI agent productivity while maintaining governance?**

---

# The Governance Hierarchy

```
ENTERPRISE
  Security Configurations • Global Policies • Compliance Gates
  "Non-negotiable guardrails that protect the business"
         ▼
ORGANIZATION
  Rulesets • Security Configs • Default Settings
  "Team-specific standards and workflows"
         ▼
REPOSITORY
  Branch Rules • Workflow Config • Tool Selection
  "Project-specific implementation choices"
         ▼
ENGINEER
  Local Tools • IDE Settings • Personal Workflow
  "Individual productivity and preferences"
```

**Key Principle: Settings can only be ADDED as you go down, never removed.**

---

# What Enterprise Must Enforce

These are **non-negotiable** — applied to every repository, no exceptions.

| Setting | Why | Configuration |
|---------|-----|---------------|
| **Secret Scanning** | Credential leaks are enterprise-wide incidents | Enforce globally |
| **Push Protection** | Block secrets before they reach VCS | Enforce, limited bypass |
| **Dependabot Alerts** | Known CVEs must be visible | Enable all repos |
| **Audit Logging** | Compliance and incident forensics | Enterprise streaming |
| **License Enforcement** | Cost control for GHAS | Enterprise-managed |

### GitHub Configuration

```
Enterprise → Settings → Code Security → Configurations
  ├── Apply "GitHub-recommended" as baseline
  ├── Enforce: Secret scanning       ✓
  ├── Enforce: Push protection       ✓
  └── Enforce: Dependabot alerts     ✓
```

---

# What Organizations Should Enforce

These provide **team-level consistency** — different orgs may have different settings.

| Setting | Purpose | Enforcement |
|---------|---------|-------------|
| **CodeQL Analysis** | Security scanning per language | Required in CI |
| **Dependency Review** | Block vulnerable deps in PRs | Required check |
| **Branch Protection** | Protect main/release branches | Org ruleset |
| **Required Status Checks** | CI must pass before merge | Org ruleset |
| **CODEOWNERS** | Right people review right code | Required file |
| **Minimum Reviewers** | At least 1 human approval | Org ruleset |

---

# Organization Rulesets

Rulesets cascade across all repos in an org. Up to 75 per org.

### Production Branch Protection (Template)

```yaml
name: Protect Production Branches
target: branches
enforcement: active
conditions:
  ref_name:
    include:
      - "~DEFAULT_BRANCH"
      - "refs/heads/release/*"
rules:
  - type: pull_request
    parameters:
      required_approving_review_count: 1
      dismiss_stale_reviews_on_push: true
      require_code_owner_review: true
  - type: required_status_checks
    parameters:
      required_checks:
        - context: "CI / build"
        - context: "CodeQL"
        - context: "Dependency Review"
  - type: non_fast_forward
bypass_actors:
  - actor_type: Team
    actor_id: "release-automation"
```

---

# Security Configuration Cascade

```
ENTERPRISE CONFIG
┌─────────────────────────────────────────────────────┐
│ Secret Scanning: ENFORCED                           │
│ Push Protection: ENFORCED                           │
│ Dependabot Alerts: ENFORCED                         │
│ CodeQL: ENABLED (not enforced)                      │
└─────────────────────────────────────────────────────┘
                    ▼ Inherits + Can Add
ORGANIZATION CONFIG
┌─────────────────────────────────────────────────────┐
│ + Dependency Review: ENFORCED                       │
│ + Required Status Checks: CI, CodeQL                │
│ + Branch Protection: main, release/*                │
│ CodeQL: ENFORCED (stricter than enterprise)          │
└─────────────────────────────────────────────────────┘
                    ▼ Inherits + Can Add
REPOSITORY CONFIG
┌─────────────────────────────────────────────────────┐
│ + Additional Required Checks: e2e-tests             │
│ + Custom CodeQL Queries: sql-injection.ql           │
│ + Review Count: 2 (above org minimum of 1)          │
│ Cannot disable: Secret Scanning, Push Protection    │
└─────────────────────────────────────────────────────┘
```

---

# The Tiered Organization Pattern

For enterprises with diverse needs:

| Org Tier | Security Level | Branch Rules | AI Agent Level |
|----------|---------------|--------------|:--------------:|
| **Production** | Strict | 2 reviewers, all checks | L3+ required |
| **Platform** | Very Strict | 2 reviewers, DAST, pen test | L4+ required |
| **Internal Tools** | Standard | 1 reviewer, CI checks | L2+ acceptable |
| **Experimental** | Minimal | No restrictions | L1 acceptable |
| **Open Source** | Standard + community | 1 reviewer, CLA | L3+ recommended |

---

# AI Agent Security Governance

New governance concerns with AI agents:

| Concern | Governance Control | Implementation |
|---------|-------------------|----------------|
| **Agent access scope** | Limit what agents can modify | MCP tool restrictions |
| **Agent credentials** | Secure token management | Vault/Secret Manager |
| **Agent audit trail** | Track all agent actions | Agent session logging |
| **Agent cost control** | Limit token/API spend | Budget alerts per org |
| **Agent data access** | PII and sensitive data | Scoped permissions |
| **Agent PR labeling** | Identify agent-generated code | Required labels |

---

# The AI Readiness Maturity Model at Scale

### Assessment Dimensions

```
SINGLE-AGENT READINESS         MULTI-AGENT READINESS
(81 criteria)                  (36 criteria)
████████████████░░░░ 78%       ████████░░░░░░░░░░░░ 42%

SDLC COVERAGE                  OVERALL MATURITY
(6 phases)                     (Combined)
████████████░░░░░░░░ 67%       ████████████████░░░░ 72%
[Plan][Code][Test][    ]       Level: L3 (Standardized)
```

### Organization Score

```
Org Level = floor(average of all repository levels)
Key Metric = % of active repos at L3+
Target: 80% of active repos at L3+ within 6 months
```

---

# Cross-Organization Standards

### Standard Templates Repository

Create a `github-templates` repo with:

```
github-templates/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── tech_debt.md
│   ├── pull_request_template.md
│   └── workflows/
│       ├── ci.yml
│       ├── security.yml
│       └── agent-review.yml
├── AGENTS.md.template
├── CONTRIBUTING.md.template
├── ONBOARDING.md.template
├── CORE-PRINCIPLES.md.template
├── .pre-commit-config.yaml.template
├── .editorconfig
└── README.md
```

---

# GitHub MCP Server Integration

The built-in GitHub MCP server in VS Code 1.107 needs governance:

| Setting | Recommended | Why |
|---------|-------------|-----|
| Tool restrictions | Read-only for most repos | Prevent accidental mutations |
| Scoped access | Per-org permissions | Principle of least privilege |
| Custom MCP servers | Approved list only | Control tool ecosystem |
| Agent authentication | Short-lived tokens | Limit blast radius |

### MCP Configuration Pattern

```json
{
  "github-mcp": {
    "toolsets": ["read-only"],
    "scope": "organization",
    "repos": ["org/*"],
    "deny": ["org/secrets-*", "org/infra-*"]
  }
}
```

---

# SDLC Agent Coverage

Ensure agents participate across the entire development lifecycle:

| Phase | Agent Integration | Governance |
|-------|-------------------|------------|
| **Planning** | Issue triage bots, task decomposition | Templates required |
| **Coding** | Copilot, Claude, background agents | AGENTS.md required |
| **Testing** | Test generation, mutation testing | Coverage thresholds |
| **Review** | Automated PR review agents | Human approval still required |
| **Deploy** | Release agents, canary deploys | Deployment runbooks |
| **Monitor** | Incident triage, alert response | Runbook automation |

---

# Compliance Considerations

### AI Agent Audit Trail

```
REQUIRED FOR SOC2/HIPAA:
  ✓ All agent actions logged
  ✓ Agent identity in commit messages
  ✓ PR labels identify agent-generated code
  ✓ Human approval required for production changes
  ✓ Agent access scoped per data classification
  ✓ Token rotation on defined schedule
```

### Agent Commit Convention

```
[agent] feat: Add user notification endpoint

Generated by: claude-code-v1.107
Session: abc123
Human reviewer: @engineer
Approved: 2025-01-28

Co-Authored-By: Claude <noreply@anthropic.com>
```

---

# Exception Handling Framework

### When Repos Need Different Rules

| Exception | Approval | Documentation | Duration |
|-----------|----------|---------------|----------|
| Disable check | Org admin | Issue + justification | Time-limited |
| Add bypass actor | Security team | PR to ruleset | Permanent |
| Skip scanning | Security + Compliance | Risk acceptance | Reviewed quarterly |
| Lower threshold | Org admin | Technical rationale | Time-limited |

### Exception Request Flow

```
Engineer → Request (issue template)
  → Org Admin review
    → Security team review (if security-related)
      → Approved with conditions
        → Documented in repo
          → Quarterly review
```

---

# Implementation Roadmap

### Phase 1: Enterprise Baseline (Week 1-2)

- [ ] Enable GitHub-Recommended Security Configuration
- [ ] Enforce secret scanning + push protection
- [ ] Enable audit log streaming
- [ ] Create standard templates repository

### Phase 2: Organization Standards (Week 3-4)

- [ ] Create org security configurations per tier
- [ ] Deploy org-level rulesets
- [ ] Set repository defaults
- [ ] Document override process

### Phase 3: Repository Enablement (Month 2)

- [ ] Bulk apply security configs
- [ ] Distribute template files
- [ ] Train teams on AI-ready practices

### Phase 4: Continuous Governance (Ongoing)

- [ ] Monthly security metrics review
- [ ] Quarterly exception audit
- [ ] Update configs for new capabilities

---

# Metrics Dashboard

### Enterprise Health

| Metric | Target | Red Flag |
|--------|--------|----------|
| Repos with secret scanning | 100% | <99% |
| Repos with push protection | 100% | <99% |
| Repos with CodeQL | >95% | <85% |
| Critical vulns open >30d | 0 | >5 |
| Repos at L3+ maturity | >80% | <50% |
| Agent PRs without human review | 0% | >0% |
| Mean time to remediate (critical) | <7 days | >14 days |

---

# Architecture Decision Records

Document AI governance decisions:

```markdown
# ADR-001: AI Agent Access Control

## Status
Accepted

## Context
AI agents need repository access to be productive
but must not access sensitive data without controls.

## Decision
- All agents use short-lived, scoped tokens
- Read-only by default, write access per-repo approval
- Agent actions logged to enterprise audit stream
- Human approval required for production deployments

## Consequences
- Slower initial agent setup
- Stronger security posture
- Full audit trail for compliance
```

---

# Key Takeaways

1. **Enterprise enforces non-negotiables** — Secret scanning, push protection, audit
2. **Organizations set team standards** — Branch rules, required checks, configs
3. **Repos implement specifics** — Language tools, coverage, workflows
4. **Engineers choose preferences** — IDE, local hooks, personal workflow
5. **AI agents need explicit governance** — Access, audit, labels, cost control
6. **Settings only get stricter going up** — Never override enterprise controls

---

# Resources

- **GitHub Code Quality Governance Model** — Complete settings matrix
- **AI-Ready Codebase Maturity Model v3** — Multi-agent assessment
- **Advanced Practices Addendum** — Production patterns
- **GitHub Docs: Security Configurations** — Implementation guides
