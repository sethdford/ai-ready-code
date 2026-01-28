# Automated Code Review

Automatically analyze pull requests and code changes to identify bugs, security issues, and code quality problems.

## Overview

Automated code review uses Claude to analyze code changes and provide feedback as inline comments on pull requests, catching issues before they reach production.

## How It Works

1. **Trigger**: Activates on PR events (opened, synchronized, reopened)
2. **Analysis**: Examines diffs and existing code context
3. **Identification**: Flags problematic patterns and issues
4. **Feedback**: Posts targeted comments on affected lines
5. **Approval**: Approves when no issues are detected

## Setup

### Install GitHub App

```bash
# Install Factory GitHub App
claude-code /install-gh-app
```

This command:
- Validates GitHub CLI requirements
- Deploys the Factory GitHub App to your repository
- Enables the Droid Review workflow
- Generates workflow configuration files

### Manual Workflow Setup

Create `.github/workflows/droid-review.yml`:

```yaml
name: Claude Code Review

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

jobs:
  review:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Setup Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          claude-code exec \
            --output json \
            "Review this PR for bugs, security issues, and code quality problems.
             Focus on substantive issues, not style preferences." \
            > review.json

      - name: Post Review Comments
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json'));

            for (const comment of review.comments) {
              await github.rest.pulls.createReviewComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                pull_number: context.issue.number,
                body: comment.body,
                path: comment.path,
                line: comment.line,
                side: 'RIGHT'
              });
            }

            if (review.comments.length === 0) {
              await github.rest.pulls.createReview({
                owner: context.repo.owner,
                repo: context.repo.repo,
                pull_number: context.issue.number,
                event: 'APPROVE',
                body: 'No issues found. Approved!'
              });
            }
```

## Review Focus Areas

### Issues Detected

| Category | Examples |
|----------|----------|
| **Logic Errors** | Dead/unreachable code, missing break statements, fallthrough bugs |
| **Async Issues** | Missing await, unhandled promises, race conditions |
| **Null Safety** | Null/undefined references, missing null checks |
| **Memory** | Memory leaks, resource cleanup issues |
| **Security** | SQL injection, XSS, authentication bypasses |
| **Error Handling** | Missing try/catch, unhandled exceptions |
| **Edge Cases** | Off-by-one errors, boundary conditions |
| **Concurrency** | Race conditions, deadlocks, thread safety |

### Issues Ignored

- Style preferences (formatting, naming conventions)
- Minor performance optimizations
- Subjective design critiques
- Documentation completeness

## Configuration Options

### Trigger Conditions

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    paths:
      - 'src/**'
      - '!src/**/*.test.ts'
      - '!src/**/*.md'
```

### Review Scope

Create `.claude/review-config.json`:

```json
{
  "focus": [
    "security",
    "bugs",
    "error-handling"
  ],
  "ignore": [
    "style",
    "documentation"
  ],
  "languages": {
    "typescript": {
      "checkNullSafety": true,
      "checkAsyncAwait": true
    },
    "python": {
      "checkTypeHints": true,
      "checkExceptionHandling": true
    }
  }
}
```

### Model Selection

```yaml
- name: Run Code Review
  env:
    CLAUDE_MODEL: opus  # Use Opus for thorough review
  run: claude-code exec --model $CLAUDE_MODEL "Review this PR"
```

### PR Filtering

```yaml
jobs:
  review:
    if: |
      github.event.pull_request.draft == false &&
      !contains(github.event.pull_request.labels.*.name, 'skip-review') &&
      github.event.pull_request.user.login != 'dependabot[bot]'
```

### Comment Limits

```json
{
  "maxComments": 10,
  "minSeverity": "warning",
  "groupSimilar": true
}
```

## Custom Review Rules

### Language-Specific Rules

```json
{
  "rules": {
    "typescript": [
      {
        "pattern": "any",
        "message": "Avoid using 'any' type. Consider using 'unknown' or a specific type.",
        "severity": "warning"
      },
      {
        "pattern": "console\\.log",
        "message": "Remove console.log before merging",
        "severity": "error"
      }
    ],
    "python": [
      {
        "pattern": "except:",
        "message": "Avoid bare except clauses. Catch specific exceptions.",
        "severity": "warning"
      }
    ]
  }
}
```

### Framework-Specific Rules

```json
{
  "frameworks": {
    "react": {
      "checkHooksDeps": true,
      "checkKeyProp": true,
      "checkMemoization": true
    },
    "express": {
      "checkInputValidation": true,
      "checkErrorMiddleware": true
    }
  }
}
```

## Review Output Format

### Comment Structure

```json
{
  "comments": [
    {
      "path": "src/auth/login.ts",
      "line": 42,
      "severity": "error",
      "category": "security",
      "body": "**Potential SQL Injection**\n\nUser input is directly interpolated into the SQL query. Use parameterized queries instead.\n\n```typescript\n// Instead of:\nconst query = `SELECT * FROM users WHERE id = ${userId}`;\n\n// Use:\nconst query = 'SELECT * FROM users WHERE id = $1';\nawait db.query(query, [userId]);\n```"
    }
  ],
  "summary": {
    "total_issues": 3,
    "errors": 1,
    "warnings": 2,
    "approved": false
  }
}
```

## Integration with Review Tools

### PR Comment Format

```markdown
## 🔍 Claude Code Review

### Summary
Found **3 issues** in this PR:
- 🔴 1 error
- 🟡 2 warnings

### Issues

#### 🔴 Security: SQL Injection (src/auth/login.ts:42)
User input is directly interpolated into the SQL query...

#### 🟡 Error Handling: Missing catch (src/api/handler.ts:15)
Async function lacks error handling...

---
*Automated review by Claude Code*
```

### Status Checks

```yaml
- name: Set Check Status
  uses: actions/github-script@v7
  with:
    script: |
      const review = JSON.parse(fs.readFileSync('review.json'));
      const conclusion = review.summary.errors > 0 ? 'failure' : 'success';

      await github.rest.checks.create({
        owner: context.repo.owner,
        repo: context.repo.repo,
        name: 'Claude Code Review',
        head_sha: context.sha,
        status: 'completed',
        conclusion: conclusion,
        output: {
          title: `Found ${review.summary.total_issues} issues`,
          summary: review.summary_text
        }
      });
```

## Best Practices

- **Focus on substance** over style
- **Provide actionable feedback** with fix suggestions
- **Limit comment volume** to avoid overwhelming developers
- **Integrate with existing review** workflows
- **Allow override mechanisms** for false positives

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Too many comments | Increase minimum severity threshold |
| Missing context | Increase fetch-depth in checkout |
| False positives | Add ignore patterns or rules |
| Slow reviews | Use smaller model or limit file scope |

## Related

- [Droid Exec (Headless)](./09-droid-exec.md)
- [GitHub Actions](./15-github-actions.md)
- [Code Validation Hooks](./02-code-validation.md)
