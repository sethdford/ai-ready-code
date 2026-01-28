# Improve Error Messages

Enhance error output with better context, suggestions, and formatting to speed up debugging.

## Overview

Error improvement hooks intercept error output from tools, parse the messages, and provide enhanced feedback with actionable suggestions and clearer context.

## How It Works

1. **Capture**: Intercept stderr and error output from tools
2. **Parse**: Extract error type, location, and message
3. **Enhance**: Add context, suggestions, and formatting
4. **Display**: Present improved error message to user

## Configuration

### Basic Error Enhancement

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Bash|Write|Edit",
        "command": ".claude/hooks/enhance-errors.sh",
        "condition": "[ \"$EXIT_CODE\" -ne 0 ]"
      }
    ]
  }
}
```

### Error Enhancement Script

Create `.claude/hooks/enhance-errors.sh`:

```bash
#!/bin/bash
ERROR_OUTPUT="$1"
FILE_PATH="$2"

# Parse and enhance error message
enhance_error() {
  local ERROR="$1"

  # Add color coding
  echo -e "\033[1;31m❌ Error Detected\033[0m"
  echo ""

  # Extract file and line info
  FILE=$(echo "$ERROR" | grep -oE '[a-zA-Z0-9_/.-]+\.(ts|js|py|go):[0-9]+' | head -1)
  if [ -n "$FILE" ]; then
    echo -e "\033[1;36m📍 Location:\033[0m $FILE"
  fi

  # Display original error
  echo -e "\033[1;33m📝 Error:\033[0m"
  echo "$ERROR"
  echo ""

  # Add suggestions based on error type
  suggest_fix "$ERROR"
}

suggest_fix() {
  local ERROR="$1"

  echo -e "\033[1;32m💡 Suggestions:\033[0m"

  if echo "$ERROR" | grep -qi "cannot find module"; then
    echo "  • Run 'npm install' to install dependencies"
    echo "  • Check if the module name is spelled correctly"
    echo "  • Verify the package is listed in package.json"
  elif echo "$ERROR" | grep -qi "is not defined"; then
    echo "  • Check if the variable is imported"
    echo "  • Verify the variable name spelling"
    echo "  • Ensure the variable is in scope"
  elif echo "$ERROR" | grep -qi "type.*is not assignable"; then
    echo "  • Check the expected type vs actual type"
    echo "  • Consider using type assertion or generic"
    echo "  • Verify the data structure matches the interface"
  elif echo "$ERROR" | grep -qi "syntax error"; then
    echo "  • Check for missing brackets, parentheses, or semicolons"
    echo "  • Verify quotes are properly closed"
    echo "  • Look for typos in keywords"
  fi
}

enhance_error "$ERROR_OUTPUT"
```

## Error Categories

### TypeScript/JavaScript Errors

```bash
#!/bin/bash
enhance_typescript_error() {
  local ERROR="$1"

  case "$ERROR" in
    *"TS2304"*)
      echo "Cannot find name - likely missing import or typo"
      suggest_import "$ERROR"
      ;;
    *"TS2322"*)
      echo "Type mismatch - check type compatibility"
      show_type_diff "$ERROR"
      ;;
    *"TS2339"*)
      echo "Property does not exist - check object shape"
      suggest_property "$ERROR"
      ;;
    *"TS2345"*)
      echo "Argument type mismatch - check function signature"
      show_function_signature "$ERROR"
      ;;
    *"TS7006"*)
      echo "Implicit any - add type annotation"
      suggest_type "$ERROR"
      ;;
  esac
}

suggest_import() {
  local ERROR="$1"
  local MISSING=$(echo "$ERROR" | grep -oP "Cannot find name '\K[^']+")

  echo "  Try adding:"
  echo "    import { $MISSING } from 'package-name';"
}
```

### Python Errors

```bash
#!/bin/bash
enhance_python_error() {
  local ERROR="$1"

  case "$ERROR" in
    *"ModuleNotFoundError"*)
      MODULE=$(echo "$ERROR" | grep -oP "No module named '\K[^']+")
      echo "Module '$MODULE' not found"
      echo "  Try: pip install $MODULE"
      ;;
    *"ImportError"*)
      echo "Import failed - check module path and installation"
      ;;
    *"IndentationError"*)
      echo "Indentation issue - check spaces vs tabs"
      echo "  Use consistent 4-space indentation"
      ;;
    *"SyntaxError"*)
      echo "Syntax error - common causes:"
      echo "  • Missing colon after if/for/def"
      echo "  • Unclosed parentheses or brackets"
      echo "  • Invalid string quotes"
      ;;
    *"TypeError"*)
      echo "Type operation failed"
      suggest_python_type_fix "$ERROR"
      ;;
    *"AttributeError"*)
      ATTR=$(echo "$ERROR" | grep -oP "has no attribute '\K[^']+")
      echo "Attribute '$ATTR' not found"
      echo "  Check object type and available attributes"
      ;;
  esac
}
```

### Build/Compile Errors

```bash
#!/bin/bash
enhance_build_error() {
  local ERROR="$1"
  local BUILD_TOOL="$2"

  case "$BUILD_TOOL" in
    webpack)
      if echo "$ERROR" | grep -qi "module not found"; then
        echo "Webpack can't resolve module"
        echo "  • Check import path is correct"
        echo "  • Verify file extension (.js, .ts, .jsx, .tsx)"
        echo "  • Check webpack aliases in config"
      fi
      ;;
    vite)
      if echo "$ERROR" | grep -qi "failed to resolve"; then
        echo "Vite can't resolve import"
        echo "  • Check vite.config.ts resolve.alias"
        echo "  • Ensure package is installed"
      fi
      ;;
    cargo)
      if echo "$ERROR" | grep -qi "cannot find"; then
        echo "Rust compilation error"
        echo "  • Check use statements"
        echo "  • Verify crate is in Cargo.toml"
      fi
      ;;
  esac
}
```

## Enhanced Error Display

### Formatted Output

```bash
#!/bin/bash
format_error() {
  local ERROR="$1"
  local FILE="$2"
  local LINE="$3"

  cat <<EOF
╔══════════════════════════════════════════════════════════════╗
║  ❌ ERROR                                                      ║
╠══════════════════════════════════════════════════════════════╣
║  📁 File: $FILE
║  📍 Line: $LINE
╠══════════════════════════════════════════════════════════════╣
║  📝 Message:
║  $ERROR
╠══════════════════════════════════════════════════════════════╣
║  💡 Quick Fixes:
$(suggest_fixes "$ERROR" | sed 's/^/║  /')
╚══════════════════════════════════════════════════════════════╝
EOF
}
```

### Code Context Display

```bash
#!/bin/bash
show_error_context() {
  local FILE="$1"
  local LINE="$2"
  local CONTEXT=3

  echo "📄 Code Context:"
  echo ""

  # Show lines around the error
  START=$((LINE - CONTEXT))
  END=$((LINE + CONTEXT))

  sed -n "${START},${END}p" "$FILE" | nl -ba -v $START | while read num content; do
    if [ "$num" -eq "$LINE" ]; then
      echo -e "\033[1;31m→ $num: $content\033[0m"
    else
      echo "  $num: $content"
    fi
  done
}
```

### Stack Trace Enhancement

```bash
#!/bin/bash
enhance_stack_trace() {
  local TRACE="$1"

  echo "📚 Enhanced Stack Trace:"
  echo ""

  echo "$TRACE" | while read line; do
    # Highlight relevant frames (exclude node_modules)
    if echo "$line" | grep -qv "node_modules"; then
      echo -e "\033[1;33m→ $line\033[0m"
    else
      echo "  $line"
    fi
  done
}
```

## Advanced Features

### Error Linking

```bash
#!/bin/bash
add_documentation_link() {
  local ERROR_CODE="$1"

  case "$ERROR_CODE" in
    TS*)
      echo "📚 Docs: https://typescript.tv/errors/#$ERROR_CODE"
      ;;
    E*)
      echo "📚 Docs: https://doc.rust-lang.org/error-index.html#$ERROR_CODE"
      ;;
  esac
}
```

### Similar Error History

```bash
#!/bin/bash
HISTORY_FILE=".claude/cache/error-history.jsonl"

check_error_history() {
  local ERROR_HASH=$(echo "$1" | md5sum | cut -d' ' -f1)

  if grep -q "$ERROR_HASH" "$HISTORY_FILE" 2>/dev/null; then
    PREVIOUS=$(grep "$ERROR_HASH" "$HISTORY_FILE" | tail -1 | jq -r '.fix')
    echo "🔄 You've seen this error before!"
    echo "   Previous fix: $PREVIOUS"
  fi
}

save_error_fix() {
  local ERROR="$1"
  local FIX="$2"
  local ERROR_HASH=$(echo "$ERROR" | md5sum | cut -d' ' -f1)

  echo "{\"hash\":\"$ERROR_HASH\",\"error\":\"$ERROR\",\"fix\":\"$FIX\",\"timestamp\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}" >> "$HISTORY_FILE"
}
```

### Auto-Fix Suggestions

```bash
#!/bin/bash
suggest_auto_fix() {
  local ERROR="$1"
  local FILE="$2"

  echo "🔧 Auto-fix available?"

  if echo "$ERROR" | grep -qi "missing semicolon"; then
    echo "  Run: npx eslint --fix $FILE"
  elif echo "$ERROR" | grep -qi "unused variable"; then
    echo "  Run: npx eslint --fix --rule 'no-unused-vars: error' $FILE"
  elif echo "$ERROR" | grep -qi "import/order"; then
    echo "  Run: npx eslint --fix --rule 'import/order: error' $FILE"
  fi
}
```

## Integration Examples

### ESLint Error Enhancement

```bash
#!/bin/bash
enhance_eslint_output() {
  npx eslint "$1" 2>&1 | while read line; do
    if echo "$line" | grep -qE "error|warning"; then
      # Parse and enhance
      RULE=$(echo "$line" | grep -oP '\s+\K[a-z-]+/[a-z-]+$' || echo "$line" | grep -oP '\s+\K[a-z-]+$')
      if [ -n "$RULE" ]; then
        echo "$line"
        echo "  📖 Rule: https://eslint.org/docs/rules/$RULE"
      else
        echo "$line"
      fi
    else
      echo "$line"
    fi
  done
}
```

## Best Practices

- **Parse error codes** for specific suggestions
- **Show relevant code context** around errors
- **Link to documentation** for complex errors
- **Track error history** to identify patterns
- **Suggest auto-fixes** when available

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Parsing fails | Update regex for error format |
| Missing suggestions | Add more error patterns |
| Slow enhancement | Cache parsed results |
| Wrong line numbers | Check error format parsing |

## Related

- [Code Validation Hooks](./02-code-validation.md)
- [Automated Lint Fixes](./13-automated-lint-fixes.md)
- [Logging and Analytics](./05-logging-analytics.md)
