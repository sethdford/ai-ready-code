# Session Automation

Automate session setup, teardown, and recurring tasks to streamline your development workflow.

## Overview

Session automation hooks handle initialization, cleanup, and periodic tasks that run at specific points during Claude Code sessions.

## How It Works

1. **Session Start**: Initialize environment, load context, start services
2. **During Session**: Run periodic checks, sync state, maintain connections
3. **Session End**: Clean up resources, save state, generate reports

## Configuration

### Session Start Hook

```json
{
  "hooks": {
    "SessionStart": [
      {
        "command": ".claude/hooks/session-init.sh"
      }
    ]
  }
}
```

### Session End Hook

```json
{
  "hooks": {
    "SessionEnd": [
      {
        "command": ".claude/hooks/session-cleanup.sh"
      }
    ]
  }
}
```

## Session Initialization

### Environment Setup Script

Create `.claude/hooks/session-init.sh`:

```bash
#!/bin/bash
echo "Initializing Claude Code session..."

# Load environment variables
if [ -f ".env.local" ]; then
  export $(cat .env.local | grep -v '^#' | xargs)
fi

# Check required tools
REQUIRED_TOOLS="node npm git"
for tool in $REQUIRED_TOOLS; do
  if ! command -v $tool &>/dev/null; then
    echo "WARNING: $tool is not installed"
  fi
done

# Start development services
if [ -f "docker-compose.yml" ]; then
  echo "Starting Docker services..."
  docker-compose up -d
fi

# Install dependencies if needed
if [ -f "package.json" ] && [ ! -d "node_modules" ]; then
  echo "Installing npm dependencies..."
  npm install
fi

# Load project context
if [ -f ".claude/context.md" ]; then
  echo "Project context loaded from .claude/context.md"
fi

echo "Session initialized successfully"
```

### Database Setup

```bash
#!/bin/bash
# Initialize development database

DB_CONTAINER="dev-postgres"

# Start database if not running
if ! docker ps | grep -q "$DB_CONTAINER"; then
  echo "Starting database container..."
  docker run -d \
    --name "$DB_CONTAINER" \
    -e POSTGRES_PASSWORD=devpassword \
    -p 5432:5432 \
    postgres:15

  # Wait for database to be ready
  sleep 5
fi

# Run migrations
if [ -f "migrations/run.sh" ]; then
  echo "Running database migrations..."
  ./migrations/run.sh
fi
```

### Context Loading

```bash
#!/bin/bash
# Load project context for Claude

CONTEXT_FILE=".claude/session-context.json"

# Gather project info
cat > "$CONTEXT_FILE" <<EOF
{
  "project_name": "$(basename $(pwd))",
  "git_branch": "$(git rev-parse --abbrev-ref HEAD 2>/dev/null)",
  "last_commit": "$(git log -1 --pretty=format:'%s' 2>/dev/null)",
  "open_issues": $(git stash list | wc -l),
  "node_version": "$(node -v 2>/dev/null)",
  "python_version": "$(python3 --version 2>/dev/null | cut -d' ' -f2)"
}
EOF

echo "Session context saved to $CONTEXT_FILE"
```

## Session Cleanup

### Cleanup Script

Create `.claude/hooks/session-cleanup.sh`:

```bash
#!/bin/bash
echo "Cleaning up Claude Code session..."

# Stop development services
if [ -f "docker-compose.yml" ]; then
  echo "Stopping Docker services..."
  docker-compose down
fi

# Clean temporary files
rm -rf .claude/cache/*
rm -rf .claude/tmp/*

# Save session state
SESSION_END=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
echo "{\"session_end\": \"$SESSION_END\"}" >> ".claude/logs/sessions.jsonl"

# Generate session report
.claude/hooks/generate-report.sh

echo "Session cleanup complete"
```

### State Preservation

```bash
#!/bin/bash
# Save work in progress before session ends

STATE_FILE=".claude/session-state.json"

# Save open file list
OPEN_FILES=$(git status --short | awk '{print $2}' | jq -R -s 'split("\n") | map(select(length > 0))')

# Save current branch and position
cat > "$STATE_FILE" <<EOF
{
  "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "branch": "$(git rev-parse --abbrev-ref HEAD)",
  "commit": "$(git rev-parse HEAD)",
  "modified_files": $OPEN_FILES,
  "stash_count": $(git stash list | wc -l)
}
EOF

# Auto-stash uncommitted changes
if [ -n "$(git status --porcelain)" ]; then
  git stash push -m "Claude Code session auto-stash $(date +%Y%m%d-%H%M%S)"
  echo "Uncommitted changes stashed"
fi
```

## Periodic Tasks

### Heartbeat/Keep-Alive

```bash
#!/bin/bash
# Keep services alive during session

HEARTBEAT_INTERVAL=300  # 5 minutes

while true; do
  # Ping database
  pg_isready -h localhost -p 5432 || docker start dev-postgres

  # Refresh tokens if needed
  if [ -f ".claude/tokens/refresh.sh" ]; then
    .claude/tokens/refresh.sh
  fi

  sleep $HEARTBEAT_INTERVAL
done
```

### Auto-Save Progress

```bash
#!/bin/bash
# Periodically commit work-in-progress

AUTOSAVE_INTERVAL=600  # 10 minutes
WIP_BRANCH="wip/$(date +%Y%m%d)"

while true; do
  sleep $AUTOSAVE_INTERVAL

  # Check for changes
  if [ -n "$(git status --porcelain)" ]; then
    # Create or switch to WIP branch
    git checkout -B "$WIP_BRANCH" 2>/dev/null

    # Commit changes
    git add -A
    git commit -m "WIP: Auto-save $(date +%H:%M:%S)" --no-verify

    echo "Auto-saved at $(date)"
  fi
done
```

## Advanced Configurations

### Multi-Project Sessions

```bash
#!/bin/bash
# Initialize multiple related projects

PROJECTS=("frontend" "backend" "shared")

for project in "${PROJECTS[@]}"; do
  if [ -d "../$project" ]; then
    echo "Initializing $project..."
    (cd "../$project" && npm install &)
  fi
done

# Wait for all background jobs
wait
echo "All projects initialized"
```

### Development Server Management

```bash
#!/bin/bash
# Manage development servers

PID_FILE=".claude/pids"
mkdir -p "$(dirname $PID_FILE)"

start_servers() {
  # Start frontend dev server
  npm run dev &
  echo "frontend:$!" >> "$PID_FILE"

  # Start backend server
  npm run server &
  echo "backend:$!" >> "$PID_FILE"

  # Start mock API
  npx json-server db.json &
  echo "mock-api:$!" >> "$PID_FILE"
}

stop_servers() {
  if [ -f "$PID_FILE" ]; then
    while read line; do
      NAME=$(echo "$line" | cut -d: -f1)
      PID=$(echo "$line" | cut -d: -f2)
      echo "Stopping $NAME (PID: $PID)"
      kill "$PID" 2>/dev/null
    done < "$PID_FILE"
    rm "$PID_FILE"
  fi
}

# Handle script arguments
case "$1" in
  start) start_servers ;;
  stop) stop_servers ;;
  restart) stop_servers; start_servers ;;
esac
```

### Session Resume

```bash
#!/bin/bash
# Resume previous session state

STATE_FILE=".claude/session-state.json"

if [ -f "$STATE_FILE" ]; then
  echo "Found previous session state..."

  # Restore branch
  BRANCH=$(jq -r '.branch' "$STATE_FILE")
  git checkout "$BRANCH" 2>/dev/null

  # Pop auto-stash if exists
  STASH_MSG=$(git stash list | grep "Claude Code session auto-stash" | head -1)
  if [ -n "$STASH_MSG" ]; then
    echo "Restoring auto-stashed changes..."
    git stash pop
  fi

  # Show what was in progress
  echo "Previously modified files:"
  jq -r '.modified_files[]' "$STATE_FILE"
fi
```

## Best Practices

- **Keep initialization fast** - defer heavy tasks
- **Clean up resources** to avoid orphaned processes
- **Save state** for session resumption
- **Use background processes** for long-running services
- **Handle interrupts gracefully** with trap handlers

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Session start slow | Parallelize initialization tasks |
| Orphaned processes | Use PID files and cleanup scripts |
| Lost work on crash | Enable periodic auto-save |
| Environment not loaded | Check shell profile sourcing |

## Related

- [Logging and Analytics](./05-logging-analytics.md)
- [Custom Notifications](./06-custom-notifications.md)
