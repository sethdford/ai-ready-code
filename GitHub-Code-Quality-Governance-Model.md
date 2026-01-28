# GitHub Code Quality Governance Model

A framework for deciding what to enforce at the enterprise/org level vs. what engineers configure themselves.

---

## The Governance Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            ENTERPRISE                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Security Configurations • Global Policies • Compliance Gates       │   │
│  │  "Non-negotiable guardrails that protect the business"              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                   ▼                                         │
│                           ORGANIZATION                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Rulesets • Security Configurations • Default Settings              │   │
│  │  "Team-specific standards and workflows"                            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                   ▼                                         │
│                            REPOSITORY                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Branch Rules • Workflow Config • Tool Selection                    │   │
│  │  "Project-specific implementation choices"                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                   ▼                                         │
│                            ENGINEER                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Local Tools • IDE Settings • Personal Workflow                     │   │
│  │  "Individual productivity and preferences"                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Decision Framework

### When to Enforce at Enterprise/Org Level

| Enforce When... | Examples |
|-----------------|----------|
| **Compliance requirement** | SOC2, HIPAA, PCI-DSS mandates |
| **Security non-negotiable** | Secret scanning, vulnerability blocking |
| **Consistency critical** | Branch protection on main/production |
| **Risk is organizational** | Data exposure affects entire company |
| **Engineers shouldn't bypass** | Push protection for secrets |

### When to Leave to Engineers/Repos

| Leave to Engineers When... | Examples |
|----------------------------|----------|
| **Trade-offs are contextual** | Test coverage thresholds vary by project type |
| **Innovation requires flexibility** | Experimental repos need different rules |
| **Team knows best** | Language-specific linting rules |
| **Overhead exceeds benefit** | Strict rules on internal tools |
| **Learning opportunity** | Let teams experience consequences |

---

## Complete Settings Matrix

### 🔴 Enterprise-Enforced (Non-Negotiable)

These should be enabled at the enterprise level and cascade to ALL repositories. Engineers cannot disable.

| Setting | Why Enterprise-Enforced | Configuration |
|---------|------------------------|---------------|
| **Secret Scanning** | Credential leaks affect entire org | Enable for all repos, no exceptions |
| **Push Protection** | Block secrets before they're committed | Enforce, limited bypass list |
| **Dependabot Alerts** | Known vulnerabilities must be visible | Enable for all repos |
| **Security Advisory Access** | Org needs visibility into vulnerabilities | Enterprise-wide |
| **Audit Logging** | Compliance and incident response | Enterprise setting |
| **GHAS License Enforcement** | Cost control and compliance | Enterprise-managed |

**GitHub Configuration:**
```
Enterprise → Settings → Code Security → Security Configurations
  ├── Apply "GitHub-recommended" as baseline
  ├── Enforce: Secret scanning ✓
  ├── Enforce: Push protection ✓
  └── Enforce: Dependabot alerts ✓
```

---

### 🟠 Organization-Enforced (Team Standards)

These should be set at the org level for consistency, but different orgs/teams may have different settings.

| Setting | Why Org-Enforced | Configuration Options |
|---------|------------------|----------------------|
| **CodeQL Analysis** | Consistent security scanning | Enable for all, select languages |
| **Dependency Review** | Block vulnerable dependencies in PRs | Enforce on default branch |
| **Branch Protection (main)** | Protect production code | Require PR, reviews, status checks |
| **Required Status Checks** | Ensure CI passes before merge | List of required checks |
| **CODEOWNERS Enforcement** | Right people review right code | Require CODEOWNERS review |
| **Signed Commits** | Verify commit authorship | Optional or required |
| **Default Security Config** | New repos get baseline | Apply to new repos automatically |

**GitHub Configuration:**
```
Organization → Settings → Code Security
  ├── Security Configurations
  │     ├── Create custom config for this org
  │     ├── Set as default for new repos
  │     └── Apply to existing repos (bulk)
  │
  └── Repository Rulesets (Org-level)
        ├── Target: All repositories OR by naming pattern
        ├── Rules:
        │     ├── Require pull request
        │     ├── Require status checks
        │     ├── Block force pushes
        │     └── Require code scanning results
        └── Bypass: Limited to org admins + deploy bots
```

#### Organization Ruleset Examples

**Production Branch Protection (Org-wide):**
```yaml
name: Protect Production Branches
target: branches
enforcement: active
conditions:
  ref_name:
    include: ["~DEFAULT_BRANCH", "refs/heads/release/*"]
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
      strict_required_status_checks_policy: true
  - type: non_fast_forward
bypass_actors:
  - actor_type: Team
    actor_id: "release-automation"
    bypass_mode: always
```

---

### 🟡 Organization-Recommended (Defaults, Overridable)

These are set as organizational defaults but repos can customize based on their needs.

| Setting | Why Recommended | Override Criteria |
|---------|-----------------|-------------------|
| **Code Scanning Schedule** | Weekly vs on-push | High-velocity repos may need on-push |
| **Dependabot Version Updates** | Keep dependencies current | Some repos need version pinning |
| **Review Count** | 1 vs 2 reviewers | Critical repos may need more |
| **Auto-merge** | Enable for trusted patterns | Security-sensitive repos disable |
| **Draft PR Requirements** | Require conversion from draft | Fast-moving teams may skip |

**GitHub Configuration:**
```
Organization → Settings → Repository Defaults
  ├── Default branch name: main
  ├── Default repository visibility: private
  ├── Allow forking: internal only
  └── Default labels: bug, enhancement, security

Organization → Security Configurations
  └── Create "Recommended" config (not enforced)
        ├── Code scanning: on push
        ├── Dependabot updates: enabled
        └── Dependency review: enabled
```

---

### 🟢 Repository-Configured (Team Decides)

These are configured per-repository based on project needs. Engineers/teams have full control.

| Setting | Why Repo-Level | Considerations |
|---------|----------------|----------------|
| **CodeQL Languages** | Repos have different stacks | Enable languages actually used |
| **Custom Code Scanning Queries** | Project-specific patterns | Security team may provide templates |
| **Test Coverage Thresholds** | Varies by project maturity | New projects start lower |
| **Linter Configuration** | Language and style choices | Org may provide starter configs |
| **Pre-commit Hooks** | Dev workflow preferences | Recommended but not enforced |
| **CI/CD Workflows** | Deployment targets differ | Templates available |
| **Branch Naming** | Team conventions | Org may suggest patterns |
| **Issue/PR Templates** | Project-specific needs | Starter templates available |

**GitHub Configuration:**
```
Repository → Settings → Code Security
  ├── Additional CodeQL packs
  ├── Custom scanning configuration
  └── Language-specific settings

Repository → Settings → Branches
  ├── Additional branch rules
  ├── Stricter requirements (can only add, not remove)
  └── Repo-specific bypass actors

Repository → .github/
  ├── workflows/           # CI/CD
  ├── CODEOWNERS          # Review requirements
  ├── dependabot.yml      # Update schedule
  └── ISSUE_TEMPLATE/     # Templates
```

---

### 🔵 Engineer-Configured (Personal Productivity)

These are individual developer settings. No organizational enforcement.

| Setting | Description | Best Practice |
|---------|-------------|---------------|
| **IDE Linter Integration** | Real-time feedback | Provide recommended extensions list |
| **Pre-commit Local Hooks** | Catch issues before push | Provide `.pre-commit-config.yaml` template |
| **Copilot Settings** | AI assistance preferences | Enable by default, let users configure |
| **Git Config** | Author, signing, aliases | Document recommended settings |
| **Editor Config** | Formatting, tabs/spaces | Provide `.editorconfig` in repos |
| **Local Test Running** | Dev workflow | Document in README/AGENTS.md |

**Provide as Templates (not enforced):**
```
.editorconfig           # Consistent formatting
.pre-commit-config.yaml # Local hooks
.vscode/extensions.json # Recommended extensions
.vscode/settings.json   # Workspace settings
AGENTS.md               # Commands and workflows
```

---

## Security Configuration Cascade

### How Settings Flow Down

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ ENTERPRISE DEFAULT CONFIG                                                   │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │ Secret Scanning: ENFORCED                                               │ │
│ │ Push Protection: ENFORCED                                               │ │
│ │ Dependabot Alerts: ENFORCED                                             │ │
│ │ CodeQL: ENABLED (not enforced)                                          │ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
│                              ▼ Inherits + Can Add                           │
│ ORGANIZATION CONFIG                                                         │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │ + Dependency Review: ENFORCED                                           │ │
│ │ + Required Status Checks: CI, CodeQL                                    │ │
│ │ + Branch Protection: main, release/*                                    │ │
│ │ CodeQL: ENFORCED (stricter than enterprise)                             │ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
│                              ▼ Inherits + Can Add                           │
│ REPOSITORY CONFIG                                                           │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │ + Additional Required Checks: e2e-tests                                 │ │
│ │ + Custom CodeQL Queries: sql-injection.ql                               │ │
│ │ + Stricter Review Count: 2 (vs org default 1)                           │ │
│ │ Cannot disable: Secret Scanning, Push Protection, CodeQL                │ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Principle: Additive Only

> **Repos can only ADD restrictions, never REMOVE them.**
>
> If enterprise enforces secret scanning, repos cannot disable it.
> If org requires 1 reviewer, repos can require 2, but not 0.

---

## Implementation Checklist

### Phase 1: Enterprise Baseline (Week 1)

- [ ] **Enable GitHub-Recommended Security Configuration**
  - Navigate to: Enterprise → Code Security → Configurations
  - Apply to all organizations

- [ ] **Enforce Critical Security Settings**
  ```
  ✓ Secret scanning
  ✓ Push protection
  ✓ Dependabot alerts
  ```

- [ ] **Set Enterprise Audit Policies**
  - Enable audit log streaming
  - Configure retention period

### Phase 2: Organization Standards (Week 2-3)

- [ ] **Create Organization Security Configuration**
  - Start with GitHub-recommended
  - Add: CodeQL for primary languages
  - Add: Dependency review enforcement

- [ ] **Create Organization Rulesets**
  - Production branch protection
  - Required status checks
  - CODEOWNERS enforcement

- [ ] **Set Repository Defaults**
  - Default branch: main
  - Default visibility: private
  - Default labels

- [ ] **Document Override Process**
  - How to request exceptions
  - Who approves
  - How to implement

### Phase 3: Repository Enablement (Week 4+)

- [ ] **Apply Security Config to Existing Repos**
  - Bulk apply via org settings
  - Track adoption metrics

- [ ] **Provide Starter Templates**
  - `.github/` templates repo
  - AGENTS.md template
  - CI/CD workflow templates

- [ ] **Train Engineers**
  - What's enforced vs configurable
  - How to add repo-level rules
  - Where to find templates

### Phase 4: Continuous Improvement

- [ ] **Monitor Security Metrics**
  - Secret scanning findings
  - Vulnerability remediation time
  - Code scanning results

- [ ] **Review Exception Requests**
  - Quarterly review of bypasses
  - Adjust policies based on feedback

- [ ] **Update Configurations**
  - Add new checks as available
  - Retire deprecated settings

---

## Common Patterns

### Pattern 1: The "Secure by Default" Org

```
Enterprise: Maximum enforcement
Organization: Adds more restrictions
Repository: Cannot weaken, only strengthen
Engineer: Works within guardrails
```

**Best for:** Regulated industries, financial services, healthcare

### Pattern 2: The "Trust but Verify" Org

```
Enterprise: Critical security only
Organization: Recommended defaults
Repository: Full flexibility with monitoring
Engineer: Responsible for quality
```

**Best for:** Fast-moving startups, R&D teams

### Pattern 3: The "Tiered" Org

```
Enterprise: Universal baseline
Organization:
  - "production" org: Strict
  - "platform" org: Very strict
  - "internal-tools" org: Relaxed
  - "experimental" org: Minimal
Repository: Inherits from org tier
```

**Best for:** Large enterprises with diverse needs

---

## Exception Handling

### When Repos Need Different Rules

| Exception Type | Approval Level | Documentation |
|----------------|----------------|---------------|
| **Disable required check** | Org admin | Issue with justification |
| **Add bypass actor** | Security team | PR to ruleset |
| **Skip code scanning** | Security + Compliance | Risk acceptance doc |
| **Lower review count** | Org admin | Time-limited approval |

### Exception Request Template

```markdown
## Security Configuration Exception Request

**Repository:** org/repo-name
**Requested Change:** Disable CodeQL for this repo
**Justification:** Repository contains only Terraform, CodeQL doesn't support
**Risk Assessment:** Low - infrastructure code, reviewed by platform team
**Alternative Controls:** Checkov scanning enabled instead
**Requested Duration:** Permanent
**Approvers Needed:** @security-team @platform-admin
```

---

## Metrics to Track

### Enterprise Security Dashboard

| Metric | Target | Action if Below |
|--------|--------|-----------------|
| Repos with secret scanning | 100% | Investigate, should be enforced |
| Repos with push protection | 100% | Investigate, should be enforced |
| Repos with CodeQL enabled | >95% | Review exceptions |
| Critical vulns open >30 days | 0 | Escalate to repo owners |
| Mean time to remediate (critical) | <7 days | Process improvement |

### Organization Health

| Metric | Target | Action if Below |
|--------|--------|-----------------|
| Repos with security config applied | 100% | Bulk apply |
| PRs with code scanning | >90% | Check workflow failures |
| Dependencies up to date | >80% | Enable Dependabot updates |
| CODEOWNERS coverage | >90% | Org-wide push |

---

## Quick Reference: Who Configures What

| Setting | Enterprise | Org | Repo | Engineer |
|---------|:----------:|:---:|:----:|:--------:|
| Secret Scanning | ✓ Enforce | — | — | — |
| Push Protection | ✓ Enforce | — | — | — |
| Dependabot Alerts | ✓ Enforce | — | — | — |
| CodeQL Enable | ◐ Default | ✓ Enforce | — | — |
| CodeQL Languages | — | ◐ Default | ✓ Configure | — |
| Custom Queries | — | ◐ Provide | ✓ Add | — |
| Dependency Review | — | ✓ Enforce | — | — |
| Branch Protection | — | ✓ Baseline | ✓ Strengthen | — |
| Required Checks | — | ✓ Core | ✓ Add more | — |
| CODEOWNERS | — | ✓ Require file | ✓ Define owners | — |
| Review Count | — | ✓ Minimum | ✓ Increase | — |
| CI Workflows | — | ◐ Templates | ✓ Configure | — |
| Pre-commit Hooks | — | ◐ Templates | ◐ Enable | ✓ Configure |
| IDE Settings | — | ◐ Recommend | ◐ Workspace | ✓ Personal |

**Legend:** ✓ = Owns | ◐ = Provides/Recommends | — = Not applicable

---

*GitHub Code Quality Governance Model v1.0*
