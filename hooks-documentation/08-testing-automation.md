# Testing Automation

Automatically run tests after code changes to catch regressions early and maintain code quality.

## Overview

Testing automation hooks trigger test suites when relevant files change, providing immediate feedback on code modifications.

## How It Works

1. **Detect**: Monitor for changes to source or test files
2. **Select**: Determine which tests to run based on changes
3. **Execute**: Run appropriate test suite
4. **Report**: Display results and notify on failures

## Configuration

### Basic Test Runner

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/run-tests.sh \"$FILE_PATH\"",
        "condition": "echo $FILE_PATH | grep -E '\\.(ts|js|py|go)$'"
      }
    ]
  }
}
```

### Test Runner Script

Create `.claude/hooks/run-tests.sh`:

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

# Determine test command based on file type
case "$EXTENSION" in
  ts|tsx|js|jsx)
    # Run related Jest tests
    npx jest --findRelatedTests "$FILE_PATH" --passWithNoTests
    ;;
  py)
    # Run related pytest tests
    pytest "$FILE_PATH" -v --tb=short 2>/dev/null || \
    pytest "$(dirname $FILE_PATH)" -v --tb=short
    ;;
  go)
    # Run Go tests in package
    go test -v "$(dirname $FILE_PATH)/..."
    ;;
  rs)
    # Run Rust tests
    cargo test
    ;;
esac
```

## Test Selection Strategies

### Related Test Detection

```bash
#!/bin/bash
FILE_PATH="$1"
BASENAME=$(basename "$FILE_PATH" | sed 's/\.[^.]*$//')

# Find matching test file
TEST_PATTERNS=(
  "${BASENAME}.test.ts"
  "${BASENAME}.spec.ts"
  "test_${BASENAME}.py"
  "${BASENAME}_test.go"
)

for pattern in "${TEST_PATTERNS[@]}"; do
  TEST_FILE=$(find . -name "$pattern" -type f 2>/dev/null | head -1)
  if [ -n "$TEST_FILE" ]; then
    echo "Found test file: $TEST_FILE"
    run_test "$TEST_FILE"
    exit 0
  fi
done

echo "No related test file found for $FILE_PATH"
```

### Directory-Based Testing

```bash
#!/bin/bash
FILE_PATH="$1"
DIR=$(dirname "$FILE_PATH")

# Run all tests in the same directory
if [ -d "$DIR/__tests__" ]; then
  npx jest "$DIR/__tests__"
elif [ -d "$DIR/tests" ]; then
  pytest "$DIR/tests"
else
  # Run tests matching directory pattern
  npx jest --testPathPattern="$DIR"
fi
```

### Changed Files Testing

```bash
#!/bin/bash
# Run tests for all changed files

CHANGED_FILES=$(git diff --name-only HEAD)

for file in $CHANGED_FILES; do
  if [[ "$file" == *.ts ]] || [[ "$file" == *.js ]]; then
    npx jest --findRelatedTests "$file" --passWithNoTests
  fi
done
```

## Framework-Specific Configurations

### Jest (JavaScript/TypeScript)

```bash
#!/bin/bash
FILE_PATH="$1"

# Run with coverage for source files
if [[ "$FILE_PATH" != *".test."* ]] && [[ "$FILE_PATH" != *".spec."* ]]; then
  npx jest --findRelatedTests "$FILE_PATH" \
    --coverage \
    --coverageReporters=text-summary \
    --passWithNoTests
else
  # Run the test file directly
  npx jest "$FILE_PATH" --verbose
fi
```

### pytest (Python)

```bash
#!/bin/bash
FILE_PATH="$1"

# Configure pytest options
PYTEST_OPTS="-v --tb=short -x"

# Add coverage for source files
if [[ "$FILE_PATH" != *"test_"* ]] && [[ "$FILE_PATH" != *"_test.py"* ]]; then
  MODULE=$(echo "$FILE_PATH" | sed 's/\//./g' | sed 's/\.py$//')
  PYTEST_OPTS="$PYTEST_OPTS --cov=$MODULE --cov-report=term-missing"
fi

pytest $PYTEST_OPTS
```

### Go Testing

```bash
#!/bin/bash
FILE_PATH="$1"
PACKAGE=$(dirname "$FILE_PATH")

# Run with race detection and coverage
go test -v -race -coverprofile=coverage.out "./$PACKAGE/..."

# Show coverage summary
go tool cover -func=coverage.out | tail -1
```

### Vitest (Vite Projects)

```bash
#!/bin/bash
FILE_PATH="$1"

# Run Vitest in watch mode for changed files
npx vitest run --reporter=verbose --changed HEAD~1
```

## Advanced Configurations

### Parallel Test Execution

```bash
#!/bin/bash
# Run tests in parallel for speed

FILE_PATHS="$@"
PIDS=()

for file in $FILE_PATHS; do
  (npx jest --findRelatedTests "$file" --passWithNoTests) &
  PIDS+=($!)
done

# Wait for all tests
EXIT_CODE=0
for pid in "${PIDS[@]}"; do
  wait $pid || EXIT_CODE=1
done

exit $EXIT_CODE
```

### Test Caching

```bash
#!/bin/bash
FILE_PATH="$1"
CACHE_DIR=".claude/cache/tests"
mkdir -p "$CACHE_DIR"

# Create cache key from file content
HASH=$(md5sum "$FILE_PATH" | cut -d' ' -f1)
CACHE_FILE="$CACHE_DIR/$HASH"

# Check if tests already passed for this version
if [ -f "$CACHE_FILE" ]; then
  echo "Tests already passed for this version"
  exit 0
fi

# Run tests
if npx jest --findRelatedTests "$FILE_PATH" --passWithNoTests; then
  touch "$CACHE_FILE"
fi
```

### Snapshot Testing

```bash
#!/bin/bash
FILE_PATH="$1"

# Update snapshots if component file changed
if [[ "$FILE_PATH" == *"components/"* ]]; then
  npx jest --findRelatedTests "$FILE_PATH" --updateSnapshot
fi
```

### Integration vs Unit Tests

```bash
#!/bin/bash
FILE_PATH="$1"
TEST_TYPE="${2:-unit}"

case "$TEST_TYPE" in
  unit)
    npx jest --testPathPattern="__tests__/unit" --findRelatedTests "$FILE_PATH"
    ;;
  integration)
    npx jest --testPathPattern="__tests__/integration" --runInBand
    ;;
  e2e)
    npx playwright test --grep="$(basename $FILE_PATH .ts)"
    ;;
  all)
    npm run test
    ;;
esac
```

## Test Result Formatting

### Colored Output

```bash
#!/bin/bash
# Format test results with colors

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

format_results() {
  while read line; do
    if echo "$line" | grep -q "PASS"; then
      echo -e "${GREEN}$line${NC}"
    elif echo "$line" | grep -q "FAIL"; then
      echo -e "${RED}$line${NC}"
    elif echo "$line" | grep -q "SKIP"; then
      echo -e "${YELLOW}$line${NC}"
    else
      echo "$line"
    fi
  done
}

npx jest "$@" 2>&1 | format_results
```

### Summary Report

```bash
#!/bin/bash
# Generate test summary

RESULTS=$(npx jest --json 2>/dev/null)

PASSED=$(echo "$RESULTS" | jq '.numPassedTests')
FAILED=$(echo "$RESULTS" | jq '.numFailedTests')
TOTAL=$(echo "$RESULTS" | jq '.numTotalTests')

echo "================================"
echo "Test Results: $PASSED/$TOTAL passed"
if [ "$FAILED" -gt 0 ]; then
  echo "FAILED: $FAILED tests"
  echo "$RESULTS" | jq -r '.testResults[].assertionResults[] | select(.status=="failed") | .fullName'
fi
echo "================================"
```

## Best Practices

- **Run focused tests** - only test what changed
- **Keep tests fast** - skip slow integration tests for quick feedback
- **Cache results** to avoid redundant runs
- **Fail fast** with `-x` flag on first failure
- **Show clear output** so issues are easy to identify

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Tests too slow | Run only related tests, use caching |
| No tests found | Check test file naming conventions |
| Flaky tests | Add retry logic or fix test isolation |
| Missing dependencies | Ensure test setup runs first |

## Related

- [Code Validation Hooks](./02-code-validation.md)
- [Automated Code Review](./10-automated-code-review.md)
- [GitHub Actions](./15-github-actions.md)
