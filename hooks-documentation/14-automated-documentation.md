# Automated Documentation

Automatically generate and update documentation as code changes to keep docs always in sync.

## Overview

Automated documentation hooks detect code changes and trigger documentation generation, updating API docs, READMEs, and other documentation artifacts.

## How It Works

1. **Monitor**: Watch for changes to source files
2. **Extract**: Parse code for documentation-relevant information
3. **Generate**: Create or update documentation files
4. **Validate**: Ensure documentation builds correctly

## Configuration

### Basic Documentation Hook

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/update-docs.sh \"$FILE_PATH\"",
        "condition": "echo $FILE_PATH | grep -E '\\.(ts|py|go)$'"
      }
    ]
  }
}
```

### Documentation Update Script

Create `.claude/hooks/update-docs.sh`:

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

echo "Updating documentation for $FILE_PATH..."

case "$EXTENSION" in
  ts|tsx)
    # Generate TypeScript docs
    npx typedoc --out docs/api src/
    ;;
  py)
    # Generate Python docs
    cd docs && make html
    ;;
  go)
    # Generate Go docs
    go doc -all ./... > docs/api.md
    ;;
esac
```

## Documentation Types

### API Documentation

#### TypeScript (TypeDoc)

```bash
# Install TypeDoc
npm install -D typedoc typedoc-plugin-markdown

# typedoc.json configuration
{
  "entryPoints": ["src/index.ts"],
  "out": "docs/api",
  "plugin": ["typedoc-plugin-markdown"],
  "exclude": ["**/*.test.ts", "**/*.spec.ts"],
  "excludePrivate": true,
  "excludeInternal": true
}
```

```bash
#!/bin/bash
# Generate on source change
if [[ "$FILE_PATH" == src/*.ts ]]; then
  npx typedoc
fi
```

#### Python (Sphinx)

```bash
# docs/conf.py
extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.napoleon',
    'sphinx.ext.viewcode',
    'sphinx_autodoc_typehints'
]

# Auto-generate API docs
autodoc_default_options = {
    'members': True,
    'undoc-members': True,
    'show-inheritance': True
}
```

```bash
#!/bin/bash
# Generate Sphinx docs
if [[ "$FILE_PATH" == *.py ]]; then
  cd docs
  sphinx-apidoc -f -o source/ ../src/
  make html
fi
```

#### Go (godoc)

```bash
#!/bin/bash
# Generate Go documentation
if [[ "$FILE_PATH" == *.go ]]; then
  # Generate markdown docs
  gomarkdoc ./... > docs/api.md

  # Or serve locally
  # godoc -http=:6060
fi
```

### README Generation

```bash
#!/bin/bash
# Auto-update README sections

FILE_PATH="$1"
README="README.md"

# Update installation section from package.json
if [[ "$FILE_PATH" == "package.json" ]]; then
  VERSION=$(jq -r '.version' package.json)
  NAME=$(jq -r '.name' package.json)

  # Update version in README
  sed -i "s/npm install $NAME@[0-9.]*/npm install $NAME@$VERSION/" "$README"
fi

# Update CLI usage from --help output
if [[ "$FILE_PATH" == "src/cli.ts" ]]; then
  USAGE=$(npx ts-node src/cli.ts --help 2>/dev/null)

  # Replace usage section in README
  awk -v usage="$USAGE" '
    /^## Usage$/{p=1; print; print "```"; print usage; print "```"; next}
    /^## /{p=0}
    !p
  ' "$README" > "${README}.tmp" && mv "${README}.tmp" "$README"
fi
```

### JSDoc/Docstring Extraction

```bash
#!/bin/bash
# Extract JSDoc comments to markdown

FILE_PATH="$1"
DOC_DIR="docs/components"
mkdir -p "$DOC_DIR"

if [[ "$FILE_PATH" == src/components/*.tsx ]]; then
  COMPONENT=$(basename "$FILE_PATH" .tsx)

  # Use react-docgen for component docs
  npx react-docgen "$FILE_PATH" --resolver findAllComponentDefinitions | \
    jq -r '.[0] | "# \(.displayName)\n\n\(.description)\n\n## Props\n\n| Prop | Type | Required | Description |\n|------|------|----------|-------------|\n" + (.props | to_entries | map("| \(.key) | `\(.value.type.name // "any")` | \(.value.required // false) | \(.value.description // "") |") | join("\n"))' \
    > "$DOC_DIR/${COMPONENT}.md"
fi
```

### Changelog Generation

```bash
#!/bin/bash
# Generate changelog from git commits

generate_changelog() {
  LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null)

  if [ -n "$LAST_TAG" ]; then
    RANGE="$LAST_TAG..HEAD"
  else
    RANGE="HEAD"
  fi

  cat > CHANGELOG.md <<EOF
# Changelog

## [Unreleased]

### Added
$(git log $RANGE --pretty=format:"- %s" --grep="^feat:" | sed 's/^- feat: /- /')

### Changed
$(git log $RANGE --pretty=format:"- %s" --grep="^refactor:" | sed 's/^- refactor: /- /')

### Fixed
$(git log $RANGE --pretty=format:"- %s" --grep="^fix:" | sed 's/^- fix: /- /')

### Documentation
$(git log $RANGE --pretty=format:"- %s" --grep="^docs:" | sed 's/^- docs: /- /')
EOF
}
```

## Advanced Configurations

### Multi-Format Output

```bash
#!/bin/bash
# Generate docs in multiple formats

FILE_PATH="$1"

if [[ "$FILE_PATH" == src/*.ts ]]; then
  echo "Generating documentation in multiple formats..."

  # HTML
  npx typedoc --out docs/html src/

  # Markdown
  npx typedoc --plugin typedoc-plugin-markdown --out docs/md src/

  # JSON (for programmatic access)
  npx typedoc --json docs/api.json src/
fi
```

### Conditional Generation

```bash
#!/bin/bash
# Only regenerate when exports change

FILE_PATH="$1"
EXPORTS_CACHE=".claude/cache/exports.txt"

# Extract current exports
CURRENT_EXPORTS=$(grep -E "^export" "$FILE_PATH" | sort)

# Compare with cached
if [ -f "$EXPORTS_CACHE" ]; then
  CACHED_EXPORTS=$(cat "$EXPORTS_CACHE")
  if [ "$CURRENT_EXPORTS" = "$CACHED_EXPORTS" ]; then
    echo "No export changes, skipping doc generation"
    exit 0
  fi
fi

# Update cache and generate
echo "$CURRENT_EXPORTS" > "$EXPORTS_CACHE"
npx typedoc
```

### Documentation Validation

```bash
#!/bin/bash
# Validate documentation after generation

validate_docs() {
  local DOC_DIR="$1"

  # Check for broken links
  npx markdown-link-check "$DOC_DIR/**/*.md"

  # Check for missing docs
  for file in src/**/*.ts; do
    BASENAME=$(basename "$file" .ts)
    if [ ! -f "$DOC_DIR/${BASENAME}.md" ]; then
      echo "WARNING: Missing docs for $file"
    fi
  done

  # Validate code examples
  npx ts-node scripts/validate-examples.ts
}
```

### Template-Based Generation

```bash
#!/bin/bash
# Generate docs from templates

FILE_PATH="$1"
TEMPLATE_DIR=".claude/doc-templates"
DOC_DIR="docs/api"

generate_from_template() {
  local SOURCE="$1"
  local TEMPLATE="$2"
  local OUTPUT="$3"

  # Extract metadata from source
  NAME=$(grep -oP 'export (class|function) \K\w+' "$SOURCE" | head -1)
  DESCRIPTION=$(grep -oP '^\s*\*\s*\K[^@].*' "$SOURCE" | head -1)

  # Apply template
  sed "s/{{NAME}}/$NAME/g; s/{{DESCRIPTION}}/$DESCRIPTION/g" \
    "$TEMPLATE" > "$OUTPUT"
}

if [[ "$FILE_PATH" == src/components/*.tsx ]]; then
  BASENAME=$(basename "$FILE_PATH" .tsx)
  generate_from_template "$FILE_PATH" "$TEMPLATE_DIR/component.md" "$DOC_DIR/${BASENAME}.md"
fi
```

## Documentation Standards

### JSDoc Comments

```typescript
/**
 * Calculates the total price including tax.
 *
 * @param price - The base price of the item
 * @param taxRate - The tax rate as a decimal (e.g., 0.08 for 8%)
 * @returns The total price including tax
 *
 * @example
 * ```typescript
 * const total = calculateTotal(100, 0.08);
 * console.log(total); // 108
 * ```
 */
export function calculateTotal(price: number, taxRate: number): number {
  return price * (1 + taxRate);
}
```

### Python Docstrings

```python
def calculate_total(price: float, tax_rate: float) -> float:
    """
    Calculate the total price including tax.

    Args:
        price: The base price of the item.
        tax_rate: The tax rate as a decimal (e.g., 0.08 for 8%).

    Returns:
        The total price including tax.

    Example:
        >>> calculate_total(100, 0.08)
        108.0
    """
    return price * (1 + tax_rate)
```

## Best Practices

- **Document as you code** with inline comments
- **Keep examples runnable** and tested
- **Version documentation** with code
- **Automate link checking** to catch broken refs
- **Generate from source** to prevent drift

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Docs out of sync | Increase hook trigger scope |
| Missing exports | Check extraction patterns |
| Slow generation | Use incremental generation |
| Build failures | Validate source before generating |

## Related

- [Documentation Sync](./03-documentation-sync.md)
- [Git Workflow Hooks](./04-git-workflow.md)
