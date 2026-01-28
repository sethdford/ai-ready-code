# AI-Ready Code

A comprehensive framework for making codebases ready for autonomous AI-assisted development.

---

## What This Repository Contains

### 🎯 AI-Ready Codebase Maturity Model

A structured approach to assessing and improving how well your repository supports AI agent collaboration.

| Version | Focus | Criteria |
|---------|-------|:--------:|
| [v2 - Single Agent](./AI-Ready-Codebase-Maturity-Model-v2.md) | Single AI agent readiness | 81 |
| [v3 - Multi-Agent](./AI-Ready-Codebase-Maturity-Model-v3.md) | Multi-agent orchestration & SDLC coverage | 117 |
| [Advanced Practices](./Advanced-Practices-Addendum.md) | Production patterns & additional criteria | +36 |

**Key Concepts:**
- **5 Maturity Levels**: Initial → Managed → Standardized → Measured → Optimized
- **9-11 Technical Pillars**: Style, Build, Testing, Documentation, Dev Environment, Observability, Security, Task Discovery, Agent Orchestration, Agent Infrastructure
- **80% Threshold**: Pass 80% of criteria at each level to advance

### 🏛️ GitHub Code Quality Governance Model

[Governance Model](./GitHub-Code-Quality-Governance-Model.md) - A framework for deciding what to enforce at enterprise/org level vs. what engineers configure.

**Key Concepts:**
- **Enterprise-Enforced**: Secret scanning, push protection, Dependabot alerts
- **Org-Enforced**: CodeQL, branch protection, required checks
- **Repo-Configured**: Language-specific linting, coverage thresholds, workflows
- **Engineer-Configured**: IDE settings, local hooks, personal preferences

### 🔧 Hooks Documentation

[Hooks Guide](./hooks-documentation/README.md) - 15 comprehensive guides for automating development workflows with Claude Code hooks.

| Category | Guides |
|----------|--------|
| **Code Quality** | Auto-formatting, Validation, Imports, Lint Fixes |
| **Documentation** | Doc Sync, Automated Docs |
| **Version Control** | Git Workflow, Code Review, GitHub Actions |
| **Testing** | Test Automation |
| **Automation** | Session, Notifications, Logging, Droid Exec |

---

## Quick Start

### Assess Your Repository

1. Review the [Maturity Model v3](./AI-Ready-Codebase-Maturity-Model-v3.md)
2. Check criteria against your repository
3. Calculate your level (need 80% at each level)
4. Prioritize improvements based on level gaps

### Apply Governance

1. Review the [Governance Model](./GitHub-Code-Quality-Governance-Model.md)
2. Identify what should be enterprise vs. org vs. repo level
3. Apply GitHub security configurations at appropriate level
4. Document exceptions and override processes

### Set Up Hooks

1. Browse the [Hooks Documentation](./hooks-documentation/)
2. Start with [Auto-formatting](./hooks-documentation/01-auto-formatting.md)
3. Add [Testing Automation](./hooks-documentation/08-testing-automation.md)
4. Configure [GitHub Actions](./hooks-documentation/15-github-actions.md) integration

---

## The Multi-Agent Future

This framework is designed for the emerging multi-agent development paradigm where:

- **Multiple agents** work on the same codebase simultaneously
- **Background agents** run long tasks in isolated Git worktrees
- **Agent handoffs** preserve context between local, background, and cloud agents
- **Orchestrators** (like VS Code Agent HQ) coordinate agent swarms

See [Maturity Model v3](./AI-Ready-Codebase-Maturity-Model-v3.md) for criteria specific to multi-agent workflows.

---

## Key Documents

| Document | Description |
|----------|-------------|
| [AGENTS.md Template](./AI-Ready-Codebase-Maturity-Model-v3.md#agentsmd-template-v3) | Template for AI-agent documentation |
| [Criteria Reference](./AI-Ready-Codebase-Maturity-Model-v2.md#complete-criteria-reference) | All 81 single-agent criteria |
| [Multi-Agent Patterns](./AI-Ready-Codebase-Maturity-Model-v3.md#multi-agent-workflow-patterns) | Sequential, Parallel, Swarm patterns |
| [Governance Matrix](./GitHub-Code-Quality-Governance-Model.md#quick-reference-who-configures-what) | Who configures what |
| [Quality Gates](./Advanced-Practices-Addendum.md#quality-gates-with-thresholds) | Threshold-based quality metrics |
| [Pre-commit Stages](./Advanced-Practices-Addendum.md#multi-stage-pre-commit-hooks) | Multi-tier commit validation |

---

## Advanced Practices

The [Advanced Practices Addendum](./Advanced-Practices-Addendum.md) documents patterns from production AI-native codebases:

### Quality Gates with Thresholds
Beyond pass/fail — quantitative limits like `as any` ≤30, file size ≤500 lines

### Distributed Agent Documentation
Per-directory CLAUDE.md files for context-specific agent guidance

### Product Philosophy
CORE-PRINCIPLES.md documenting **why** decisions are made

### Multi-Stage Pre-commit
Tiered hooks: blocking checks, warnings, auto-regeneration, reminders

### Structured Onboarding
Day-by-day guides with checklists for Week 1 productivity

### Project CLI
Custom CLI tools for standardized operations (`ferni deploy`, `ferni quality`)

---

## Contributing

Contributions welcome! Please:
1. Open an issue to discuss proposed changes
2. Submit PRs with clear descriptions
3. Follow existing document structure

---

## License

MIT License - See [LICENSE](./LICENSE) for details.

---

*Built for the age of AI-assisted development* 🤖
