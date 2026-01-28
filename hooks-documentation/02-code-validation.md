# Code Validation Hooks

Validate code quality and catch errors before they become problems by running automated checks after code changes.

## Overview

Code validation hooks run type checkers, linters, and static analyzers after file edits to catch issues early in the development process.

## How It Works

1. **Trigger**: Activates after Write or Edit operations
2. **Analysis**: Runs language-specific validation tools
3. **Feedback**: Reports errors and warnings
4. **Blocking (Optional)**: Can prevent further actions on critical errors

## Configuration

### TypeScript Type Checking

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": "npx tsc --noEmit --pretty",
        "condition": "echo $FILE_PATH | grep -E '\\.(ts|tsx)$'"
      }
    ]
  }
}
```

### Python Type Checking with mypy

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": "mypy \"$FILE_PATH\" --ignore-missing-imports",
        "condition": "echo $FILE_PATH | grep -E '\\.py$'"
      }
    ]
  }
}
```

### Multi-Language Validation Script

Create `.claude/hooks/validate.sh`:

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"
EXIT_CODE=0

case "$EXTENSION" in
  ts|tsx)
    echo "Running TypeScript type check..."
    npx tsc --noEmit 2>&1
    EXIT_CODE=$?
    ;;
  py)
    echo "Running Python validation..."
    mypy "$FILE_PATH" --ignore-missing-imports 2>&1
    pylint "$FILE_PATH" --disable=C0114,C0115,C0116 2>&1
    EXIT_CODE=$?
    ;;
  go)
    echo "Running Go validation..."
    go vet "$FILE_PATH" 2>&1
    staticcheck "$FILE_PATH" 2>&1
    EXIT_CODE=$?
    ;;
  rs)
    echo "Running Rust validation..."
    cargo check 2>&1
    EXIT_CODE=$?
    ;;
  rb)
    echo "Running Ruby validation..."
    ruby -c "$FILE_PATH" 2>&1
    rubocop "$FILE_PATH" 2>&1
    EXIT_CODE=$?
    ;;
esac

exit $EXIT_CODE
```

## Validation Tools by Language

| Language | Type Checker | Linter | Static Analyzer |
|----------|--------------|--------|-----------------|
| TypeScript | `tsc` | `eslint` | `typescript-eslint` |
| Python | `mypy`, `pyright` | `pylint`, `flake8` | `bandit` |
| Go | Built-in | `golint` | `staticcheck` |
| Rust | Built-in | `clippy` | `cargo check` |
| Java | Built-in | `checkstyle` | `spotbugs` |

## Advanced Configurations

### Incremental Type Checking

```bash
#!/bin/bash
# Only check the modified file and its dependencies
npx tsc --noEmit --incremental --tsBuildInfoFile .tsbuildinfo
```

### Security-Focused Validation

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

case "$EXTENSION" in
  py)
    # Check for security vulnerabilities
    bandit -r "$FILE_PATH" -ll
    ;;
  js|ts)
    # Check for npm audit issues
    npm audit --audit-level=high
    ;;
  go)
    # Go security scanner
    gosec "$FILE_PATH"
    ;;
esac
```

### Threshold-Based Validation

```bash
#!/bin/bash
# Fail only if errors exceed threshold
ERRORS=$(pylint "$FILE_PATH" --output-format=json | jq '[.[] | select(.type == "error")] | length')

if [ "$ERRORS" -gt 5 ]; then
  echo "Too many errors: $ERRORS (threshold: 5)"
  exit 1
fi
```

## Error Output Examples

### TypeScript Error

```
src/components/UserCard.tsx:15:7 - error TS2322: Type 'string' is not assignable to type 'number'.

15       age: user.age.toString(),
         ~~~

Found 1 error in src/components/UserCard.tsx:15
```

### Python Error

```
src/utils/parser.py:23: error: Argument 1 to "process" has incompatible type "str"; expected "bytes"
Found 1 error in 1 file (checked 1 source file)
```

## Best Practices

- **Run incrementally** when possible to improve performance
- **Cache results** to avoid redundant checks
- **Set appropriate severity levels** (warnings vs errors)
- **Integrate with CI/CD** for comprehensive validation
- **Configure ignore patterns** for generated files

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Slow validation | Use incremental mode or check single files |
| Too many warnings | Configure severity thresholds |
| False positives | Add type annotations or ignore comments |
| Missing dependencies | Ensure type stubs are installed |

## Related

- [Automated Lint Fixes](./13-automated-lint-fixes.md)
- [Testing Automation](./08-testing-automation.md)
- [Improve Error Messages](./12-improve-error-messages.md)
