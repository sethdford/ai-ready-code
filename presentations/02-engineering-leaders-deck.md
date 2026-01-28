# AI-Ready Code: Engineering Leader's Guide

## Building Codebases That Multiply AI Agent Productivity

---

# The Agent Productivity Problem

Your team adopted Copilot. Maybe Claude Code or Cursor. But the productivity gains aren't what you expected.

**The bottleneck isn't the AI. It's the codebase.**

| Common Complaint | Root Cause |
|------------------|------------|
| "The AI keeps making formatting mistakes" | No pre-commit hooks or formatters |
| "It writes code that doesn't pass CI" | No local validation, slow feedback |
| "It doesn't understand our architecture" | No AGENTS.md or architecture docs |
| "I spend more time fixing AI output" | Missing type safety and testing |
| "It's only useful for small changes" | No task decomposition or context |

---

# The Maturity Model: 5 Levels

| Level | Name | What It Means for Your Team |
|:-----:|------|----------------------------|
| **L1** | Initial | AI reads code but can't validate its own output |
| **L2** | Managed | AI makes simple changes that pass CI |
| **L3** | Standardized | AI handles bug fixes, maintenance, small features |
| **L4** | Measured | AI builds complex features with minimal guidance |
| **L5** | Optimized | AI works end-to-end from issue to production |

**L3 is the target for most teams.** It's where the ROI curve inflects.

---

# L1 → L2: Fix the Feedback Loop

The most common gap: agents wait for CI instead of getting local feedback.

### L1 Criteria (10 items)

| What to Check | Why It Matters |
|----------------|---------------|
| Formatter configured | Agent outputs consistent code |
| Linter configured | Style issues caught immediately |
| Type checker enabled | Type errors caught before CI |
| Build command documented | Agent knows how to build |
| Dependencies pinned | Reproducible builds |
| Unit tests exist and run | Agent can verify its own changes |
| README with setup instructions | Agent bootstraps correctly |
| Gitignore comprehensive | No sensitive files committed |

### Quick Wins
```bash
# Add these and you're halfway to L2
npm install -D prettier eslint husky
echo '{"semi": true, "singleQuote": true}' > .prettierrc
npx husky init
```

---

# L2 → L3: The Critical Jump

L3 is where agents become genuinely productive. The criteria:

### What L3 Requires

| Category | Key Criteria |
|----------|-------------|
| **Documentation** | AGENTS.md exists with commands, architecture, workflows |
| **Testing** | Integration tests, coverage thresholds enforced |
| **Types** | Strict typing (TypeScript strict, mypy strict) |
| **Hooks** | Pre-commit validates before CI wastes minutes |
| **Environment** | Devcontainer for reproducible setup |
| **Security** | Dependabot, log scrubbing, PII handling |
| **Architecture** | Modularization, complexity limits, dead code detection |

---

# AGENTS.md: The Single Most Important File

This document tells AI agents everything they need to know.

```markdown
# AGENTS.md

## Quick Start
pnpm install && pnpm dev

## Commands
| Command | Purpose |
|---------|---------|
| pnpm quality | Typecheck + lint + format + test |
| pnpm build:fast | Build with esbuild (~0.9s) |
| pnpm test | Vitest (60% coverage required) |

## Quality Gates
| Check | Threshold |
|-------|-----------|
| TypeScript errors | 0 |
| as any assertions | ≤30 |
| File size | ≤500 lines |
| Layer violations | 0 |

## Architecture
agents/ → Voice agent implementations
services/ → Business logic, DI container
tools/ → LLM tools organized by domain

## Common Tasks
### Adding a new API endpoint
1. Create route in src/routes/
2. Add handler in src/handlers/
3. Add tests in tests/api/
```

---

# Quality Gates: Not Just Pass/Fail

Mature codebases define **quantitative thresholds** that agents must respect:

```
╔══════════════════════════════════════════════════════════════╗
║  CODE QUALITY METRICS                                        ║
╠══════════════════════════════════════════════════════════════╣
║  as any casts:       28/30   ✓                               ║
║  console.* usage:    45/100  ✓                               ║
║  Files > 500 lines:  2       ⚠ (context-builder.ts)         ║
║  Layer violations:   0       ✓                               ║
║  Test coverage:      72%     ✓ (threshold: 60%)             ║
╚══════════════════════════════════════════════════════════════╝
```

Agents understand these limits and code within them.

---

# Multi-Stage Pre-commit: The Quality Funnel

Production codebases don't have one check — they have **tiered stages**:

```
STAGE 1: Quick Checks (BLOCKING)
  → TypeScript type check
  → ESLint
  → Prettier format check
  ⏱ ~15 seconds

STAGE 2: Safety Checks (BLOCKING)
  → Deployment safety (no direct gcloud commands)
  → Secret scanning
  → Brand compliance
  ⏱ ~5 seconds

STAGE 3: Quality Audit (WARNING)
  → Code quality metrics
  → Design compliance
  → Tech debt tracking
  ⏱ ~10 seconds

STAGE 4: Auto-Regeneration (AUTO-FIX)
  → Token drift → regenerate and stage
  → Schema changes → validate and regenerate
  ⏱ ~5 seconds
```

---

# Distributed Documentation: CLAUDE.md per Directory

One root file isn't enough. Each domain needs its own agent documentation:

```
src/
├── CLAUDE.md                 # Root: overall patterns
├── tools/
│   └── CLAUDE.md            # How to create tools
├── api/
│   └── CLAUDE.md            # API patterns, auth
├── services/
│   └── CLAUDE.md            # Service patterns, DI
└── tests/
    └── CLAUDE.md            # Testing patterns
```

Each file covers:
- **Patterns to follow** (with examples)
- **Patterns to avoid** (anti-patterns)
- **Key files** to understand
- **Common tasks** step by step

---

# The Multi-Agent Paradigm

VS Code 1.107 introduced Agent HQ. Your codebase needs to support:

### Parallel Isolation (Git Worktrees)

```
Main Branch
  ├── Worktree A → Agent 1 (API endpoint)
  ├── Worktree B → Agent 2 (test coverage)
  └── Worktree C → Agent 3 (documentation)
```

Each agent works in its own worktree. No file conflicts.

### Required Infrastructure

| Capability | How to Enable |
|------------|---------------|
| Worktree support | Document in AGENTS.md |
| Branch naming | Convention: agent/<id>/<task> |
| Concurrent safety | Lockfiles, atomic operations |
| Handoff protocol | Export/import session context |
| Task decomposition | Structured subtask format |

---

# GitHub Workflows for AI

Your CI/CD should include agent-specific workflows:

| Workflow | Purpose |
|----------|---------|
| `ci.yml` | Standard CI (lint, test, build) |
| `ai-review.yml` | Automated PR review |
| `agent-e2e.yml` | End-to-end tests for agent changes |
| `cost-alerts.yml` | Monitor AI API spend |
| `brand-compliance.yml` | Design system validation |
| `deploy-production.yml` | Blue-green deployment |

---

# Structured Onboarding

New engineers (and new agents) need a clear ramp-up:

```markdown
## Day 1: Environment Setup
- [ ] Clone, install, configure env
- [ ] `npm run quality` passes

## Day 2: Understanding the Codebase
- [ ] Read CLAUDE.md, CONTRIBUTING.md
- [ ] Explore src/ structure

## Day 3: Core Concepts
- [ ] Understand architecture layers
- [ ] Read domain-specific docs

## Day 4: Development Workflow
- [ ] Make a small change
- [ ] Run tests, submit PR

## Day 5: Advanced Topics
- [ ] Understand deployment
- [ ] Pick up first task
```

---

# Implementation: Priority Order

### Week 1: Quick Wins
1. Create AGENTS.md from your team's tribal knowledge
2. Add `.pre-commit-config.yaml` or Husky hooks
3. Create issue templates (bug, feature, tech debt)
4. Document the setup command

### Week 2-3: Foundation
5. Enable strict TypeScript / mypy
6. Set up quality thresholds (file size, complexity)
7. Add distributed CLAUDE.md files
8. Configure devcontainer

### Month 2: Optimization
9. Build project CLI for common operations
10. Set up multi-agent worktree support
11. Add agent notification hooks
12. Create comprehensive runbooks

---

# Measuring Engineering Productivity

| Metric | How to Measure | Target |
|--------|---------------|--------|
| **Agent PR merge rate** | Merged / submitted | >70% |
| **Time to first CI pass** | PR open → green | <10 min |
| **Agent-assisted MTTR** | Bug report → fix merged | <4 hours |
| **Quality gate violations** | Threshold breaches | Declining trend |
| **Agent task completion** | Assigned → done | >80% |
| **Developer satisfaction** | Survey: "AI helps me" | >80% agreement |

---

# Team Rollout Strategy

| Phase | Scope | Duration |
|-------|-------|----------|
| **Pilot** | 1 team, 3-5 repos | 2 weeks |
| **Expand** | All teams, critical repos | 4 weeks |
| **Standardize** | All active repos | 6 weeks |
| **Optimize** | Continuous improvement | Ongoing |

### Pilot Success Criteria
- Team reaches L3 on all repos
- Agent PR merge rate >70%
- No increase in production incidents
- Positive team feedback

---

# Key Takeaways

1. **AGENTS.md is the single highest-ROI investment** — write it this week
2. **L3 is the target** — don't gold-plate to L5; focus on the basics
3. **Pre-commit hooks save more time than CI** — catch errors in seconds, not minutes
4. **Distributed docs beat one big file** — per-directory CLAUDE.md files
5. **Quality gates need numbers** — "clean code" isn't actionable; "≤30 `as any` casts" is
6. **Multi-agent is coming fast** — prepare with worktree support and task decomposition

---

# Resources

- **AI-Ready Codebase Maturity Model** — Assessment framework
- **Advanced Practices Addendum** — Production patterns
- **Hooks Documentation** — 15 automation guides
- **GitHub Governance Model** — Enterprise → engineer settings
