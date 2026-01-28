# Documentation Sync

Automatically keep documentation in sync with code changes to ensure docs never become stale.

## Overview

Documentation sync hooks detect when code changes affect documented functionality and trigger updates to corresponding documentation files.

## How It Works

1. **Monitor**: Watches for changes to source files
2. **Detect**: Identifies documentation that references changed code
3. **Update**: Triggers documentation regeneration or flags for review
4. **Validate**: Ensures documentation builds successfully

## Configuration

### Basic README Update

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/sync-docs.sh \"$FILE_PATH\"",
        "condition": "echo $FILE_PATH | grep -E '\\.(ts|py|go)$'"
      }
    ]
  }
}
```

### Documentation Sync Script

Create `.claude/hooks/sync-docs.sh`:

```bash
#!/bin/bash
FILE_PATH="$1"
BASENAME=$(basename "$FILE_PATH" | sed 's/\.[^.]*$//')

# Check if corresponding doc exists
DOC_PATH="docs/${BASENAME}.md"
if [ -f "$DOC_PATH" ]; then
  echo "Documentation may need update: $DOC_PATH"
  echo "Source file changed: $FILE_PATH"
fi

# Regenerate API docs if source changed
if [[ "$FILE_PATH" == src/api/* ]]; then
  echo "Regenerating API documentation..."
  npm run docs:api
fi

# Update README if main entry point changed
if [[ "$FILE_PATH" == "src/index.ts" ]] || [[ "$FILE_PATH" == "main.go" ]]; then
  echo "Main entry point changed - consider updating README.md"
fi
```

## Documentation Types

### API Documentation

```bash
#!/bin/bash
# TypeScript API docs with TypeDoc
if [[ "$FILE_PATH" == src/*.ts ]]; then
  npx typedoc --out docs/api src/
fi

# Python API docs with Sphinx
if [[ "$FILE_PATH" == *.py ]]; then
  cd docs && make html
fi

# Go API docs with godoc
if [[ "$FILE_PATH" == *.go ]]; then
  go doc -all ./... > docs/api.txt
fi
```

### JSDoc/Docstring Extraction

```bash
#!/bin/bash
FILE_PATH="$1"

# Extract and update component documentation
if [[ "$FILE_PATH" == src/components/*.tsx ]]; then
  COMPONENT_NAME=$(basename "$FILE_PATH" .tsx)

  # Extract props interface and generate docs
  npx react-docgen "$FILE_PATH" -o "docs/components/${COMPONENT_NAME}.json"
fi
```

### Changelog Updates

```bash
#!/bin/bash
# Append to CHANGELOG when significant files change
if [[ "$FILE_PATH" == src/core/* ]]; then
  CHANGE_DATE=$(date +%Y-%m-%d)
  CHANGE_MSG="Modified: $(basename $FILE_PATH)"

  # Check if entry already exists for today
  if ! grep -q "$CHANGE_DATE" CHANGELOG.md; then
    echo -e "\n## [$CHANGE_DATE]\n\n### Changed\n\n- $CHANGE_MSG" >> CHANGELOG.md
  fi
fi
```

## Advanced Configurations

### Cross-Reference Validation

```bash
#!/bin/bash
# Validate that all exported functions are documented
FILE_PATH="$1"

if [[ "$FILE_PATH" == *.ts ]]; then
  # Extract exported function names
  EXPORTS=$(grep -E "^export (function|const|class)" "$FILE_PATH" | \
    sed 's/export \(function\|const\|class\) \([a-zA-Z_]*\).*/\2/')

  for EXPORT in $EXPORTS; do
    if ! grep -q "$EXPORT" docs/api/*.md; then
      echo "WARNING: $EXPORT is not documented"
    fi
  done
fi
```

### Version-Aware Documentation

```bash
#!/bin/bash
# Update version references in docs
VERSION=$(cat package.json | jq -r '.version')

# Update installation docs with current version
sed -i "s/npm install mypackage@[0-9.]*/npm install mypackage@$VERSION/" docs/installation.md
```

### Multi-Format Documentation

```bash
#!/bin/bash
FILE_PATH="$1"

# Generate multiple documentation formats
if [[ "$FILE_PATH" == src/*.ts ]]; then
  echo "Generating documentation in multiple formats..."

  # Markdown
  npx typedoc --out docs/md --plugin typedoc-plugin-markdown src/

  # HTML
  npx typedoc --out docs/html src/

  # JSON (for programmatic access)
  npx typedoc --json docs/api.json src/
fi
```

## Documentation Structure

```
project/
├── src/
│   ├── index.ts
│   └── components/
├── docs/
│   ├── README.md
│   ├── api/
│   │   ├── index.md
│   │   └── components.md
│   ├── guides/
│   │   └── getting-started.md
│   └── changelog.md
└── .claude/
    └── hooks/
        └── sync-docs.sh
```

## Best Practices

- **Keep docs close to code** when possible (JSDoc, docstrings)
- **Automate API doc generation** to reduce manual effort
- **Version documentation** alongside code
- **Validate links** to ensure docs don't have broken references
- **Review generated docs** before committing

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Stale documentation | Add pre-commit hooks to validate |
| Missing docs for new exports | Add validation to CI pipeline |
| Broken internal links | Use link checking tools |
| Out-of-date examples | Keep examples as runnable tests |

## Related

- [Automated Documentation](./14-automated-documentation.md)
- [Git Workflow Hooks](./04-git-workflow.md)
