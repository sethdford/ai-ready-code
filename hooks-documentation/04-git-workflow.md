# Git Workflow Hooks

Automate Git operations and enforce workflow standards with hooks that trigger on repository events.

## Overview

Git workflow hooks integrate with Claude Code to automate branch management, commit validation, and repository hygiene tasks.

## How It Works

1. **Pre-commit**: Validate changes before committing
2. **Post-commit**: Trigger actions after successful commits
3. **Pre-push**: Validate before pushing to remote
4. **Branch automation**: Manage branch naming and cleanup

## Configuration

### Pre-Commit Validation

```json
{
  "hooks": {
    "PreToolExecution": [
      {
        "matcher": "Bash",
        "command": ".claude/hooks/pre-commit-check.sh",
        "condition": "echo \"$COMMAND\" | grep -E '^git commit'"
      }
    ]
  }
}
```

### Pre-Commit Check Script

Create `.claude/hooks/pre-commit-check.sh`:

```bash
#!/bin/bash

echo "Running pre-commit checks..."

# Check for debug statements
if git diff --cached --name-only | xargs grep -l "console.log\|debugger\|pdb.set_trace" 2>/dev/null; then
  echo "ERROR: Debug statements found in staged files"
  exit 1
fi

# Check for TODO/FIXME in new code
TODOS=$(git diff --cached | grep -c "^\+.*\(TODO\|FIXME\)")
if [ "$TODOS" -gt 0 ]; then
  echo "WARNING: $TODOS TODO/FIXME comments added"
fi

# Validate commit message format (if message file exists)
if [ -f ".git/COMMIT_EDITMSG" ]; then
  MSG=$(cat .git/COMMIT_EDITMSG)
  if ! echo "$MSG" | grep -qE "^(feat|fix|docs|style|refactor|test|chore):"; then
    echo "ERROR: Commit message must follow conventional commits format"
    echo "Examples: feat: add login, fix: resolve bug, docs: update readme"
    exit 1
  fi
fi

echo "Pre-commit checks passed"
```

### Branch Name Validation

```bash
#!/bin/bash
BRANCH=$(git rev-parse --abbrev-ref HEAD)

# Enforce branch naming convention
if ! echo "$BRANCH" | grep -qE "^(feature|bugfix|hotfix|release)/[a-z0-9-]+$"; then
  echo "ERROR: Branch name must follow pattern: type/description"
  echo "Types: feature, bugfix, hotfix, release"
  echo "Example: feature/user-authentication"
  exit 1
fi
```

## Common Workflow Automations

### Auto-Stage Related Files

```bash
#!/bin/bash
FILE_PATH="$1"

# If a test file is modified, stage the source file too (and vice versa)
if [[ "$FILE_PATH" == *".test."* ]]; then
  SOURCE_FILE=$(echo "$FILE_PATH" | sed 's/\.test\././')
  if [ -f "$SOURCE_FILE" ] && git diff --name-only | grep -q "$SOURCE_FILE"; then
    git add "$SOURCE_FILE"
    echo "Auto-staged: $SOURCE_FILE"
  fi
fi
```

### Automatic Branch Cleanup

```bash
#!/bin/bash
# Clean up merged branches after successful push

# Get merged branches (excluding main/master/develop)
MERGED=$(git branch --merged main | grep -vE "^\*|main|master|develop")

for BRANCH in $MERGED; do
  echo "Deleting merged branch: $BRANCH"
  git branch -d "$BRANCH"
done
```

### Commit Message Template

```bash
#!/bin/bash
# Generate commit message from staged changes

STAGED_FILES=$(git diff --cached --name-only)
FILE_COUNT=$(echo "$STAGED_FILES" | wc -l)

# Determine commit type from file paths
if echo "$STAGED_FILES" | grep -q "^docs/"; then
  TYPE="docs"
elif echo "$STAGED_FILES" | grep -q "\.test\."; then
  TYPE="test"
elif echo "$STAGED_FILES" | grep -q "^\."; then
  TYPE="chore"
else
  TYPE="feat"
fi

echo "$TYPE: "
echo ""
echo "# Files changed ($FILE_COUNT):"
echo "$STAGED_FILES" | sed 's/^/# - /'
```

## Advanced Configurations

### Protected Branch Enforcement

```bash
#!/bin/bash
BRANCH=$(git rev-parse --abbrev-ref HEAD)
PROTECTED_BRANCHES="main master develop"

if echo "$PROTECTED_BRANCHES" | grep -qw "$BRANCH"; then
  echo "ERROR: Direct commits to $BRANCH are not allowed"
  echo "Please create a feature branch and submit a pull request"
  exit 1
fi
```

### Changelog Generation

```bash
#!/bin/bash
# Generate changelog from commit messages

LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "")

if [ -n "$LAST_TAG" ]; then
  echo "## Changes since $LAST_TAG"
  git log "$LAST_TAG"..HEAD --pretty=format:"- %s" | \
    grep -E "^- (feat|fix|docs|refactor):" | \
    sed 's/^- feat:/### Features\n-/' | \
    sed 's/^- fix:/### Bug Fixes\n-/' | \
    sed 's/^- docs:/### Documentation\n-/'
fi
```

### Semantic Version Bumping

```bash
#!/bin/bash
# Determine version bump from commit messages

COMMITS=$(git log $(git describe --tags --abbrev=0)..HEAD --pretty=format:"%s")

if echo "$COMMITS" | grep -q "BREAKING CHANGE"; then
  echo "major"
elif echo "$COMMITS" | grep -q "^feat:"; then
  echo "minor"
else
  echo "patch"
fi
```

## Hook Triggers

| Event | Hook | Use Case |
|-------|------|----------|
| Before commit | `PreToolExecution` | Validate changes |
| After commit | `PostToolExecution` | Update changelog |
| Before push | `PreToolExecution` | Run tests |
| After push | `PostToolExecution` | Trigger CI/CD |

## Best Practices

- **Keep hooks fast** - slow hooks frustrate developers
- **Make hooks skippable** for emergencies (`--no-verify`)
- **Provide clear error messages** with fix instructions
- **Test hooks in isolation** before enabling
- **Version control hook scripts** in the repository

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Hook not triggering | Check matcher pattern and file permissions |
| Hook blocks all commits | Add escape hatch with `--no-verify` |
| Slow pre-commit | Cache linting results, run incrementally |
| Conflicts with Git hooks | Coordinate with `.git/hooks/` scripts |

## Related

- [Automated Code Review](./10-automated-code-review.md)
- [Testing Automation](./08-testing-automation.md)
- [GitHub Actions](./15-github-actions.md)
