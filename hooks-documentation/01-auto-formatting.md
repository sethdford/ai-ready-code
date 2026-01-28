# Auto-Formatting Code

Automatically format code after file edits to maintain consistent style throughout your projects without manual intervention.

## Overview

Auto-formatting hooks trigger after Write or Edit tool calls, detecting file types and applying language-specific formatters like Prettier, Black, gofmt, or rustfmt.

## How It Works

1. **Activation**: Runs after Write or Edit tool calls
2. **File Detection**: Examines file extensions to identify types
3. **Formatter Execution**: Applies appropriate language-specific tools
4. **User Notification**: Reports formatting completion status
5. **Error Resilience**: Continues functioning even when formatting encounters issues

## Configuration

### Basic Setup (Single Language)

For JavaScript/TypeScript projects:

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Write|Edit",
        "command": "prettier --write \"$FILE_PATH\"",
        "condition": "echo $FILE_PATH | grep -E '\\.(js|ts|jsx|tsx)$'"
      }
    ]
  }
}
```

### Multi-Language Script

Create `.claude/hooks/format.sh`:

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

case "$EXTENSION" in
  js|ts|jsx|tsx|json|css|md)
    npx prettier --write "$FILE_PATH"
    ;;
  py)
    black "$FILE_PATH"
    ;;
  go)
    gofmt -w "$FILE_PATH"
    ;;
  rs)
    rustfmt "$FILE_PATH"
    ;;
  java)
    google-java-format -i "$FILE_PATH"
    ;;
  *)
    echo "No formatter configured for .$EXTENSION files"
    ;;
esac
```

### Hook Configuration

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

## Advanced Configurations

### Custom Configuration Files

```bash
# Point to project-specific config
npx prettier --write --config .prettierrc "$FILE_PATH"
black --config pyproject.toml "$FILE_PATH"
```

### Combined Formatting and Linting

```bash
#!/bin/bash
FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

case "$EXTENSION" in
  js|ts|jsx|tsx)
    npx prettier --write "$FILE_PATH"
    npx eslint --fix "$FILE_PATH"
    ;;
  py)
    black "$FILE_PATH"
    flake8 "$FILE_PATH"
    ;;
esac
```

### Directory-Specific Formatting

```bash
#!/bin/bash
FILE_PATH="$1"

# Only format files in src/ or packages/
if [[ "$FILE_PATH" == src/* ]] || [[ "$FILE_PATH" == packages/* ]]; then
  npx prettier --write "$FILE_PATH"
fi
```

## Example Transformations

### Before (React Component)

```jsx
import {useState,useEffect} from 'react'
import axios from 'axios'
import {Button} from './components'

export function UserProfile({userId}){
const [user,setUser]=useState(null)
useEffect(()=>{axios.get(`/api/users/${userId}`).then(r=>setUser(r.data))},[userId])
return <div><h1>{user?.name}</h1><Button onClick={()=>setUser(null)}>Logout</Button></div>
}
```

### After (Formatted)

```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';
import { Button } from './components';

export function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    axios.get(`/api/users/${userId}`).then((r) => setUser(r.data));
  }, [userId]);

  return (
    <div>
      <h1>{user?.name}</h1>
      <Button onClick={() => setUser(null)}>Logout</Button>
    </div>
  );
}
```

## Best Practices

- **Test in dry-run mode** before enabling hooks
- **Commit config files** (`.prettierrc`, `pyproject.toml`) to version control
- **Adjust timeouts** for large files
- **Allow graceful failure** so hooks don't block work
- **Maintain consistency** with existing Git hooks

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Formatter not found | Ensure formatter is installed globally or in project |
| Syntax errors after formatting | Check formatter version compatibility |
| Slow performance | Consider formatting only on save, not every edit |
| Conflicts with editor formatting | Disable editor auto-format or align configs |

## Related

- [Automated Lint Fixes](./13-automated-lint-fixes.md)
- [Organize Imports](./11-organize-imports.md)
- [Code Validation Hooks](./02-code-validation.md)
