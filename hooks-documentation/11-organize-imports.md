# Organize Imports

Automatically sort, group, and clean up imports after file changes to maintain consistent import organization.

## Overview

Import organization hooks analyze and restructure import statements according to configurable rules, removing unused imports and ensuring consistent ordering.

## How It Works

1. **Detect**: Monitor file changes for source files
2. **Analyze**: Parse import statements and usage
3. **Remove**: Delete unused imports
4. **Sort**: Order imports by type and alphabetically
5. **Group**: Organize into logical sections

## Configuration

### Basic Import Organization

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/organize-imports.sh \"$FILE_PATH\"",
        "condition": "echo $FILE_PATH | grep -E '\\.(ts|tsx|js|jsx|py)$'"
      }
    ]
  }
}
```

### Import Organization Script

Create `.claude/hooks/organize-imports.sh`:

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

case "$EXTENSION" in
  ts|tsx)
    # Use TypeScript organize imports
    npx organize-imports-cli "$FILE_PATH"
    ;;
  js|jsx)
    # Use ESLint with import plugin
    npx eslint --fix --rule 'import/order: error' "$FILE_PATH"
    ;;
  py)
    # Use isort for Python
    isort "$FILE_PATH"
    ;;
  go)
    # Go imports are handled by gofmt/goimports
    goimports -w "$FILE_PATH"
    ;;
esac
```

## Language-Specific Configurations

### TypeScript/JavaScript

#### ESLint Import Order

Create `.eslintrc.js`:

```javascript
module.exports = {
  plugins: ['import'],
  rules: {
    'import/order': [
      'error',
      {
        groups: [
          'builtin',      // Node.js built-in modules
          'external',     // npm packages
          'internal',     // Internal packages/aliases
          'parent',       // Parent directory imports
          'sibling',      // Same directory imports
          'index',        // Index file imports
          'object',       // Object imports
          'type'          // Type imports (TypeScript)
        ],
        'newlines-between': 'always',
        alphabetize: {
          order: 'asc',
          caseInsensitive: true
        },
        pathGroups: [
          {
            pattern: '@/**',
            group: 'internal',
            position: 'before'
          }
        ]
      }
    ],
    'import/no-unused-modules': 'warn',
    'import/no-duplicates': 'error'
  }
};
```

#### organize-imports-cli

```bash
# Install
npm install -D organize-imports-cli

# Configure in tsconfig.json
{
  "compilerOptions": {
    "importSorting": true
  }
}

# Run
npx organize-imports-cli tsconfig.json
```

### Python (isort)

Create `pyproject.toml`:

```toml
[tool.isort]
profile = "black"
line_length = 88
multi_line_output = 3
include_trailing_comma = true
force_grid_wrap = 0
use_parentheses = true
ensure_newline_before_comments = true

# Import sections
sections = [
    "FUTURE",
    "STDLIB",
    "THIRDPARTY",
    "FIRSTPARTY",
    "LOCALFOLDER"
]

# Known first-party packages
known_first_party = ["myproject"]

# Skip files
skip = [".git", "node_modules", "venv"]
```

```bash
# Run isort
isort src/

# Check without modifying
isort --check-only src/
```

### Go (goimports)

```bash
# Install goimports
go install golang.org/x/tools/cmd/goimports@latest

# Run on file
goimports -w "$FILE_PATH"

# Run on package
goimports -w ./...
```

### Rust (rustfmt)

Create `rustfmt.toml`:

```toml
imports_granularity = "Crate"
group_imports = "StdExternalCrate"
reorder_imports = true
```

## Import Grouping Patterns

### Standard Grouping Order

```typescript
// 1. Node.js built-in modules
import fs from 'fs';
import path from 'path';

// 2. External packages (npm)
import React from 'react';
import axios from 'axios';

// 3. Internal packages/aliases
import { api } from '@/lib/api';
import { Button } from '@/components';

// 4. Parent directory imports
import { config } from '../config';

// 5. Sibling imports
import { utils } from './utils';

// 6. Type imports (TypeScript)
import type { User } from './types';
```

### Python Standard Grouping

```python
# 1. Future imports
from __future__ import annotations

# 2. Standard library
import os
import sys
from pathlib import Path

# 3. Third-party packages
import numpy as np
import pandas as pd
from flask import Flask

# 4. First-party/Local imports
from myproject.core import engine
from myproject.utils import helpers

# 5. Local folder imports
from .models import User
from .views import home
```

## Advanced Configurations

### Remove Unused Imports

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

case "$EXTENSION" in
  ts|tsx)
    # TypeScript - use ts-prune or eslint
    npx eslint --fix --rule 'no-unused-vars: error' "$FILE_PATH"
    ;;
  py)
    # Python - use autoflake
    autoflake --in-place --remove-all-unused-imports "$FILE_PATH"
    ;;
  js|jsx)
    # JavaScript - use eslint
    npx eslint --fix --rule 'no-unused-vars: error' "$FILE_PATH"
    ;;
esac
```

### Auto-Add Missing Imports

```bash
#!/bin/bash
# TypeScript - auto-import with ts-auto-import
FILE_PATH="$1"

# Check for undefined identifiers and suggest imports
npx ts-auto-import "$FILE_PATH"
```

### Import Alias Resolution

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@lib/*": ["src/lib/*"],
      "@utils/*": ["src/utils/*"]
    }
  }
}
```

### Enforce Consistent Import Style

```javascript
// ESLint rules for consistent imports
{
  rules: {
    // Prefer named imports
    'import/prefer-default-export': 'off',
    'import/no-default-export': 'warn',

    // Consistent type imports (TypeScript)
    '@typescript-eslint/consistent-type-imports': [
      'error',
      { prefer: 'type-imports' }
    ],

    // No relative parent imports
    'import/no-relative-parent-imports': 'warn'
  }
}
```

## Example Transformations

### Before

```typescript
import {useEffect} from 'react'
import axios from 'axios'
import {User} from './types'
import fs from 'fs'
import { Button } from '@/components/Button'
import {useState} from 'react'
import path from 'path'
import { api } from '@/lib/api'
```

### After

```typescript
import fs from 'fs';
import path from 'path';

import axios from 'axios';
import { useEffect, useState } from 'react';

import { api } from '@/lib/api';
import { Button } from '@/components/Button';

import type { User } from './types';
```

## Integration with Editors

### VS Code Settings

```json
{
  "editor.codeActionsOnSave": {
    "source.organizeImports": true
  },
  "typescript.preferences.importModuleSpecifier": "relative",
  "javascript.preferences.importModuleSpecifier": "relative"
}
```

### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

STAGED_FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.(ts|tsx|js|jsx|py)$')

for file in $STAGED_FILES; do
  .claude/hooks/organize-imports.sh "$file"
  git add "$file"
done
```

## Best Practices

- **Configure project-wide rules** for consistency
- **Automate on save/commit** to reduce manual effort
- **Use path aliases** for cleaner imports
- **Remove unused imports** to reduce bundle size
- **Group by purpose** not just alphabetically

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Imports keep reordering | Check for conflicting editor settings |
| Type imports mixed in | Enable separate type import rules |
| Aliases not resolving | Verify tsconfig/jsconfig paths |
| Circular imports | Use import analysis tools |

## Related

- [Auto-Formatting Code](./01-auto-formatting.md)
- [Automated Lint Fixes](./13-automated-lint-fixes.md)
