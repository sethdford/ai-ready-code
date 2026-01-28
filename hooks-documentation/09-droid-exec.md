# Droid Exec (Headless)

Run Claude Code in headless mode for automated, non-interactive tasks like CI/CD pipelines, batch processing, and scheduled jobs.

## Overview

Droid Exec enables running Claude Code without user interaction, making it suitable for automation workflows, background tasks, and integration with external systems.

## How It Works

1. **Invocation**: Called via CLI with task description
2. **Execution**: Runs autonomously with predefined constraints
3. **Output**: Returns structured results for processing
4. **Integration**: Connects with CI/CD and automation tools

## Basic Usage

### Command Line Invocation

```bash
# Basic execution
claude-code exec "Fix the linting errors in src/"

# With output format
claude-code exec --output json "Analyze the codebase structure"

# With timeout
claude-code exec --timeout 300 "Run all tests and fix failures"

# With specific model
claude-code exec --model opus "Review security of auth module"
```

### Configuration File

Create `.claude/exec-config.json`:

```json
{
  "defaults": {
    "timeout": 600,
    "model": "sonnet",
    "output": "json",
    "maxTokens": 4096
  },
  "tasks": {
    "lint-fix": {
      "prompt": "Fix all linting errors in the codebase",
      "allowedTools": ["Read", "Edit", "Bash"],
      "timeout": 300
    },
    "security-review": {
      "prompt": "Review codebase for security vulnerabilities",
      "allowedTools": ["Read", "Grep", "Glob"],
      "model": "opus"
    }
  }
}
```

### Run Predefined Task

```bash
claude-code exec --task lint-fix
claude-code exec --task security-review
```

## CI/CD Integration

### GitHub Actions Workflow

```yaml
name: Claude Code Analysis

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run Analysis
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude-code exec --output json \
            "Analyze the changes in this PR and identify potential issues" \
            > analysis.json

      - name: Post Results
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const analysis = JSON.parse(fs.readFileSync('analysis.json'));
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: analysis.summary
            });
```

### GitLab CI Pipeline

```yaml
stages:
  - analyze

claude-review:
  stage: analyze
  image: node:20
  script:
    - npm install -g @anthropic-ai/claude-code
    - claude-code exec --output json "Review this merge request" > review.json
  artifacts:
    paths:
      - review.json
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any
    environment {
        ANTHROPIC_API_KEY = credentials('anthropic-api-key')
    }
    stages {
        stage('Claude Analysis') {
            steps {
                sh '''
                    claude-code exec \
                        --output json \
                        "Analyze code quality and suggest improvements" \
                        > analysis.json
                '''
            }
        }
        stage('Process Results') {
            steps {
                script {
                    def analysis = readJSON file: 'analysis.json'
                    if (analysis.issues.size() > 0) {
                        currentBuild.result = 'UNSTABLE'
                    }
                }
            }
        }
    }
}
```

## Batch Processing

### Process Multiple Files

```bash
#!/bin/bash
# Process multiple files with Claude

FILES=$(find src -name "*.ts" -type f)
RESULTS_DIR="analysis-results"
mkdir -p "$RESULTS_DIR"

for file in $FILES; do
  BASENAME=$(basename "$file" .ts)
  echo "Analyzing $file..."

  claude-code exec \
    --output json \
    --context "$file" \
    "Analyze this file for code quality issues" \
    > "$RESULTS_DIR/${BASENAME}.json"
done

# Aggregate results
jq -s 'add' "$RESULTS_DIR"/*.json > "$RESULTS_DIR/summary.json"
```

### Scheduled Tasks

```bash
#!/bin/bash
# Cron job for nightly analysis

# Run comprehensive analysis
claude-code exec \
  --output json \
  --task security-review \
  > /var/log/claude/security-$(date +%Y%m%d).json

# Check for critical issues
CRITICAL=$(jq '.issues | map(select(.severity == "critical")) | length' \
  /var/log/claude/security-$(date +%Y%m%d).json)

if [ "$CRITICAL" -gt 0 ]; then
  # Send alert
  curl -X POST "$SLACK_WEBHOOK" \
    -H "Content-Type: application/json" \
    -d "{\"text\": \"Critical security issues found: $CRITICAL\"}"
fi
```

## Output Formats

### JSON Output

```bash
claude-code exec --output json "Analyze codebase"
```

Output:
```json
{
  "status": "success",
  "duration_ms": 15234,
  "result": {
    "summary": "Analysis complete",
    "issues": [
      {
        "file": "src/auth.ts",
        "line": 42,
        "severity": "high",
        "message": "Potential SQL injection vulnerability"
      }
    ],
    "metrics": {
      "files_analyzed": 45,
      "issues_found": 3
    }
  }
}
```

### Markdown Output

```bash
claude-code exec --output markdown "Generate changelog"
```

### Plain Text Output

```bash
claude-code exec --output text "Summarize changes"
```

## Advanced Configurations

### Resource Limits

```json
{
  "limits": {
    "maxFiles": 100,
    "maxFileSize": 1048576,
    "maxTotalSize": 10485760,
    "maxDuration": 600,
    "maxTokens": 8192
  }
}
```

### Tool Restrictions

```json
{
  "allowedTools": ["Read", "Grep", "Glob"],
  "deniedTools": ["Bash", "Write", "Edit"],
  "requireApproval": ["Write", "Edit"]
}
```

### Context Injection

```bash
# Inject additional context
claude-code exec \
  --context-file .claude/project-context.md \
  --context-file docs/architecture.md \
  "Suggest improvements based on our architecture"
```

### Retry Logic

```bash
#!/bin/bash
MAX_RETRIES=3
RETRY_DELAY=10

for i in $(seq 1 $MAX_RETRIES); do
  if claude-code exec --output json "Run analysis" > result.json; then
    echo "Success on attempt $i"
    break
  else
    echo "Attempt $i failed, retrying in ${RETRY_DELAY}s..."
    sleep $RETRY_DELAY
  fi
done
```

## Monitoring and Logging

### Execution Logging

```bash
#!/bin/bash
LOG_DIR="/var/log/claude-exec"
mkdir -p "$LOG_DIR"

LOG_FILE="$LOG_DIR/exec-$(date +%Y%m%d-%H%M%S).log"

{
  echo "=== Execution Start: $(date) ==="
  echo "Task: $TASK"
  echo "---"

  claude-code exec --output json "$TASK" 2>&1

  echo "---"
  echo "=== Execution End: $(date) ==="
} | tee "$LOG_FILE"
```

### Metrics Collection

```bash
#!/bin/bash
START=$(date +%s%N)

claude-code exec --output json "Run task" > result.json

END=$(date +%s%N)
DURATION=$(( (END - START) / 1000000 ))

# Log metrics
cat >> metrics.jsonl <<EOF
{"timestamp":"$(date -u +%Y-%m-%dT%H:%M:%SZ)","task":"$TASK","duration_ms":$DURATION,"status":"$(jq -r '.status' result.json)"}
EOF
```

## Best Practices

- **Set appropriate timeouts** for expected task duration
- **Use tool restrictions** to limit scope
- **Validate outputs** before acting on results
- **Implement retry logic** for reliability
- **Log executions** for debugging and auditing

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Timeout exceeded | Increase timeout or break into smaller tasks |
| Authentication failed | Verify API key is set correctly |
| Unexpected output | Check output format and parsing |
| Rate limiting | Implement backoff and retry logic |

## Related

- [Automated Code Review](./10-automated-code-review.md)
- [GitHub Actions](./15-github-actions.md)
- [Testing Automation](./08-testing-automation.md)
