# AI-Ready Codebase Maturity Model

A framework for evaluating and improving how well a codebase supports autonomous AI-assisted development.

---

## Executive Summary

The AI-Ready Codebase Maturity Model (ARCMM) measures how prepared a repository is for AI agent collaboration. Poor feedback loops, missing documentation, or lack of tooling cause agents to waste cycles on preventable errors. This model identifies gaps and prioritizes fixes.

**Key Metrics**:
- **81 binary criteria** across 9 technical pillars
- **5 maturity levels** with progressive agent capabilities
- **80% threshold** per level for advancement
- **Cumulative progression** (must pass all previous levels)

---

## Maturity Levels at a Glance

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  L5 ████████████████████████████████████████████████  OPTIMIZED            │
│     Full autonomous capability • End-to-end development                     │
│     Criteria: 7                                                             │
│                                                                             │
│  L4 ██████████████████████████████████████  MEASURED                       │
│     Comprehensive automation • Complex features                             │
│     Criteria: 16                                                            │
│                                                                             │
│  L3 ████████████████████████████  STANDARDIZED                             │
│     Production-ready for agents • Routine maintenance                       │
│     Criteria: 26                                                            │
│                                                                             │
│  L2 ██████████████████  MANAGED                                            │
│     Basic CI/CD and testing • Simple, well-defined tasks                    │
│     Criteria: 21                                                            │
│                                                                             │
│  L1 ██████████  INITIAL                                                    │
│     Basic version control • Manual assistance only                          │
│     Criteria: 10                                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Level Progression Rules

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         LEVEL ACHIEVEMENT RULES                            │
├────────────────────────────────────────────────────────────────────────────┤
│  1. Pass ≥80% of criteria at level N                                      │
│  2. Pass ≥80% of ALL previous levels (cumulative)                         │
│  3. Binary criteria only (pass/fail, no partial credit)                   │
│  4. Skipped criteria are excluded from calculation                        │
└────────────────────────────────────────────────────────────────────────────┘
```

**Calculating Scores**:
```
Pass Rate = (Passed Criteria) / (Total Applicable Criteria) × 100%

Level = Highest level where (this level ≥ 80%) AND (all lower levels ≥ 80%)
```

---

## Level 1: Initial

> **Status**: Basic version control
> **Agent Capability**: Manual assistance only

### What Agents Can Do
- Read and understand code
- Make simple edits with manual verification
- Cannot reliably validate their own changes

### What's Missing
Without L1, agents operate blind—no way to verify builds, run tests, or ensure code quality.

### Criteria (10 total, need 8 to pass)

| Criterion | Pillar | Detection | Impact When Missing |
|-----------|--------|-----------|---------------------|
| `formatter` | Style & Validation | Prettier, Black, Ruff format, gofmt config exists | Agent submits code with formatting issues, waits for CI, fixes blindly |
| `lint_config` | Style & Validation | ESLint, Ruff, golangci-lint configured | Style inconsistencies accumulate, harder to review |
| `type_check` | Style & Validation | TypeScript strict, mypy, Go (static by default) | Type errors caught late in CI instead of immediately |
| `build_cmd_doc` | Build System | Build commands documented in README/AGENTS.md | Agent doesn't know how to build |
| `deps_pinned` | Build System | Lockfile exists (package-lock.json, uv.lock, go.sum) | Non-reproducible builds |
| `vcs_cli_tools` | Build System | gh/glab CLI authenticated | Can't interact with PRs/issues |
| `unit_tests_exist` | Testing | Test files present (*_test.*, *.spec.*) | No way to verify basic correctness |
| `unit_tests_runnable` | Testing | Test command documented and works | Agent can't run tests |
| `readme` | Documentation | README.md exists with setup instructions | Agent doesn't know project basics |
| `gitignore_comprehensive` | Security | .gitignore excludes secrets, build artifacts | Sensitive files committed |

### L1 → L2 Quick Wins
- Add pre-commit hooks
- Document setup commands
- Add AGENTS.md

---

## Level 2: Managed

> **Status**: Basic CI/CD and testing
> **Agent Capability**: Simple, well-defined tasks

### What Agents Can Do
- Fix simple, well-scoped bugs
- Make straightforward changes with fast feedback
- Run tests and verify basic correctness

### What's Missing
Without L2, feedback loops are too slow. Agents wait minutes for CI instead of seconds for local checks.

### Criteria (21 total, need 17 to pass)

| Criterion | Pillar | Detection | Impact When Missing |
|-----------|--------|-----------|---------------------|
| `strict_typing` | Style & Validation | TypeScript strict:true, mypy strict=true | Partial typing allows bugs to slip through |
| `pre_commit_hooks` | Style & Validation | .pre-commit-config.yaml or Husky config | Checks run in CI instead of locally, slower feedback |
| `naming_consistency` | Style & Validation | Linter rules or documented conventions | Inconsistent names make codebase harder to navigate |
| `large_file_detection` | Style & Validation | Git LFS, pre-commit check-added-large-files | Large files bloat repository, slow clones |
| `fast_ci_feedback` | Build System | CI completes in <10 minutes | Agent waits too long for feedback |
| `single_command_setup` | Build System | One command to set up dev environment | Agent can't bootstrap quickly |
| `release_automation` | Build System | Automated release workflow exists | Manual releases slow deployment |
| `deployment_frequency` | Build System | Regular releases (weekly+) | Infrequent deploys signal process issues |
| `test_naming_conventions` | Testing | Consistent test file naming | Tests hard to find |
| `test_isolation` | Testing | Tests can run in parallel | Slow test runs |
| `agents_md` | Documentation | AGENTS.md or CLAUDE.md exists | Agent lacks operational guidance |
| `documentation_freshness` | Documentation | Key docs updated in last 180 days | Stale docs mislead agent |
| `env_template` | Dev Environment | .env.example or documented env vars | Agent guesses at configuration |
| `structured_logging` | Observability | Logging library with structured output | Logs hard to parse |
| `code_quality_metrics` | Observability | Coverage reporting in CI | No visibility into code quality |
| `secrets_management` | Security | GitHub secrets, vault, cloud secrets | Hardcoded secrets |
| `codeowners` | Security | CODEOWNERS file exists | No clear ownership |
| `branch_protection` | Security | Protected main branch | Unreviewed changes to main |
| `issue_templates` | Task Discovery | .github/ISSUE_TEMPLATE/ exists | Inconsistent issue quality |
| `issue_labeling_system` | Task Discovery | Consistent labels on issues | Issues hard to categorize |
| `pr_templates` | Task Discovery | pull_request_template.md exists | PRs lack context |

### L2 → L3 Quick Wins
- Add integration tests
- Set up devcontainer
- Configure automated reviews

---

## Level 3: Standardized

> **Status**: Production-ready for agents
> **Agent Capability**: Routine maintenance

### What Agents Can Do
- Bug fixes and routine maintenance
- Test additions and documentation updates
- Dependency upgrades with confidence
- Feature work with clear specifications

### What's Missing
Without L3, agents struggle with complex tasks and can't understand system architecture.

### Example Repositories at L3
- FastAPI
- GitHub CLI
- pytest

### Criteria (26 total, need 21 to pass)

| Criterion | Pillar | Detection | Impact When Missing |
|-----------|--------|-----------|---------------------|
| `code_modularization` | Style & Validation | import-linter, Nx boundaries, Bazel modules | Architecture degrades over time |
| `cyclomatic_complexity` | Style & Validation | gocyclo, lizard, radon, SonarQube | Complex functions harder to understand and modify |
| `dead_code_detection` | Style & Validation | vulture, knip, deadcode in CI | Unused code clutters codebase |
| `duplicate_code_detection` | Style & Validation | jscpd, PMD CPD, SonarQube | Duplicated code increases maintenance burden |
| `release_notes_automation` | Build System | Auto-generated changelogs/release notes | Manual release notes are error-prone |
| `agentic_development` | Build System | AI agent commits visible in history | No prior agent integration |
| `automated_pr_review` | Build System | Danger.js, automated review bots | Reviews require human intervention |
| `feature_flag_infrastructure` | Build System | LaunchDarkly, Statsig, Unleash, custom system | Hard to ship incrementally |
| `integration_tests_exist` | Testing | E2E/integration test directory | Only unit-level coverage |
| `test_coverage_thresholds` | Testing | Coverage enforcement in CI | Coverage drifts down |
| `api_schema_docs` | Documentation | OpenAPI spec, GraphQL schema, or API docs | Agent must reverse-engineer APIs |
| `automated_doc_generation` | Documentation | Doc generation in CI | Docs drift from code |
| `service_flow_documented` | Documentation | Architecture diagrams (mermaid, PlantUML) | Agent lacks system context |
| `skills` | Documentation | Skills directory (.claude/skills/, .factory/skills/) | No specialized agent instructions |
| `devcontainer` | Dev Environment | .devcontainer/devcontainer.json exists | Environment setup is manual |
| `devcontainer_runnable` | Dev Environment | Devcontainer builds and works | Devcontainer is broken |
| `database_schema` | Dev Environment | Schema files or migration directory | Database structure undocumented |
| `local_services_setup` | Dev Environment | docker-compose.yml for dependencies | External services need manual setup |
| `error_tracking_contextualized` | Observability | Sentry, Bugsnag with context | Errors lack context for debugging |
| `distributed_tracing` | Observability | OpenTelemetry, trace IDs | Can't trace requests across services |
| `metrics_collection` | Observability | Prometheus, Datadog, or custom metrics | No runtime visibility |
| `health_checks` | Observability | Health/readiness endpoints | Can't verify service status |
| `dependency_update_automation` | Security | Dependabot, Renovate configured | Dependencies go stale |
| `log_scrubbing` | Security | Log sanitization for PII | Sensitive data in logs |
| `pii_handling` | Security | PII redaction mechanisms | PII exposure risk |
| `backlog_health` | Task Discovery | Issues have descriptive titles, labels | Unclear what to work on |

### L3 → L4 Quick Wins
- Add complexity analysis
- Set up flaky test detection
- Enable security scanning

---

## Level 4: Measured

> **Status**: Comprehensive automation
> **Agent Capability**: Complex features

### What Agents Can Do
- Complex multi-file refactors
- Performance optimization with data
- Architecture improvements
- Security hardening

### Example Repositories at L4
- CockroachDB
- Temporal

### Criteria (16 total, need 13 to pass)

| Criterion | Pillar | Detection | Impact When Missing |
|-----------|--------|-----------|---------------------|
| `tech_debt_tracking` | Style & Validation | TODO scanner, SonarQube, linter TODO rules | Tech debt accumulates without visibility |
| `n_plus_one_detection` | Style & Validation | nplusone, bullet gem, query analyzer | Performance issues in database queries |
| `build_performance_tracking` | Build System | Build caching, timing metrics | Build times creep up unnoticed |
| `heavy_dependency_detection` | Build System | Bundle size analysis (webpack-bundle-analyzer) | Bundle bloat goes unnoticed |
| `unused_dependencies_detection` | Build System | depcheck, deptry in CI | Bloated dependency tree |
| `dead_feature_flag_detection` | Build System | Stale flag detection tooling | Abandoned flags clutter code |
| `monorepo_tooling` | Build System | Nx, Turborepo, Bazel for monorepos | Cross-package changes are error-prone |
| `version_drift_detection` | Build System | Version consistency checks | Packages diverge silently |
| `flaky_test_detection` | Testing | Test retry, quarantine, or tracking | Flaky tests erode trust |
| `test_performance_tracking` | Testing | Test timing metrics | Slow tests accumulate |
| `agents_md_validation` | Documentation | CI validates AGENTS.md commands work | AGENTS.md becomes stale |
| `profiling_instrumentation` | Observability | CPU/memory profiling tools | Performance issues hard to diagnose |
| `alerting_configured` | Observability | PagerDuty, OpsGenie, alert rules | Issues discovered late |
| `deployment_observability` | Observability | Deploy tracking, dashboards | Can't correlate issues to deploys |
| `runbooks_documented` | Observability | Runbooks directory or linked docs | No guidance for incident response |
| `automated_security_review` | Security | CodeQL, Snyk, SonarQube in CI | Security issues caught late |
| `secret_scanning` | Security | GitHub secret scanning enabled | Leaked credentials |

---

## Level 5: Optimized

> **Status**: Full autonomous capability
> **Agent Capability**: End-to-end development

### What Agents Can Do
- Full feature development with minimal oversight
- Incident response and remediation
- Autonomous triage and prioritization
- Continuous improvement of the codebase itself

### What L5 Looks Like
Very few repositories achieve L5. It requires mature DevOps, comprehensive observability, and sophisticated automation.

### Criteria (7 total, need 6 to pass)

| Criterion | Pillar | Detection | Impact When Missing |
|-----------|--------|-----------|---------------------|
| `progressive_rollout` | Build System | Canary deploys, gradual rollouts | All-or-nothing deployments are risky |
| `rollback_automation` | Build System | One-click rollback capability | Slow recovery from bad deploys |
| `circuit_breakers` | Observability | Resilience patterns implemented | Cascading failures |
| `dast_scanning` | Security | Dynamic security testing | Runtime vulnerabilities missed |
| `privacy_compliance` | Security | GDPR/privacy tooling | Compliance gaps |
| `error_to_insight_pipeline` | Task Discovery | Sentry-GitHub issue creation automation | Errors don't become actionable issues |
| `product_analytics_instrumentation` | Task Discovery | Mixpanel, Amplitude, PostHog, Heap | No user behavior data to inform decisions |

---

## The Nine Pillars

### Pillar Summary

| # | Pillar | L1 | L2 | L3 | L4 | L5 | Total |
|---|--------|:--:|:--:|:--:|:--:|:--:|:-----:|
| 1 | Style & Validation | 3 | 4 | 4 | 2 | 0 | **13** |
| 2 | Build System | 3 | 4 | 4 | 8 | 2 | **21** |
| 3 | Testing | 2 | 2 | 2 | 2 | 0 | **8** |
| 4 | Documentation | 1 | 2 | 4 | 1 | 0 | **8** |
| 5 | Dev Environment | 0 | 1 | 4 | 0 | 0 | **5** |
| 6 | Debugging & Observability | 0 | 2 | 4 | 4 | 1 | **11** |
| 7 | Security | 1 | 3 | 3 | 2 | 2 | **11** |
| 8 | Task Discovery | 0 | 3 | 1 | 0 | 2 | **6** |
| **Total** | | **10** | **21** | **26** | **16** | **7** | **81** |

### Pillar Descriptions

#### 1. Style & Validation
Automated tools that catch bugs instantly. Without them, agents waste cycles on syntax errors and style drift.

#### 2. Build System
Fast, reliable builds enable rapid iteration. Slow CI kills agent productivity.

#### 3. Testing
Tests verify that changes work. Without them, agents can't validate their own work.

#### 4. Documentation
Documentation tells the agent what it needs to know. Missing docs mean wasted exploration.

#### 5. Dev Environment
Reproducible environments prevent "works on my machine" issues.

#### 6. Debugging & Observability
When things go wrong, observability helps diagnose issues quickly.

#### 7. Security
Security criteria protect the codebase and data.

#### 8. Task Discovery
Structured task management helps agents find and understand work.

---

## Complete Criteria Reference

### Style & Validation (13 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `formatter` | 1 | Prettier, Black, Ruff format, gofmt config exists | Agent submits code with formatting issues, waits for CI, fixes blindly |
| `lint_config` | 1 | ESLint, Ruff, golangci-lint configured | Style inconsistencies accumulate, harder to review |
| `type_check` | 1 | TypeScript strict, mypy, Go (static by default) | Type errors caught late in CI instead of immediately |
| `strict_typing` | 2 | TypeScript strict:true, mypy strict=true | Partial typing allows bugs to slip through |
| `pre_commit_hooks` | 2 | .pre-commit-config.yaml or Husky config | Checks run in CI instead of locally, slower feedback |
| `naming_consistency` | 2 | Linter rules or documented conventions | Inconsistent names make codebase harder to navigate |
| `large_file_detection` | 2 | Git LFS, pre-commit check-added-large-files | Large files bloat repository, slow clones |
| `code_modularization` | 3 | import-linter, Nx boundaries, Bazel modules | Architecture degrades over time |
| `cyclomatic_complexity` | 3 | gocyclo, lizard, radon, SonarQube | Complex functions harder to understand and modify |
| `dead_code_detection` | 3 | vulture, knip, deadcode in CI | Unused code clutters codebase |
| `duplicate_code_detection` | 3 | jscpd, PMD CPD, SonarQube | Duplicated code increases maintenance burden |
| `tech_debt_tracking` | 4 | TODO scanner, SonarQube, linter TODO rules | Tech debt accumulates without visibility |
| `n_plus_one_detection` | 4 | nplusone, bullet gem, query analyzer | Performance issues in database queries |

### Build System (21 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `build_cmd_doc` | 1 | Build commands documented in README/AGENTS.md | Agent doesn't know how to build |
| `deps_pinned` | 1 | Lockfile exists (package-lock.json, uv.lock, go.sum) | Non-reproducible builds |
| `vcs_cli_tools` | 1 | gh/glab CLI authenticated | Can't interact with PRs/issues |
| `fast_ci_feedback` | 2 | CI completes in <10 minutes | Agent waits too long for feedback |
| `single_command_setup` | 2 | One command to set up dev environment | Agent can't bootstrap quickly |
| `release_automation` | 2 | Automated release workflow exists | Manual releases slow deployment |
| `deployment_frequency` | 2 | Regular releases (weekly+) | Infrequent deploys signal process issues |
| `release_notes_automation` | 3 | Auto-generated changelogs/release notes | Manual release notes are error-prone |
| `agentic_development` | 3 | AI agent commits visible in history | No prior agent integration |
| `automated_pr_review` | 3 | Danger.js, automated review bots | Reviews require human intervention |
| `feature_flag_infrastructure` | 3 | LaunchDarkly, Statsig, Unleash, custom system | Hard to ship incrementally |
| `build_performance_tracking` | 4 | Build caching, timing metrics | Build times creep up unnoticed |
| `heavy_dependency_detection` | 4 | Bundle size analysis (webpack-bundle-analyzer) | Bundle bloat goes unnoticed |
| `unused_dependencies_detection` | 4 | depcheck, deptry in CI | Bloated dependency tree |
| `dead_feature_flag_detection` | 4 | Stale flag detection tooling | Abandoned flags clutter code |
| `monorepo_tooling` | 4 | Nx, Turborepo, Bazel for monorepos | Cross-package changes are error-prone |
| `version_drift_detection` | 4 | Version consistency checks | Packages diverge silently |
| `progressive_rollout` | 5 | Canary deploys, gradual rollouts | All-or-nothing deployments are risky |
| `rollback_automation` | 5 | One-click rollback capability | Slow recovery from bad deploys |

### Testing (8 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `unit_tests_exist` | 1 | Test files present (*_test.*, *.spec.*) | No way to verify basic correctness |
| `unit_tests_runnable` | 1 | Test command documented and works | Agent can't run tests |
| `test_naming_conventions` | 2 | Consistent test file naming | Tests hard to find |
| `test_isolation` | 2 | Tests can run in parallel | Slow test runs |
| `integration_tests_exist` | 3 | E2E/integration test directory | Only unit-level coverage |
| `test_coverage_thresholds` | 3 | Coverage enforcement in CI | Coverage drifts down |
| `flaky_test_detection` | 4 | Test retry, quarantine, or tracking | Flaky tests erode trust |
| `test_performance_tracking` | 4 | Test timing metrics | Slow tests accumulate |

### Documentation (8 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `readme` | 1 | README.md exists with setup instructions | Agent doesn't know project basics |
| `agents_md` | 2 | AGENTS.md or CLAUDE.md exists | Agent lacks operational guidance |
| `documentation_freshness` | 2 | Key docs updated in last 180 days | Stale docs mislead agent |
| `api_schema_docs` | 3 | OpenAPI spec, GraphQL schema, or API docs | Agent must reverse-engineer APIs |
| `automated_doc_generation` | 3 | Doc generation in CI | Docs drift from code |
| `service_flow_documented` | 3 | Architecture diagrams (mermaid, PlantUML) | Agent lacks system context |
| `skills` | 3 | Skills directory (.claude/skills/, .factory/skills/) | No specialized agent instructions |
| `agents_md_validation` | 4 | CI validates AGENTS.md commands work | AGENTS.md becomes stale |

### Dev Environment (5 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `env_template` | 2 | .env.example or documented env vars | Agent guesses at configuration |
| `devcontainer` | 3 | .devcontainer/devcontainer.json exists | Environment setup is manual |
| `devcontainer_runnable` | 3 | Devcontainer builds and works | Devcontainer is broken |
| `database_schema` | 3 | Schema files or migration directory | Database structure undocumented |
| `local_services_setup` | 3 | docker-compose.yml for dependencies | External services need manual setup |

### Debugging & Observability (11 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `structured_logging` | 2 | Logging library with structured output | Logs hard to parse |
| `code_quality_metrics` | 2 | Coverage reporting in CI | No visibility into code quality |
| `error_tracking_contextualized` | 3 | Sentry, Bugsnag with context | Errors lack context for debugging |
| `distributed_tracing` | 3 | OpenTelemetry, trace IDs | Can't trace requests across services |
| `metrics_collection` | 3 | Prometheus, Datadog, or custom metrics | No runtime visibility |
| `health_checks` | 3 | Health/readiness endpoints | Can't verify service status |
| `profiling_instrumentation` | 4 | CPU/memory profiling tools | Performance issues hard to diagnose |
| `alerting_configured` | 4 | PagerDuty, OpsGenie, alert rules | Issues discovered late |
| `deployment_observability` | 4 | Deploy tracking, dashboards | Can't correlate issues to deploys |
| `runbooks_documented` | 4 | Runbooks directory or linked docs | No guidance for incident response |
| `circuit_breakers` | 5 | Resilience patterns implemented | Cascading failures |

### Security (11 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `gitignore_comprehensive` | 1 | .gitignore excludes secrets, build artifacts | Sensitive files committed |
| `secrets_management` | 2 | GitHub secrets, vault, cloud secrets | Hardcoded secrets |
| `codeowners` | 2 | CODEOWNERS file exists | No clear ownership |
| `branch_protection` | 2 | Protected main branch | Unreviewed changes to main |
| `dependency_update_automation` | 3 | Dependabot, Renovate configured | Dependencies go stale |
| `log_scrubbing` | 3 | Log sanitization for PII | Sensitive data in logs |
| `pii_handling` | 3 | PII redaction mechanisms | PII exposure risk |
| `automated_security_review` | 4 | CodeQL, Snyk, SonarQube in CI | Security issues caught late |
| `secret_scanning` | 4 | GitHub secret scanning enabled | Leaked credentials |
| `dast_scanning` | 5 | Dynamic security testing | Runtime vulnerabilities missed |
| `privacy_compliance` | 5 | GDPR/privacy tooling | Compliance gaps |

### Task Discovery (6 criteria)

| ID | Level | Detection | Impact |
|----|:-----:|-----------|--------|
| `issue_templates` | 2 | .github/ISSUE_TEMPLATE/ exists | Inconsistent issue quality |
| `issue_labeling_system` | 2 | Consistent labels on issues | Issues hard to categorize |
| `pr_templates` | 2 | pull_request_template.md exists | PRs lack context |
| `backlog_health` | 3 | Issues have descriptive titles, labels | Unclear what to work on |
| `error_to_insight_pipeline` | 5 | Sentry-GitHub issue creation automation | Errors don't become actionable issues |
| `product_analytics_instrumentation` | 5 | Mixpanel, Amplitude, PostHog, Heap | No user behavior data to inform decisions |

---

## Skipped Criteria

Some criteria are automatically skipped based on repository type:

| Repository Type | Skipped Criteria |
|-----------------|------------------|
| **Libraries** | `progressive_rollout`, `health_checks`, deployment-related |
| **CLI tools** | `dast_scanning`, web-specific criteria |
| **Database projects** | `n_plus_one_detection` |
| **Single apps** | `monorepo_tooling`, `version_drift_detection` |

---

## Assessment Report Format

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AI READINESS REPORT                                  │
│                        Repository: my-project                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  OVERALL SCORE: 67% (54/81 criteria passed)                                │
│  MATURITY LEVEL: L2 (Managed)                                              │
│                                                                             │
│  Level Progress:                                                            │
│  L1 [████████████████████] 100% ✓                                          │
│  L2 [████████████████░░░░]  85% ✓                                          │
│  L3 [████████░░░░░░░░░░░░]  42%                                            │
│  L4 [████░░░░░░░░░░░░░░░░]  25%                                            │
│  L5 [░░░░░░░░░░░░░░░░░░░░]   0%                                            │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  TOP STRENGTHS                                                              │
│  ✓ Style & Validation: 11/13 (85%)                                         │
│  ✓ Testing: 7/8 (88%)                                                      │
│  ✓ Documentation: 6/8 (75%)                                                │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  PRIORITY IMPROVEMENTS                                                      │
│  1. [L3] Add devcontainer configuration                                    │
│  2. [L3] Set up integration tests                                          │
│  3. [L3] Configure dependency update automation                            │
│  4. [L3] Add architecture documentation                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Priority Order for Improvement

1. **Fix L1 failures first**: These block basic agent operation
2. **Then L2**: Enable fast feedback loops
3. **Aim for L3**: Production-ready target for most teams
4. **L4+ is optimization**: Nice to have, not essential

### Organization Metrics

```
Org Level = floor(average of all repository levels)

Key Metric = % of active repos at L3+
```

---

## AGENTS.md Template

Critical for L2+ achievement:

```markdown
# AGENTS.md

## Quick Start
```bash
# One command to run the project
make dev
```

## Commands
| Command | Purpose |
|---------|---------|
| `make dev` | Start development server |
| `make test` | Run all tests |
| `make lint` | Run linters |
| `make build` | Production build |

## Architecture
[Brief description of key components and their relationships]

## Common Tasks

### Adding a new API endpoint
1. Create route in `src/routes/`
2. Add handler in `src/handlers/`
3. Add tests in `tests/api/`
4. Update OpenAPI spec

### Fixing a bug
1. Write failing test
2. Fix implementation
3. Verify tests pass
4. Update changelog

## Conventions
- File naming: kebab-case for files, PascalCase for components
- Error handling: Use Result types, never throw
- Tests: One test file per source file, co-located

## Gotchas
- Database migrations must be backwards-compatible
- Feature flags required for user-facing changes
- CI caches node_modules, clear if seeing stale deps
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | 2025-01 | Complete rewrite with 81 criteria |
| 1.0.0 | 2024-12 | Initial model release |

---

*AI-Ready Codebase Maturity Model v2.0.0*
