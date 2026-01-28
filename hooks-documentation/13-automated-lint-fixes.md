# Automated Lint Fixes

Automatically fix linting issues after code changes to maintain code quality without manual intervention.

## Overview

Automated lint fix hooks run linters with auto-fix enabled after file edits, resolving style issues, removing unused code, and enforcing coding standards.

## How It Works

1. **Trigger**: Activate after Write or Edit operations
2. **Analyze**: Run linter on changed file
3. **Fix**: Apply automatic fixes for resolvable issues
4. **Report**: Display remaining issues that require manual attention

## Configuration

### Basic Lint Fix Hook

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/lint-fix.sh \"$FILE_PATH\"",
        "condition": "echo $FILE_PATH | grep -E '\\.(ts|tsx|js|jsx|py|go)$'"
      }
    ]
  }
}
```

### Lint Fix Script

Create `.claude/hooks/lint-fix.sh`:

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

echo "Running lint fixes on $FILE_PATH..."

case "$EXTENSION" in
  ts|tsx|js|jsx)
    npx eslint --fix "$FILE_PATH"
    ;;
  py)
    # Run multiple Python fixers
    black "$FILE_PATH"
    isort "$FILE_PATH"
    autoflake --in-place --remove-all-unused-imports "$FILE_PATH"
    ;;
  go)
    gofmt -w "$FILE_PATH"
    golint "$FILE_PATH"
    ;;
  rs)
    rustfmt "$FILE_PATH"
    cargo clippy --fix --allow-dirty
    ;;
  rb)
    rubocop -a "$FILE_PATH"
    ;;
esac
```

## Language-Specific Configurations

### JavaScript/TypeScript (ESLint)

Create `.eslintrc.js`:

```javascript
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:react/recommended',
    'prettier'
  ],
  plugins: ['@typescript-eslint', 'react', 'import'],
  rules: {
    // Auto-fixable rules
    'semi': ['error', 'always'],
    'quotes': ['error', 'single'],
    'comma-dangle': ['error', 'always-multiline'],
    'no-unused-vars': 'warn',
    'no-console': 'warn',
    'prefer-const': 'error',
    'arrow-body-style': ['error', 'as-needed'],

    // Import rules
    'import/order': ['error', {
      groups: ['builtin', 'external', 'internal'],
      'newlines-between': 'always'
    }],
    'import/no-duplicates': 'error',

    // TypeScript rules
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/no-unused-vars': 'error'
  }
};
```

```bash
# Run with fix
npx eslint --fix "src/**/*.{ts,tsx}"

# Fix specific rules
npx eslint --fix --rule 'quotes: [error, single]' "$FILE_PATH"
```

### Python (Multiple Tools)

```bash
#!/bin/bash
# Comprehensive Python linting

FILE_PATH="$1"

# 1. Format with Black
black "$FILE_PATH"

# 2. Sort imports with isort
isort "$FILE_PATH"

# 3. Remove unused imports
autoflake --in-place \
  --remove-all-unused-imports \
  --remove-unused-variables \
  "$FILE_PATH"

# 4. Fix common issues with autopep8
autopep8 --in-place --aggressive "$FILE_PATH"

# 5. Type checking issues (report only)
mypy "$FILE_PATH" --ignore-missing-imports

# 6. Check for remaining issues
flake8 "$FILE_PATH" --select=E,W --ignore=E501
```

`pyproject.toml` configuration:

```toml
[tool.black]
line-length = 88
target-version = ['py39']

[tool.isort]
profile = "black"
line_length = 88

[tool.autoflake]
remove-all-unused-imports = true
remove-unused-variables = true

[tool.flake8]
max-line-length = 88
extend-ignore = ["E203", "W503"]
```

### Go

```bash
#!/bin/bash
FILE_PATH="$1"

# Format code
gofmt -w "$FILE_PATH"

# Fix imports
goimports -w "$FILE_PATH"

# Run linter with fixes (where possible)
golangci-lint run --fix "$FILE_PATH"
```

### Rust

```bash
#!/bin/bash
# Format
rustfmt "$1"

# Fix clippy warnings
cargo clippy --fix --allow-dirty --allow-staged

# Check for remaining issues
cargo clippy -- -D warnings
```

## Auto-Fixable Issues

### Common ESLint Fixes

| Rule | Issue | Auto-Fix |
|------|-------|----------|
| `semi` | Missing semicolons | ✅ |
| `quotes` | Wrong quote style | ✅ |
| `indent` | Incorrect indentation | ✅ |
| `no-trailing-spaces` | Trailing whitespace | ✅ |
| `comma-dangle` | Missing trailing commas | ✅ |
| `prefer-const` | `let` that could be `const` | ✅ |
| `arrow-body-style` | Unnecessary braces | ✅ |
| `import/order` | Unsorted imports | ✅ |
| `no-unused-vars` | Unused variables | ❌ (report only) |
| `no-undef` | Undefined variables | ❌ (report only) |

### Common Python Fixes

| Tool | Issue | Auto-Fix |
|------|-------|----------|
| Black | Formatting | ✅ |
| isort | Import order | ✅ |
| autoflake | Unused imports | ✅ |
| autopep8 | PEP 8 violations | ✅ |
| mypy | Type errors | ❌ |
| pylint | Complex issues | ❌ |

## Advanced Configurations

### Staged Files Only

```bash
#!/bin/bash
# Only lint staged files (for pre-commit)

STAGED_FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.(ts|tsx|js|jsx)$')

if [ -n "$STAGED_FILES" ]; then
  echo "$STAGED_FILES" | xargs npx eslint --fix
  echo "$STAGED_FILES" | xargs git add
fi
```

### Parallel Linting

```bash
#!/bin/bash
# Run linters in parallel

FILE_PATH="$1"

# Start background jobs
(npx eslint --fix "$FILE_PATH") &
PID1=$!

(npx prettier --write "$FILE_PATH") &
PID2=$!

# Wait for completion
wait $PID1 $PID2
```

### Incremental Linting

```bash
#!/bin/bash
# Only lint changed lines

FILE_PATH="$1"

# Get changed line numbers
CHANGED_LINES=$(git diff --unified=0 "$FILE_PATH" | grep -oP '^\+\+\+ b/.*|^@@.*@@' | \
  grep -oP '\+\K\d+' | tr '\n' ',')

if [ -n "$CHANGED_LINES" ]; then
  npx eslint --fix "$FILE_PATH" # ESLint will still fix the whole file
fi
```

### Severity-Based Fixing

```bash
#!/bin/bash
# Only fix errors, not warnings

FILE_PATH="$1"

# Run with error-only rules
npx eslint --fix \
  --rule 'no-unused-vars: off' \
  --rule 'no-console: off' \
  "$FILE_PATH"
```

## Integration with CI/CD

### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.(ts|tsx|js|jsx)$')

if [ -n "$FILES" ]; then
  echo "Running lint fixes..."
  echo "$FILES" | xargs npx eslint --fix

  # Re-add fixed files
  echo "$FILES" | xargs git add

  # Check if there are still errors
  echo "$FILES" | xargs npx eslint
  if [ $? -ne 0 ]; then
    echo "Lint errors remain. Please fix manually."
    exit 1
  fi
fi
```

### GitHub Action

```yaml
name: Lint Fix

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  lint-fix:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.head_ref }}

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint fix
        run: npx eslint --fix "src/**/*.{ts,tsx}"

      - name: Commit fixes
        uses: stefanzweifel/git-auto-commit-action@v5
        with:
          commit_message: 'style: auto-fix lint issues'
```

## Best Practices

- **Run formatters before linters** (Prettier → ESLint)
- **Fix incrementally** to avoid large diffs
- **Keep rules consistent** across team
- **Document unfixable patterns** for manual review
- **Test fixes** don't break functionality

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Fixes conflict with editor | Disable editor auto-format |
| Infinite fix loops | Check for conflicting rules |
| Fixes break code | Enable `--dry-run` first |
| Performance issues | Limit to changed files |

## Related

- [Auto-Formatting Code](./01-auto-formatting.md)
- [Organize Imports](./11-organize-imports.md)
- [Code Validation Hooks](./02-code-validation.md)
