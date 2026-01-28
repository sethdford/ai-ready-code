# Advanced Practices Addendum

Patterns and practices from production AI-native codebases that extend the base maturity model.

---

## Overview

This addendum documents advanced practices observed in mature AI-assisted development environments. These extend the base maturity model with:

- **36 additional criteria** across existing and new categories
- **New patterns** for quality gates, documentation distribution, and automation
- **Real-world examples** from production codebases

---

## New Criteria Categories

### Quality Gates with Thresholds

Beyond pass/fail, mature codebases define **quantitative limits** that degrade gracefully.

| Criterion | Level | Detection | Threshold Example |
|-----------|:-----:|-----------|-------------------|
| `as_any_limit` | 3 | Count of `as any` casts | ≤30 in codebase |
| `console_log_limit` | 3 | Count of console.* usage | ≤100 (use logger instead) |
| `file_size_limit` | 3 | Max lines per file | ≤500 lines |
| `function_complexity` | 3 | Cyclomatic complexity | ≤15 per function |
| `coverage_threshold` | 3 | Test coverage percentage | ≥60% |
| `layer_violations` | 3 | Architecture boundary breaks | 0 allowed |
| `duplicate_code_threshold` | 4 | Clone detection percentage | ≤5% duplication |
| `tech_debt_budget` | 4 | SonarQube debt hours | ≤8 hours added per sprint |

**Implementation Pattern:**

```bash
# quality-check.ts output
╔══════════════════════════════════════════════════════════════╗
║  CODE QUALITY METRICS                                        ║
╠══════════════════════════════════════════════════════════════╣
║  as any casts:      28/30  ✓                                ║
║  console.* usage:   45/100 ✓                                ║
║  Files > 500 lines: 2      ⚠ (context-builder.ts, tools.ts) ║
║  Layer violations:  0      ✓                                ║
╚══════════════════════════════════════════════════════════════╝
```

---

### Distributed Agent Documentation

Instead of a single AGENTS.md, mature codebases have **per-directory documentation** for agents.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `distributed_agent_docs` | 3 | CLAUDE.md in key src directories | Agents have context-specific guidance |
| `domain_specific_docs` | 3 | README.md in each module | Agents understand module purpose |
| `inline_examples` | 3 | Code examples in doc files | Agents have patterns to follow |
| `doc_freshness_per_dir` | 4 | Docs updated with code changes | Local docs stay current |

**Directory Structure:**

```
src/
├── CLAUDE.md                    # Root agent documentation
├── tools/
│   ├── CLAUDE.md               # Tool creation guide
│   └── domains/
│       └── wellness/
│           └── CLAUDE.md       # Domain-specific patterns
├── personas/
│   └── CLAUDE.md               # Persona creation guide
├── api/
│   └── CLAUDE.md               # API patterns
└── intelligence/
    └── context-builders/
        └── CLAUDE.md           # Context builder patterns
```

**Content Pattern:**

```markdown
# src/tools/CLAUDE.md

## Quick Reference
- All tools use `defineTool()` builder
- Register with `registerTool()`
- Domain-specific tools go in `domains/{domain}/`

## Creating a Tool
1. Create file in appropriate domain
2. Use Zod for parameter validation
3. Return typed results
4. Add tests

## Patterns to Follow
[code examples...]

## Patterns to Avoid
[anti-patterns...]
```

---

### Product Philosophy Documentation

Beyond technical docs, codebases with strong AI cultures document **why** decisions are made.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `core_principles_doc` | 2 | CORE-PRINCIPLES.md exists | Agents understand product values |
| `decision_framework` | 3 | Documented decision criteria | Agents make aligned choices |
| `architecture_principles` | 3 | Technical philosophy documented | Consistent technical decisions |
| `human_ness_check` | 4 | Quality reminders in workflow | Agents consider human impact |

**CORE-PRINCIPLES.md Pattern:**

```markdown
# Core Principles

## Our Mission
[What we're building and why]

## Guiding Principles

### 1. [Principle Name]
**What we believe:** [Philosophy]

**In practice:**
- [Concrete behavior]
- [Another behavior]

**Architecture implications:**
- [How this affects code]

### 2. [Next Principle...]

## Decision Framework
When making any decision, ask:
1. [Question that validates alignment]
2. [Another validation question]
```

---

### Multi-Stage Pre-commit Hooks

Production codebases have **layered validation** with blocking and non-blocking checks.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `tiered_pre_commit` | 3 | Multiple hook stages | Fast feedback, comprehensive checks |
| `blocking_vs_warning` | 3 | Critical checks block, others warn | Don't block on minor issues |
| `auto_fix_and_stage` | 4 | Hooks auto-fix and stage changes | Self-healing commits |
| `pre_commit_metrics` | 4 | Hook timing and success rates | Optimize hook performance |

**Hook Stage Pattern:**

```bash
# Pre-commit flow
╔══════════════════════════════════════════════════════════════╗
║  PRE-COMMIT QUALITY GATES                                    ║
╚══════════════════════════════════════════════════════════════╝

# STAGE 1: Quick Checks (BLOCKING)
→ TypeScript type check
→ ESLint
→ Prettier format check

# STAGE 2: Safety Checks (BLOCKING)
→ Deployment safety (no direct gcloud/firebase commands)
→ Secret scanning
→ Brand color alignment

# STAGE 3: Quality Audit (WARNING)
→ Code quality metrics
→ Design compliance
→ Tech debt tracking

# STAGE 4: Auto-Regeneration (AUTO-FIX)
→ Design token drift → regenerate and stage
→ Tool schemas → validate and regenerate
→ Generated files → update automatically

# STAGE 5: Reminders (INFO)
→ Human-ness check prompt
→ Core principles reminder
```

---

### Structured Onboarding

Day-by-day guides with checklists accelerate contributor productivity.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `onboarding_guide` | 2 | ONBOARDING.md exists | New contributors ramp faster |
| `day_by_day_plan` | 3 | Multi-day structured guide | Clear learning path |
| `onboarding_checklists` | 3 | Verifiable completion items | Measurable progress |
| `common_gotchas` | 3 | Known issues documented | Avoid repeated mistakes |
| `week_one_goals` | 4 | Clear milestone definitions | Success criteria defined |

**ONBOARDING.md Structure:**

```markdown
# Developer Onboarding Guide

## Day 1: Environment Setup
### 1. Clone and Install
### 2. Get API Keys
### 3. Configure Environment
### 4. Verify Setup

### ✅ Day 1 Checklist
- [ ] Repository cloned
- [ ] Dependencies installed
- [ ] `npm run quality` passes

## Day 2: Understanding the Codebase
### Required Reading (In Order)
1. CLAUDE.md (10 min)
2. .cursorrules (30 min)

### ✅ Day 2 Checklist
- [ ] Read CLAUDE.md
- [ ] Explored src/ directory

## Day 3-5: [Continue pattern...]

## Common Gotchas
| Problem | Solution |
|---------|----------|
| Import not found | Use `.js` extension |
| Console.log used | Use `createLogger()` |

## Week 1 Goals
- [ ] Navigate codebase confidently
- [ ] Make simple changes
- [ ] Pick up a small task
```

---

### Custom CLI Tooling

Project-specific CLIs standardize common operations.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `project_cli` | 3 | Custom CLI tool exists | Consistent operations |
| `cli_deploy_commands` | 3 | CLI handles deployments | Safe, repeatable deploys |
| `cli_quality_commands` | 3 | CLI runs quality checks | Single entry point |
| `cli_interactive_mode` | 4 | Interactive menus | Discoverable commands |

**CLI Pattern:**

```bash
# Custom CLI usage
ferni                    # Interactive menu
ferni deploy             # Deployment submenu
ferni deploy gce         # Deploy voice agent
ferni deploy all         # Deploy everything
ferni quality            # Run all quality checks
ferni dev                # Start development
ferni dev stop           # Stop all dev servers
```

---

### Design System Validation

Automated checks ensure design consistency.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `design_token_validation` | 3 | Token usage checked | No hardcoded values |
| `token_drift_detection` | 4 | Auto-detect stale tokens | Tokens stay synced |
| `brand_compliance_check` | 4 | Color/font validation | Brand consistency |
| `token_auto_regeneration` | 4 | Auto-fix and stage tokens | Self-healing design system |

**Validation Pattern:**

```javascript
// check-design-compliance.js
const violations = [];

// Check for hardcoded colors
const hardcodedColors = findPattern(/#[0-9a-fA-F]{6}/g);
if (hardcodedColors.length > 0) {
  violations.push({
    type: 'hardcoded-color',
    message: 'Use CSS variable: var(--color-*)',
    files: hardcodedColors
  });
}

// Check for hardcoded durations
const hardcodedDurations = findPattern(/\d+ms|\d+s/g);
// ...
```

---

### Runbooks Directory

Operational guides for common scenarios.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `runbooks_directory` | 3 | docs/runbooks/ exists | Operational guidance |
| `incident_runbooks` | 4 | Debugging guides documented | Faster incident resolution |
| `deployment_runbooks` | 4 | Deploy procedures documented | Consistent deployments |
| `migration_runbooks` | 4 | Migration guides exist | Safe schema changes |

**Runbook Examples:**

```
docs/runbooks/
├── DEPLOYMENT-RUNBOOK.md
├── INCIDENT-DEBUGGING.md
├── DATABASE-MIGRATION.md
├── INTEGRATION-VALIDATION.md
├── STARTUP-ISSUES.md
└── ROUTING-DEBUGGING.md
```

---

### Tech Debt Issue Template

Specific templates for technical debt tracking.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `tech_debt_template` | 3 | .github/ISSUE_TEMPLATE/tech_debt.md | Structured debt tracking |
| `debt_categorization` | 4 | Categories defined | Prioritized debt work |
| `debt_time_estimates` | 4 | Effort estimates included | Plannable debt reduction |

**Template Pattern:**

```markdown
# .github/ISSUE_TEMPLATE/tech_debt.md

## Debt Description
[What is the technical debt?]

## Category
- [ ] Code quality (dead code, complexity)
- [ ] Architecture (layer violations, coupling)
- [ ] Testing (coverage gaps, flaky tests)
- [ ] Documentation (stale docs, missing guides)
- [ ] Dependencies (outdated, security)

## Impact
[How does this affect development?]

## Estimated Effort
- [ ] Small (< 2 hours)
- [ ] Medium (2-8 hours)
- [ ] Large (1-3 days)
- [ ] Epic (> 3 days)

## Proposed Solution
[How to fix it]
```

---

### Agent Notification Hooks

Hooks that notify external systems (voice agents, dashboards) of Claude activity.

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `agent_activity_hooks` | 4 | Hooks notify external systems | Real-time awareness |
| `completion_notifications` | 4 | Notify when agent completes | Seamless handoff |
| `progress_tracking` | 5 | Track agent progress externally | Visibility into agent work |

**Hook Pattern:**

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write|Bash",
      "command": "notify-system tool \"Finished editing code\""
    }],
    "Stop": [{
      "command": "notify-system completion \"Ready for next request\""
    }],
    "SubagentStop": [{
      "command": "notify-system progress \"Background task complete\""
    }]
  }
}
```

---

## Updated Criteria Count

| Category | Base Model | Addendum | New Total |
|----------|:----------:|:--------:|:---------:|
| Style & Validation | 13 | +8 | 21 |
| Documentation | 8 | +8 | 16 |
| Dev Environment | 5 | +4 | 9 |
| Task Discovery | 6 | +3 | 9 |
| Agent Orchestration | 14 | +3 | 17 |
| **New: Quality Gates** | — | +8 | 8 |
| **New: Design Systems** | — | +4 | 4 |
| **Total New Criteria** | — | **36** | — |

---

## Implementation Priority

### Quick Wins (Week 1)

1. **Add CORE-PRINCIPLES.md** — Document product philosophy
2. **Create ONBOARDING.md** — Day-by-day guide with checklists
3. **Add tech_debt issue template** — Structure debt tracking
4. **Create docs/runbooks/** — Start with one incident runbook

### Foundation (Week 2-3)

1. **Implement quality thresholds** — as any, console.log limits
2. **Add distributed CLAUDE.md** — Per-directory agent docs
3. **Create multi-stage pre-commit** — Blocking vs warning tiers
4. **Set up design token validation** — No hardcoded values

### Advanced (Month 2+)

1. **Build project CLI** — Standardize common operations
2. **Add token auto-regeneration** — Self-healing design system
3. **Implement agent notification hooks** — Real-time awareness
4. **Create comprehensive workflow suite** — CI/CD maturity

---

## Example Repository Structure

```
my-project/
├── .claude/
│   └── hooks.json               # Claude Code hooks
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── tech_debt.md         # ← NEW
│   ├── pull_request_template.md
│   └── workflows/               # 30+ workflows
├── .husky/
│   └── pre-commit               # Multi-stage hooks
├── docs/
│   ├── architecture/
│   ├── guides/
│   ├── runbooks/                # ← NEW
│   │   ├── DEPLOYMENT.md
│   │   └── INCIDENT-DEBUG.md
│   └── CLAUDE.md
├── src/
│   ├── CLAUDE.md                # Root agent docs
│   ├── api/
│   │   └── CLAUDE.md           # API-specific docs
│   ├── services/
│   │   └── CLAUDE.md           # Service patterns
│   └── tools/
│       └── CLAUDE.md           # Tool patterns
├── CLAUDE.md                    # Project-wide agent docs
├── CONTRIBUTING.md
├── CORE-PRINCIPLES.md           # ← NEW
├── ONBOARDING.md                # ← NEW
└── README.md
```

---

## Quality Gate Configuration

### Pre-commit Hook Template

```bash
#!/usr/bin/env sh
set -e

echo "╔══════════════════════════════════════════════════════════════╗"
echo "║  PRE-COMMIT QUALITY GATES                                    ║"
echo "╚══════════════════════════════════════════════════════════════╝"

# STAGE 1: Quick Checks (BLOCKING)
echo "🔍 Stage 1: Quick checks..."
npm run typecheck
npm run lint
npm run format:check

# STAGE 2: Safety Checks (BLOCKING)
echo "🔐 Stage 2: Safety checks..."
# Check for secrets
grep -rE "(sk_live_|AKIA[A-Z0-9]{16})" --include="*.ts" src/ && exit 1 || true

# STAGE 3: Quality Audit (WARNING)
echo "📊 Stage 3: Quality audit..."
npm run quality:check || echo "⚠ Quality issues found (non-blocking)"

# STAGE 4: Auto-Regeneration (AUTO-FIX)
echo "🔄 Stage 4: Auto-regeneration..."
# Regenerate and stage if needed

# STAGE 5: Reminders
echo ""
echo "┌──────────────────────────────────────────────────────────────┐"
echo "│  Before you commit, ask yourself:                            │"
echo "│  → Does this align with our core principles?                 │"
echo "│  → Is this the simplest solution?                            │"
echo "└──────────────────────────────────────────────────────────────┘"

echo "✅ ALL PRE-COMMIT CHECKS PASSED"
```

---

*Advanced Practices Addendum v1.0*
