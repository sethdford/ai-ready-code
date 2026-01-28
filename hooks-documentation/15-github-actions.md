# GitHub Actions

Integrate Claude Code with GitHub Actions for automated CI/CD workflows, code review, and repository automation.

## Overview

GitHub Actions integration enables Claude Code to participate in pull request workflows, automate code review, run analysis on commits, and integrate with your CI/CD pipeline.

## Setup

### Install GitHub App

```bash
# Install Factory GitHub App using Claude Code
claude-code /install-gh-app
```

This sets up:
- GitHub App installation on your repository
- Required workflow files
- Secrets configuration
- Permissions for PR comments and checks

### Manual Setup

1. **Add Anthropic API Key** to repository secrets:
   ```
   Settings → Secrets → Actions → New repository secret
   Name: ANTHROPIC_API_KEY
   Value: sk-ant-...
   ```

2. **Create workflow file** `.github/workflows/claude-code.yml`

## Workflow Examples

### Code Review on Pull Requests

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

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Get PR Diff
        id: diff
        run: |
          git diff origin/${{ github.base_ref }}...HEAD > pr_diff.txt
          echo "diff_size=$(wc -c < pr_diff.txt)" >> $GITHUB_OUTPUT

      - name: Run Code Review
        if: steps.diff.outputs.diff_size > 0
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude-code exec --output json \
            "Review the code changes in pr_diff.txt. Focus on:
             - Bugs and logic errors
             - Security vulnerabilities
             - Performance issues
             - Missing error handling
             Ignore style preferences." \
            > review.json

      - name: Post Review Comments
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json'));

            if (review.comments && review.comments.length > 0) {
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
            } else {
              await github.rest.pulls.createReview({
                owner: context.repo.owner,
                repo: context.repo.repo,
                pull_number: context.issue.number,
                event: 'APPROVE',
                body: '✅ No issues found. LGTM!'
              });
            }
```

### Security Analysis

```yaml
name: Security Analysis

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  security-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write

    steps:
      - uses: actions/checkout@v4

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run Security Analysis
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude-code exec --output json --model opus \
            "Analyze the codebase for security vulnerabilities:
             - SQL injection
             - XSS vulnerabilities
             - Authentication bypasses
             - Sensitive data exposure
             - Insecure dependencies
             Format as SARIF for GitHub Security." \
            > security-results.sarif

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: security-results.sarif
```

### Automated Issue Triage

```yaml
name: Issue Triage

on:
  issues:
    types: [opened]

jobs:
  triage:
    runs-on: ubuntu-latest
    permissions:
      issues: write

    steps:
      - uses: actions/checkout@v4

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Analyze Issue
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          cat > issue.json <<EOF
          {
            "title": "${{ github.event.issue.title }}",
            "body": "${{ github.event.issue.body }}"
          }
          EOF

          claude-code exec --output json \
            "Analyze this GitHub issue and determine:
             1. Category (bug, feature, question, documentation)
             2. Priority (high, medium, low)
             3. Suggested labels
             4. Brief summary" \
            --context-file issue.json \
            > triage.json

      - name: Apply Labels
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const triage = JSON.parse(fs.readFileSync('triage.json'));

            await github.rest.issues.addLabels({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              labels: triage.labels
            });

            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `## Issue Triage\n\n${triage.summary}\n\n**Priority:** ${triage.priority}\n**Category:** ${triage.category}`
            });
```

### Documentation Generation

```yaml
name: Update Documentation

on:
  push:
    branches: [main]
    paths:
      - 'src/**/*.ts'

jobs:
  update-docs:
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate API Docs
        run: npx typedoc

      - name: Update README
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude-code exec \
            "Update the README.md API section based on the generated
             docs in docs/api. Keep it concise and highlight key APIs." \
            > /dev/null

      - name: Commit changes
        uses: stefanzweifel/git-auto-commit-action@v5
        with:
          commit_message: 'docs: auto-update documentation'
          file_pattern: 'docs/** README.md'
```

### Test Coverage Analysis

```yaml
name: Coverage Analysis

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  coverage:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run tests with coverage
        run: npm run test:coverage -- --json --outputFile=coverage.json

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Analyze Coverage
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude-code exec --output json \
            "Analyze the test coverage report in coverage.json.
             Identify:
             - Areas with low coverage
             - Critical code paths without tests
             - Suggested tests to add" \
            --context-file coverage.json \
            > analysis.json

      - name: Comment on PR
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const analysis = JSON.parse(fs.readFileSync('analysis.json'));

            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `## Coverage Analysis\n\n${analysis.summary}\n\n### Suggested Tests\n\n${analysis.suggestions.join('\n')}`
            });
```

## Advanced Configurations

### Matrix Builds

```yaml
jobs:
  analyze:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        analysis:
          - type: security
            prompt: "Analyze for security vulnerabilities"
          - type: performance
            prompt: "Identify performance bottlenecks"
          - type: accessibility
            prompt: "Check for accessibility issues"

    steps:
      - uses: actions/checkout@v4

      - name: Run Analysis
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude-code exec --output json \
            "${{ matrix.analysis.prompt }}" \
            > ${{ matrix.analysis.type }}-results.json
```

### Caching

```yaml
- name: Cache Claude Code
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: claude-code-${{ runner.os }}

- name: Cache Analysis Results
  uses: actions/cache@v4
  with:
    path: .claude/cache
    key: claude-analysis-${{ hashFiles('src/**') }}
```

### Conditional Execution

```yaml
jobs:
  review:
    if: |
      github.event.pull_request.draft == false &&
      !contains(github.event.pull_request.labels.*.name, 'skip-review') &&
      github.event.pull_request.user.login != 'dependabot[bot]'
```

### Rate Limiting

```yaml
- name: Rate Limit Check
  run: |
    # Check if we've exceeded rate limits
    if [ -f .claude/rate-limit ]; then
      LAST_RUN=$(cat .claude/rate-limit)
      NOW=$(date +%s)
      if [ $((NOW - LAST_RUN)) -lt 60 ]; then
        echo "Rate limited, skipping"
        exit 0
      fi
    fi
    date +%s > .claude/rate-limit
```

## Workflow Triggers

| Event | Use Case |
|-------|----------|
| `pull_request` | Code review, testing |
| `push` | Continuous integration |
| `issues` | Issue triage, labeling |
| `release` | Release notes, changelog |
| `schedule` | Periodic security scans |
| `workflow_dispatch` | Manual triggers |

## Best Practices

- **Limit scope** to avoid high API costs
- **Cache results** where possible
- **Use appropriate models** (haiku for quick tasks)
- **Set timeouts** to prevent runaway jobs
- **Handle failures gracefully** with fallbacks

## Troubleshooting

| Issue | Solution |
|-------|----------|
| API key not found | Verify secret name and access |
| Timeout exceeded | Reduce scope or increase timeout |
| Rate limiting | Add delays between calls |
| Permission denied | Check workflow permissions |

## Related

- [Automated Code Review](./10-automated-code-review.md)
- [Droid Exec (Headless)](./09-droid-exec.md)
- [Testing Automation](./08-testing-automation.md)
