# Logging and Analytics

Track Claude Code usage, measure productivity, and gather insights with logging and analytics hooks.

## Overview

Logging hooks capture events, tool usage, and session metrics to help teams understand AI-assisted development patterns and optimize workflows.

## How It Works

1. **Capture**: Record tool calls, file changes, and session events
2. **Store**: Write to log files, databases, or analytics services
3. **Aggregate**: Compile metrics across sessions
4. **Analyze**: Generate reports and insights

## Configuration

### Basic Event Logging

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": ".*",
        "command": ".claude/hooks/log-event.sh \"$TOOL_NAME\" \"$FILE_PATH\""
      }
    ]
  }
}
```

### Event Logging Script

Create `.claude/hooks/log-event.sh`:

```bash
#!/bin/bash
TOOL_NAME="$1"
FILE_PATH="$2"
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
LOG_FILE=".claude/logs/activity-$(date +%Y-%m-%d).log"

# Ensure log directory exists
mkdir -p .claude/logs

# Log in JSON format
echo "{\"timestamp\":\"$TIMESTAMP\",\"tool\":\"$TOOL_NAME\",\"file\":\"$FILE_PATH\"}" >> "$LOG_FILE"
```

## Logging Categories

### Tool Usage Tracking

```bash
#!/bin/bash
LOG_FILE=".claude/logs/tool-usage.jsonl"

log_tool_usage() {
  local TOOL="$1"
  local STATUS="$2"
  local DURATION="$3"

  cat >> "$LOG_FILE" <<EOF
{"tool":"$TOOL","status":"$STATUS","duration_ms":$DURATION,"timestamp":"$(date -u +%Y-%m-%dT%H:%M:%SZ)"}
EOF
}

# Track timing
START=$(date +%s%N)
# ... tool execution ...
END=$(date +%s%N)
DURATION=$(( (END - START) / 1000000 ))

log_tool_usage "$TOOL_NAME" "success" "$DURATION"
```

### File Change Tracking

```bash
#!/bin/bash
FILE_PATH="$1"
CHANGE_TYPE="$2"  # Write, Edit, Delete

LOG_FILE=".claude/logs/file-changes.jsonl"

# Get file stats
if [ -f "$FILE_PATH" ]; then
  LINES=$(wc -l < "$FILE_PATH")
  SIZE=$(stat -f%z "$FILE_PATH" 2>/dev/null || stat -c%s "$FILE_PATH")
  EXTENSION="${FILE_PATH##*.}"
else
  LINES=0
  SIZE=0
  EXTENSION=""
fi

cat >> "$LOG_FILE" <<EOF
{"file":"$FILE_PATH","change":"$CHANGE_TYPE","lines":$LINES,"bytes":$SIZE,"ext":"$EXTENSION","timestamp":"$(date -u +%Y-%m-%dT%H:%M:%SZ)"}
EOF
```

### Session Metrics

```bash
#!/bin/bash
SESSION_LOG=".claude/logs/session-$(date +%Y%m%d-%H%M%S).json"

# Initialize session
init_session() {
  cat > "$SESSION_LOG" <<EOF
{
  "session_start": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "events": []
}
EOF
}

# End session with summary
end_session() {
  TOOL_COUNT=$(jq '.events | length' "$SESSION_LOG")
  FILE_COUNT=$(jq '.events | map(.file) | unique | length' "$SESSION_LOG")

  jq --arg end "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
     --argjson tools "$TOOL_COUNT" \
     --argjson files "$FILE_COUNT" \
     '. + {session_end: $end, total_tools: $tools, total_files: $files}' \
     "$SESSION_LOG" > "${SESSION_LOG}.tmp" && mv "${SESSION_LOG}.tmp" "$SESSION_LOG"
}
```

## Analytics Integrations

### Send to Analytics Service

```bash
#!/bin/bash
# Send events to analytics endpoint

ANALYTICS_URL="${ANALYTICS_ENDPOINT:-http://localhost:3000/events}"
API_KEY="${ANALYTICS_API_KEY:-}"

send_event() {
  local EVENT_DATA="$1"

  curl -s -X POST "$ANALYTICS_URL" \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $API_KEY" \
    -d "$EVENT_DATA"
}

# Queue events for batch sending
queue_event() {
  local EVENT="$1"
  echo "$EVENT" >> ".claude/logs/event-queue.jsonl"
}

# Flush queue (call periodically or on session end)
flush_events() {
  if [ -f ".claude/logs/event-queue.jsonl" ]; then
    while read -r event; do
      send_event "$event"
    done < ".claude/logs/event-queue.jsonl"
    rm ".claude/logs/event-queue.jsonl"
  fi
}
```

### Database Logging

```bash
#!/bin/bash
# Log to SQLite database

DB_FILE=".claude/logs/analytics.db"

# Initialize database
init_db() {
  sqlite3 "$DB_FILE" <<EOF
CREATE TABLE IF NOT EXISTS events (
  id INTEGER PRIMARY KEY,
  timestamp TEXT,
  tool TEXT,
  file TEXT,
  status TEXT,
  duration_ms INTEGER
);
CREATE INDEX IF NOT EXISTS idx_timestamp ON events(timestamp);
CREATE INDEX IF NOT EXISTS idx_tool ON events(tool);
EOF
}

# Insert event
log_to_db() {
  local TOOL="$1"
  local FILE="$2"
  local STATUS="$3"
  local DURATION="$4"

  sqlite3 "$DB_FILE" <<EOF
INSERT INTO events (timestamp, tool, file, status, duration_ms)
VALUES ('$(date -u +%Y-%m-%dT%H:%M:%SZ)', '$TOOL', '$FILE', '$STATUS', $DURATION);
EOF
}
```

## Report Generation

### Daily Summary Report

```bash
#!/bin/bash
LOG_DIR=".claude/logs"
TODAY=$(date +%Y-%m-%d)
REPORT_FILE="$LOG_DIR/report-$TODAY.md"

cat > "$REPORT_FILE" <<EOF
# Claude Code Activity Report - $TODAY

## Summary

EOF

# Tool usage breakdown
echo "### Tool Usage" >> "$REPORT_FILE"
cat "$LOG_DIR/activity-$TODAY.log" 2>/dev/null | \
  jq -r '.tool' | sort | uniq -c | sort -rn | \
  awk '{print "- "$2": "$1" calls"}' >> "$REPORT_FILE"

# Files modified
echo -e "\n### Files Modified" >> "$REPORT_FILE"
cat "$LOG_DIR/activity-$TODAY.log" 2>/dev/null | \
  jq -r '.file' | sort -u | \
  awk '{print "- "$0}' >> "$REPORT_FILE"

# Activity timeline
echo -e "\n### Activity Timeline" >> "$REPORT_FILE"
cat "$LOG_DIR/activity-$TODAY.log" 2>/dev/null | \
  jq -r '.timestamp' | cut -d'T' -f2 | cut -d':' -f1 | \
  sort | uniq -c | \
  awk '{print "- Hour "$2": "$1" events"}' >> "$REPORT_FILE"
```

### Productivity Metrics

```bash
#!/bin/bash
# Calculate productivity metrics

calculate_metrics() {
  local LOG_FILE="$1"

  TOTAL_EVENTS=$(wc -l < "$LOG_FILE")
  WRITE_COUNT=$(grep -c '"tool":"Write"' "$LOG_FILE")
  EDIT_COUNT=$(grep -c '"tool":"Edit"' "$LOG_FILE")
  READ_COUNT=$(grep -c '"tool":"Read"' "$LOG_FILE")

  # Lines of code changed
  LOC_CHANGED=$(jq -r 'select(.tool=="Write" or .tool=="Edit") | .lines // 0' "$LOG_FILE" | \
    awk '{sum+=$1} END {print sum}')

  echo "Total Events: $TOTAL_EVENTS"
  echo "Files Written: $WRITE_COUNT"
  echo "Files Edited: $EDIT_COUNT"
  echo "Files Read: $READ_COUNT"
  echo "Lines Changed: $LOC_CHANGED"
}
```

## Privacy Considerations

```bash
#!/bin/bash
# Sanitize logs before storage

sanitize_path() {
  local PATH="$1"
  # Remove user home directory
  echo "$PATH" | sed "s|$HOME|~|g"
}

sanitize_content() {
  local CONTENT="$1"
  # Remove potential secrets
  echo "$CONTENT" | \
    sed 's/[a-zA-Z0-9_-]*_KEY=[^ ]*/KEY=REDACTED/g' | \
    sed 's/password=[^ ]*/password=REDACTED/g'
}
```

## Best Practices

- **Log to local files** by default for privacy
- **Rotate logs** to prevent unbounded growth
- **Sanitize sensitive data** before logging
- **Use structured formats** (JSON) for easy parsing
- **Respect opt-out preferences** if configured

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Logs growing too large | Implement log rotation |
| Slow hook execution | Use async/queued logging |
| Missing events | Check hook matcher patterns |
| Privacy concerns | Enable path sanitization |

## Related

- [Session Automation](./07-session-automation.md)
- [Custom Notifications](./06-custom-notifications.md)
