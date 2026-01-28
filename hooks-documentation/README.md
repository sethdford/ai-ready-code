# Hooks Documentation

Comprehensive guide to Claude Code hooks for automating development workflows.

## What are Hooks?

Hooks are automated scripts that run in response to events during Claude Code sessions. They enable you to:

- **Automate repetitive tasks** like formatting and linting
- **Enforce standards** across your codebase
- **Integrate with external tools** and CI/CD pipelines
- **Track and analyze** development activity

## Quick Start

1. Create a `.claude/hooks/` directory in your project
2. Add hook scripts (bash, Python, etc.)
3. Configure hooks in `.claude/settings.json`

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/format.sh \"$FILE_PATH\""
      }
    ]
  }
}
```

## Documentation Index

### Code Quality

| Guide | Description |
|-------|-------------|
| [Auto-Formatting](./01-auto-formatting.md) | Automatically format code after edits |
| [Code Validation](./02-code-validation.md) | Run type checkers and static analyzers |
| [Organize Imports](./11-organize-imports.md) | Sort and clean up import statements |
| [Automated Lint Fixes](./13-automated-lint-fixes.md) | Auto-fix linting issues |
| [Improve Error Messages](./12-improve-error-messages.md) | Enhance error output with suggestions |

### Documentation

| Guide | Description |
|-------|-------------|
| [Documentation Sync](./03-documentation-sync.md) | Keep docs in sync with code |
| [Automated Documentation](./14-automated-documentation.md) | Generate docs from code |

### Version Control

| Guide | Description |
|-------|-------------|
| [Git Workflow](./04-git-workflow.md) | Automate Git operations |
| [Automated Code Review](./10-automated-code-review.md) | AI-powered PR review |
| [GitHub Actions](./15-github-actions.md) | CI/CD integration |

### Testing

| Guide | Description |
|-------|-------------|
| [Testing Automation](./08-testing-automation.md) | Run tests after code changes |

### Monitoring & Notifications

| Guide | Description |
|-------|-------------|
| [Logging and Analytics](./05-logging-analytics.md) | Track usage and activity |
| [Custom Notifications](./06-custom-notifications.md) | Alerts via Slack, email, etc. |

### Session & Automation

| Guide | Description |
|-------|-------------|
| [Session Automation](./07-session-automation.md) | Automate session setup/teardown |
| [Droid Exec (Headless)](./09-droid-exec.md) | Run Claude Code non-interactively |

## Hook Types

### Event Hooks

| Hook | Trigger | Common Uses |
|------|---------|-------------|
| `SessionStart` | Session begins | Environment setup, service start |
| `SessionEnd` | Session ends | Cleanup, state saving, reports |
| `PreToolExecution` | Before tool runs | Validation, blocking |
| `PostToolExecution` | After tool runs | Formatting, testing, logging |

### Configuration

```json
{
  "hooks": {
    "SessionStart": [
      { "command": ".claude/hooks/init.sh" }
    ],
    "SessionEnd": [
      { "command": ".claude/hooks/cleanup.sh" }
    ],
    "PreToolExecution": [
      {
        "matcher": "Bash",
        "command": ".claude/hooks/validate.sh",
        "condition": "echo \"$COMMAND\" | grep -q 'git commit'"
      }
    ],
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/format.sh \"$FILE_PATH\"",
        "condition": "echo $FILE_PATH | grep -E '\\.(ts|js)$'"
      }
    ]
  }
}
```

## Available Variables

| Variable | Description | Available In |
|----------|-------------|--------------|
| `$FILE_PATH` | Path to affected file | Write, Edit, Read |
| `$TOOL_NAME` | Name of tool executed | All PostToolExecution |
| `$COMMAND` | Bash command (if Bash tool) | Bash operations |
| `$EXIT_CODE` | Exit code of tool | PostToolExecution |
| `$STATUS` | Success/error status | PostToolExecution |

## Example Project Structure

```
project/
├── .claude/
│   ├── settings.json      # Hook configuration
│   ├── hooks/
│   │   ├── format.sh      # Auto-formatting
│   │   ├── lint-fix.sh    # Lint fixes
│   │   ├── run-tests.sh   # Test runner
│   │   ├── validate.sh    # Pre-commit validation
│   │   └── notify.sh      # Notifications
│   ├── cache/             # Hook caches
│   └── logs/              # Activity logs
├── src/
└── tests/
```

## Best Practices

1. **Keep hooks fast** - Slow hooks disrupt workflow
2. **Fail gracefully** - Don't block on non-critical errors
3. **Log actions** - Track what hooks do for debugging
4. **Test hooks** - Verify before enabling in production
5. **Version control** - Commit hook scripts with your code

## Common Patterns

### Conditional Execution

```bash
# Only run for certain file types
if echo "$FILE_PATH" | grep -qE '\.(ts|tsx)$'; then
  npx prettier --write "$FILE_PATH"
fi
```

### Error Handling

```bash
# Continue on failure
npx eslint --fix "$FILE_PATH" || true

# Or handle errors
if ! npx eslint "$FILE_PATH"; then
  echo "Linting failed, but continuing..."
fi
```

### Caching Results

```bash
HASH=$(md5sum "$FILE_PATH" | cut -d' ' -f1)
CACHE=".claude/cache/$HASH"

if [ ! -f "$CACHE" ]; then
  npx expensive-check "$FILE_PATH"
  touch "$CACHE"
fi
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Hook not running | Check matcher pattern and file permissions |
| Hook too slow | Add caching, run async, or reduce scope |
| Hook blocks work | Add `\|\| true` to allow failure |
| Wrong file matched | Refine condition regex |

## Resources

- [Factory.ai Hooks Guide](https://docs.factory.ai/guides/hooks/)
- [Claude Code Documentation](https://docs.anthropic.com/claude-code)

---

*Generated for Claude Code hooks automation*
