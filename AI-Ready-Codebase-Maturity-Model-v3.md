# AI-Ready Codebase Maturity Model v3

A framework for evaluating codebase readiness for **multi-agent, full-SDLC AI collaboration**.

---

## What's New in v3

This version expands the model to address the emerging multi-agent development paradigm:

| Change | Description |
|--------|-------------|
| **New Pillar: Agent Orchestration** | Multi-agent coordination, handoffs, and collaboration |
| **New Pillar: Agent Infrastructure** | GitHub Actions AI, custom agents, agent runners |
| **Expanded: SDLC Coverage** | Agents across planning → coding → testing → deploy → monitor |
| **New: Isolation Criteria** | Git worktrees, concurrent agent sessions |
| **New: Context Portability** | Agent handoffs, session continuity |

**Criteria Count**: 81 → **117 criteria** across **11 pillars**

---

## The Multi-Agent Landscape

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AGENT ORCHESTRATION                               │
│                                                                             │
│    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐           │
│    │  LOCAL   │◄──►│BACKGROUND│◄──►│  CLOUD   │◄──►│  CUSTOM  │           │
│    │  AGENT   │    │  AGENT   │    │  AGENT   │    │  AGENT   │           │
│    └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘           │
│         │               │               │               │                  │
│         └───────────────┴───────────────┴───────────────┘                  │
│                                   │                                        │
│                         ┌─────────▼─────────┐                              │
│                         │    CODEBASE       │                              │
│                         │  (Git Worktrees)  │                              │
│                         └───────────────────┘                              │
│                                                                             │
│  SDLC COVERAGE:                                                            │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐       │
│  │ PLAN   │►│ CODE   │►│ TEST   │►│ REVIEW │►│ DEPLOY │►│MONITOR │       │
│  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ └────────┘       │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Maturity Levels (Updated)

| Level | Name | Single-Agent Capability | Multi-Agent Capability |
|:-----:|------|-------------------------|------------------------|
| **L1** | Initial | Manual assistance only | N/A |
| **L2** | Managed | Simple, well-defined tasks | Sequential agent handoffs |
| **L3** | Standardized | Routine maintenance | Parallel agents with isolation |
| **L4** | Measured | Complex features | Orchestrated multi-agent workflows |
| **L5** | Optimized | End-to-end development | Autonomous agent swarms |

---

## The Eleven Pillars

### Original Pillars (Updated)

| # | Pillar | Criteria | Changes |
|---|--------|:--------:|---------|
| 1 | Style & Validation | 13 | — |
| 2 | Build System | 21 | +2 agent-aware build criteria |
| 3 | Testing | 8 | +3 agent testing criteria |
| 4 | Documentation | 8 | +4 multi-agent doc criteria |
| 5 | Dev Environment | 5 | +3 agent workspace criteria |
| 6 | Debugging & Observability | 11 | +2 agent observability |
| 7 | Security | 11 | +3 agent security criteria |
| 8 | Task Discovery | 6 | +2 agent task criteria |
| 9 | Product & Analytics | 2 | (merged into Task Discovery) |

### New Pillars

| # | Pillar | Criteria | Purpose |
|---|--------|:--------:|---------|
| 10 | **Agent Orchestration** | 14 | Multi-agent coordination, handoffs, collaboration |
| 11 | **Agent Infrastructure** | 12 | GitHub AI, custom agents, runners, execution contexts |

---

## NEW: Pillar 10 — Agent Orchestration

Coordinates multiple agents working on the same codebase, handling handoffs, conflicts, and collaboration.

### Why It Matters

Without orchestration, multiple agents:
- Overwrite each other's changes
- Duplicate work
- Create merge conflicts
- Lose context during handoffs

### Criteria

| Criterion | Level | Detection | Impact When Missing |
|-----------|:-----:|-----------|---------------------|
| `worktree_support` | 2 | Git worktree configuration documented | Agents can't work in isolation |
| `branch_strategy_documented` | 2 | Branch naming conventions in AGENTS.md | Agents create conflicting branches |
| `concurrent_session_safe` | 3 | Lockfiles, atomic operations | Race conditions in shared state |
| `agent_handoff_protocol` | 3 | Documented handoff procedures | Context lost between agents |
| `context_serialization` | 3 | Session state can be exported/imported | Can't continue work across agents |
| `task_decomposition_schema` | 3 | Structured task breakdown format | Large tasks can't be parallelized |
| `agent_communication_channel` | 4 | Shared context (files, issues, PRs) | Agents work in silos |
| `conflict_resolution_rules` | 4 | Merge strategy documentation | Manual conflict resolution needed |
| `work_deduplication` | 4 | Task assignment tracking | Multiple agents do same work |
| `progress_synchronization` | 4 | Shared progress tracking | No visibility into parallel work |
| `agent_specialization_map` | 4 | Which agents handle which tasks | Wrong agent assigned to task |
| `orchestrator_integration` | 5 | Agent HQ, custom orchestrator | No central coordination |
| `swarm_coordination` | 5 | Multi-agent swarm protocols | Agents can't self-organize |
| `autonomous_task_allocation` | 5 | AI-driven task distribution | Manual task assignment required |

---

## NEW: Pillar 11 — Agent Infrastructure

The execution environments, runners, and platforms where agents operate.

### Why It Matters

Agents need:
- Secure execution environments
- Access to tools and APIs
- Resource management
- Lifecycle management

### Criteria

| Criterion | Level | Detection | Impact When Missing |
|-----------|:-----:|-----------|---------------------|
| `github_mcp_server` | 2 | MCP server configuration for GitHub | Agents can't access GitHub directly |
| `agent_authentication` | 2 | Secure agent credentials management | Agents lack API access |
| `custom_agent_config` | 3 | .vscode/settings.json with agent config | No custom agent support |
| `agent_tool_manifest` | 3 | MCP tool definitions | Agents lack specialized tools |
| `background_agent_support` | 3 | Background execution configured | Agents block on long tasks |
| `agent_resource_limits` | 3 | Token/time/cost limits defined | Runaway agent costs |
| `agent_runner_config` | 4 | GitHub Actions AI runner setup | No CI/CD agent integration |
| `agent_workflow_templates` | 4 | Reusable agent workflow definitions | Repeated workflow setup |
| `cloud_agent_integration` | 4 | Remote agent execution configured | Local-only execution |
| `agent_sandbox_isolation` | 4 | Sandboxed execution environments | Security risks |
| `agent_lifecycle_hooks` | 5 | Pre/post agent execution hooks | No custom integration points |
| `agent_fleet_management` | 5 | Multi-agent deployment and scaling | Can't scale agent capacity |

---

## Updated Criteria: Existing Pillars

### Documentation (Updated)

New multi-agent documentation criteria:

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `multi_agent_workflows` | 3 | Documented agent collaboration patterns | Agents don't know how to collaborate |
| `agent_capabilities_matrix` | 3 | Which agents can do what | Wrong agent selection |
| `handoff_runbooks` | 4 | Step-by-step agent transition guides | Context lost in handoffs |
| `agent_decision_tree` | 4 | When to use which agent type | Suboptimal agent selection |

### Dev Environment (Updated)

New agent workspace criteria:

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `worktree_templates` | 3 | Pre-configured worktree setup | Manual worktree creation |
| `agent_workspace_isolation` | 3 | Separate agent working directories | File conflicts between agents |
| `shared_cache_config` | 4 | Shared build/dependency caches | Duplicate downloads per agent |

### Testing (Updated)

New agent testing criteria:

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `agent_change_validation` | 3 | Specific tests for agent-generated code | Agent errors undetected |
| `concurrent_test_safety` | 4 | Tests can run in parallel across worktrees | Test conflicts |
| `agent_regression_suite` | 4 | Tests for common agent failure modes | Repeated agent mistakes |

### Security (Updated)

New agent security criteria:

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `agent_permission_scope` | 3 | Defined agent access boundaries | Overprivileged agents |
| `agent_audit_logging` | 4 | Log all agent actions | No accountability |
| `agent_credential_rotation` | 4 | Automated credential refresh | Stale credentials |

### Observability (Updated)

New agent observability criteria:

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `agent_session_tracing` | 4 | Trace agent decisions and actions | Can't debug agent behavior |
| `multi_agent_dashboards` | 5 | Visibility into all active agents | No fleet visibility |

---

## SDLC Agent Coverage Matrix

How agents participate across the software development lifecycle:

| SDLC Phase | Agent Types | Key Criteria | Level |
|------------|-------------|--------------|:-----:|
| **Planning** | Planning agents, triage bots | `issue_templates`, `backlog_health`, `task_decomposition_schema` | L2-L3 |
| **Coding** | Copilot, Claude, local agents | `agents_md`, `devcontainer`, `worktree_support` | L2-L3 |
| **Testing** | Test generation, mutation | `agent_change_validation`, `integration_tests_exist` | L3 |
| **Review** | PR review agents | `automated_pr_review`, `agent_audit_logging` | L3-L4 |
| **Deploy** | Release agents | `progressive_rollout`, `rollback_automation` | L4-L5 |
| **Monitor** | Incident agents, triage | `error_to_insight_pipeline`, `alerting_configured` | L4-L5 |

### SDLC Coverage Score

New metric: **SDLC Agent Coverage**

```
SDLC Coverage = (Phases with agent criteria passing) / 6 × 100%

Target: ≥80% coverage for L4+ repositories
```

---

## GitHub Agent Ecosystem

### GitHub Actions AI Runners

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `actions_ai_runner` | 4 | AI-powered runner configuration | No AI in CI/CD |
| `copilot_workspace_integration` | 4 | Copilot Workspace for PRs | Manual PR creation |
| `agent_triggered_workflows` | 4 | Workflows that invoke agents | Agents can't trigger automation |
| `workflow_agent_handoff` | 5 | CI/CD to agent transitions | No continuous agent loops |

### GitHub Copilot Extensions

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `copilot_extensions_config` | 3 | Custom Copilot extensions | Limited Copilot capabilities |
| `copilot_skills_defined` | 3 | .github/copilot/skills/ | No reusable skills |
| `copilot_instructions` | 2 | .github/copilot-instructions.md | Copilot lacks context |

### GitHub MCP Integration

| Criterion | Level | Detection | Impact |
|-----------|:-----:|-----------|--------|
| `mcp_github_server` | 2 | MCP GitHub server enabled | Agents can't access GitHub |
| `mcp_tool_restrictions` | 3 | Read-only or scoped tools | Overprivileged agent access |
| `mcp_custom_servers` | 4 | Additional MCP servers configured | Limited tool ecosystem |

---

## Multi-Agent Workflow Patterns

### Pattern 1: Sequential Handoff

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Agent A   │───►│   Agent B   │───►│   Agent C   │
│  (Planning) │    │  (Coding)   │    │  (Testing)  │
└─────────────┘    └─────────────┘    └─────────────┘
     Context preserved via session export/import
```

**Required Criteria**: `agent_handoff_protocol`, `context_serialization`

### Pattern 2: Parallel Isolation

```
                    ┌─────────────┐
                    │  Worktree A │
              ┌────►│   Agent 1   │
              │     └─────────────┘
┌──────────┐  │     ┌─────────────┐
│  Main    │──┼────►│  Worktree B │
│  Branch  │  │     │   Agent 2   │
└──────────┘  │     └─────────────┘
              │     ┌─────────────┐
              └────►│  Worktree C │
                    │   Agent 3   │
                    └─────────────┘
```

**Required Criteria**: `worktree_support`, `concurrent_session_safe`, `agent_workspace_isolation`

### Pattern 3: Orchestrated Swarm

```
                ┌─────────────────┐
                │   ORCHESTRATOR  │
                │   (Agent HQ)    │
                └────────┬────────┘
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────▼────┐    ┌────▼────┐    ┌────▼────┐
    │ Worker  │    │ Worker  │    │ Worker  │
    │ Agent 1 │    │ Agent 2 │    │ Agent 3 │
    └─────────┘    └─────────┘    └─────────┘
```

**Required Criteria**: `orchestrator_integration`, `swarm_coordination`, `autonomous_task_allocation`

---

## Updated Scoring

### Criteria by Level

| Level | Original | New | Total | 80% Threshold |
|:-----:|:--------:|:---:|:-----:|:-------------:|
| L1 | 10 | 0 | **10** | 8 |
| L2 | 21 | 5 | **26** | 21 |
| L3 | 26 | 14 | **40** | 32 |
| L4 | 16 | 14 | **30** | 24 |
| L5 | 7 | 4 | **11** | 9 |
| **Total** | 80 | 37 | **117** | — |

### New Composite Scores

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          READINESS SCORES                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SINGLE-AGENT READINESS         MULTI-AGENT READINESS                      │
│  (Original 81 criteria)         (New 36 criteria)                          │
│  ████████████████░░░░ 78%       ████████░░░░░░░░░░░░ 42%                   │
│                                                                             │
│  SDLC COVERAGE                  OVERALL MATURITY                           │
│  (6 phases)                     (Combined)                                  │
│  ████████████░░░░░░░░ 67%       ████████████████░░░░ 72%                   │
│  [Plan][Code][Test][    ]       Level: L3 (Standardized)                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Remediation Roadmap

### Phase 1: Single-Agent Foundation (L1-L2)

| Priority | Action | Criteria |
|:--------:|--------|----------|
| 1 | Add AGENTS.md | `agents_md` |
| 2 | Configure GitHub MCP | `mcp_github_server` |
| 3 | Add Copilot instructions | `copilot_instructions` |
| 4 | Document branch strategy | `branch_strategy_documented` |
| 5 | Set up worktree support | `worktree_support` |

### Phase 2: Multi-Agent Enablement (L3)

| Priority | Action | Criteria |
|:--------:|--------|----------|
| 1 | Configure background agents | `background_agent_support` |
| 2 | Define agent permissions | `agent_permission_scope` |
| 3 | Create handoff documentation | `agent_handoff_protocol` |
| 4 | Set up workspace isolation | `agent_workspace_isolation` |
| 5 | Add task decomposition schema | `task_decomposition_schema` |

### Phase 3: Orchestration (L4-L5)

| Priority | Action | Criteria |
|:--------:|--------|----------|
| 1 | Integrate Agent HQ | `orchestrator_integration` |
| 2 | Configure agent workflows | `agent_workflow_templates` |
| 3 | Set up agent runners | `agent_runner_config` |
| 4 | Enable fleet management | `agent_fleet_management` |
| 5 | Implement swarm protocols | `swarm_coordination` |

---

## AGENTS.md Template (v3)

Updated template for multi-agent workflows:

```markdown
# AGENTS.md

## Quick Start
```bash
make dev  # Start development server
```

## Agent Configuration

### Supported Agents
| Agent Type | Capabilities | Best For |
|------------|--------------|----------|
| Local (Copilot) | Fast edits, exploration | Small changes, learning |
| Background | Long tasks, parallel work | Feature development |
| Cloud | Heavy compute, CI integration | Large refactors |
| Custom: @reviewer | PR review | Code review |
| Custom: @tester | Test generation | Test coverage |

### Handoff Protocol
When transitioning between agents:
1. Commit or stash current changes
2. Export session context with `/export`
3. In new agent, import with `/import <session-id>`
4. Verify context loaded correctly

### Worktree Usage
For parallel agent work:
```bash
# Create isolated worktree for agent
git worktree add ../my-project-agent-1 -b feature/agent-work

# Agents work in separate directories
# Merge via PR when complete
```

## Commands
| Command | Purpose |
|---------|---------|
| `make dev` | Start development server |
| `make test` | Run all tests |
| `make test-agent` | Run agent-specific test suite |
| `make lint` | Run linters |
| `make build` | Production build |

## Multi-Agent Workflows

### Parallel Feature Development
1. Orchestrator decomposes issue into subtasks
2. Each subtask assigned to worker agent in worktree
3. Workers complete independently
4. PRs created and reviewed (by review agent or human)
5. Orchestrator merges when all pass

### Sequential Pipeline
1. Planning agent creates implementation plan
2. Coding agent implements in background
3. Test agent adds test coverage
4. Review agent checks for issues
5. Human approves final PR

## Task Decomposition Schema
```json
{
  "parent_issue": "PROJ-123",
  "subtasks": [
    {
      "id": "PROJ-123-1",
      "title": "Add database migration",
      "agent_type": "background",
      "estimated_complexity": "low",
      "dependencies": []
    },
    {
      "id": "PROJ-123-2",
      "title": "Implement API endpoint",
      "agent_type": "background",
      "estimated_complexity": "medium",
      "dependencies": ["PROJ-123-1"]
    }
  ]
}
```

## Architecture
[Brief description of key components]

## Conventions
- Branch naming: `agent/<agent-id>/<task-id>`
- Commit prefix: `[agent]` for agent-generated commits
- PR labels: `agent-generated` for automated PRs

## Gotchas
- Always use worktrees for parallel agent work
- Background agents need explicit file save triggers
- Cloud agents have 10-minute timeout by default
- Agent credentials stored in `.env.agent` (gitignored)
```

---

## Assessment Report (v3)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AI READINESS REPORT v3                                   │
│                    Repository: my-project                                   │
│                    Date: 2025-01-28                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  OVERALL MATURITY: L3 (Standardized)                                       │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ SINGLE-AGENT         │ MULTI-AGENT          │ SDLC COVERAGE        │   │
│  │ ████████████████ 82% │ ████████░░░░░░ 45%   │ ████████████░░ 67%   │   │
│  │ ✓ Ready             │ ⚠ Partial            │ ⚠ Gaps in Deploy     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  LEVEL PROGRESS                                                            │
│  L1 [████████████████████] 100% ✓                                         │
│  L2 [████████████████████]  96% ✓                                         │
│  L3 [████████████████░░░░]  82% ✓                                         │
│  L4 [████████░░░░░░░░░░░░]  43%                                           │
│  L5 [██░░░░░░░░░░░░░░░░░░]  18%                                           │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  PILLAR BREAKDOWN                                                          │
│                                                                             │
│  Style & Validation      ████████████████░░░░ 85%                         │
│  Build System            ████████████████░░░░ 81%                         │
│  Testing                 ██████████████░░░░░░ 75%                         │
│  Documentation           ████████████████████ 100%                        │
│  Dev Environment         ████████████████░░░░ 80%                         │
│  Observability           ████████████░░░░░░░░ 64%                         │
│  Security                ██████████████░░░░░░ 73%                         │
│  Task Discovery          ████████████████░░░░ 83%                         │
│  Agent Orchestration     ████████░░░░░░░░░░░░ 43%  ← NEW                  │
│  Agent Infrastructure    ██████░░░░░░░░░░░░░░ 33%  ← NEW                  │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  SDLC PHASE COVERAGE                                                       │
│                                                                             │
│  [✓ Plan] [✓ Code] [✓ Test] [✓ Review] [○ Deploy] [○ Monitor]            │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  PRIORITY IMPROVEMENTS (L4 Unlock)                                         │
│                                                                             │
│  1. [Agent Orchestration] Configure agent handoff protocol                 │
│  2. [Agent Infrastructure] Set up background agent support                 │
│  3. [Agent Infrastructure] Add agent runner configuration                  │
│  4. [Observability] Enable agent session tracing                          │
│  5. [Security] Implement agent audit logging                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 3.0.0 | 2025-01 | Added Agent Orchestration and Infrastructure pillars, SDLC coverage |
| 2.0.0 | 2025-01 | Complete rewrite with 81 criteria |
| 1.0.0 | 2024-12 | Initial model release |

---

*AI-Ready Codebase Maturity Model v3.0.0 — Multi-Agent Edition*
