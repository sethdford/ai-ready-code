# Custom Notifications

Send alerts and notifications based on Claude Code events to keep your team informed and catch issues early.

## Overview

Custom notification hooks trigger alerts via Slack, email, desktop notifications, or other channels when specific events occur during development sessions.

## How It Works

1. **Trigger**: Detect events matching notification criteria
2. **Filter**: Apply conditions to avoid notification fatigue
3. **Format**: Build notification message with context
4. **Deliver**: Send via configured notification channel

## Configuration

### Basic Desktop Notification

```json
{
  "hooks": {
    "PostToolExecution": [
      {
        "matcher": "Bash",
        "command": ".claude/hooks/notify.sh \"$TOOL_NAME\" \"$STATUS\"",
        "condition": "[ \"$STATUS\" = 'error' ]"
      }
    ]
  }
}
```

### Notification Script

Create `.claude/hooks/notify.sh`:

```bash
#!/bin/bash
TOOL_NAME="$1"
STATUS="$2"
MESSAGE="$3"

# macOS notification
notify_macos() {
  osascript -e "display notification \"$MESSAGE\" with title \"Claude Code\" subtitle \"$TOOL_NAME\""
}

# Linux notification (requires notify-send)
notify_linux() {
  notify-send "Claude Code - $TOOL_NAME" "$MESSAGE"
}

# Detect OS and send notification
case "$(uname)" in
  Darwin) notify_macos ;;
  Linux) notify_linux ;;
esac
```

## Notification Channels

### Slack Integration

```bash
#!/bin/bash
SLACK_WEBHOOK="${SLACK_WEBHOOK_URL}"
MESSAGE="$1"
CHANNEL="${SLACK_CHANNEL:-#dev-notifications}"

send_slack() {
  local PAYLOAD=$(cat <<EOF
{
  "channel": "$CHANNEL",
  "username": "Claude Code",
  "icon_emoji": ":robot_face:",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "$MESSAGE"
      }
    }
  ]
}
EOF
)

  curl -s -X POST "$SLACK_WEBHOOK" \
    -H "Content-Type: application/json" \
    -d "$PAYLOAD"
}

send_slack "$MESSAGE"
```

### Email Notifications

```bash
#!/bin/bash
RECIPIENT="${NOTIFICATION_EMAIL}"
SUBJECT="$1"
BODY="$2"

send_email() {
  # Using sendmail
  cat <<EOF | sendmail -t
To: $RECIPIENT
Subject: [Claude Code] $SUBJECT
Content-Type: text/html

<html>
<body>
<h2>Claude Code Notification</h2>
<p>$BODY</p>
<p><small>Sent at $(date)</small></p>
</body>
</html>
EOF
}

# Or using mailgun/sendgrid API
send_email_api() {
  curl -s -X POST "https://api.mailgun.net/v3/$MAILGUN_DOMAIN/messages" \
    -u "api:$MAILGUN_API_KEY" \
    -F to="$RECIPIENT" \
    -F subject="[Claude Code] $SUBJECT" \
    -F html="$BODY"
}
```

### Discord Webhook

```bash
#!/bin/bash
DISCORD_WEBHOOK="${DISCORD_WEBHOOK_URL}"
MESSAGE="$1"

send_discord() {
  curl -s -X POST "$DISCORD_WEBHOOK" \
    -H "Content-Type: application/json" \
    -d "{\"content\": \"$MESSAGE\", \"username\": \"Claude Code\"}"
}
```

### Microsoft Teams

```bash
#!/bin/bash
TEAMS_WEBHOOK="${TEAMS_WEBHOOK_URL}"
TITLE="$1"
MESSAGE="$2"

send_teams() {
  local PAYLOAD=$(cat <<EOF
{
  "@type": "MessageCard",
  "@context": "http://schema.org/extensions",
  "summary": "$TITLE",
  "themeColor": "0076D7",
  "title": "Claude Code: $TITLE",
  "sections": [{
    "activityTitle": "$MESSAGE",
    "facts": [{
      "name": "Time",
      "value": "$(date)"
    }]
  }]
}
EOF
)

  curl -s -X POST "$TEAMS_WEBHOOK" \
    -H "Content-Type: application/json" \
    -d "$PAYLOAD"
}
```

## Notification Scenarios

### Error Alerts

```bash
#!/bin/bash
# Notify on any tool failure
if [ "$EXIT_CODE" -ne 0 ]; then
  send_notification "error" "Tool '$TOOL_NAME' failed with exit code $EXIT_CODE" \
    "File: $FILE_PATH\nCommand: $COMMAND"
fi
```

### Long-Running Task Completion

```bash
#!/bin/bash
# Notify when long tasks complete
START_TIME="$1"
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))

if [ "$DURATION" -gt 60 ]; then
  send_notification "success" "Long task completed" \
    "Duration: ${DURATION}s\nTask: $TASK_NAME"
fi
```

### Security Alerts

```bash
#!/bin/bash
FILE_PATH="$1"

# Alert on sensitive file access
SENSITIVE_PATTERNS=".env|credentials|secrets|.pem|.key"

if echo "$FILE_PATH" | grep -qE "$SENSITIVE_PATTERNS"; then
  send_notification "warning" "Sensitive file accessed" \
    "File: $FILE_PATH\nTime: $(date)"
fi
```

### Build/Test Failures

```bash
#!/bin/bash
# Notify team when tests fail
TEST_OUTPUT="$1"
FAILED_COUNT=$(echo "$TEST_OUTPUT" | grep -c "FAILED")

if [ "$FAILED_COUNT" -gt 0 ]; then
  send_slack ":x: *Test Failures Detected*\n$FAILED_COUNT test(s) failed\n\`\`\`${TEST_OUTPUT:0:500}\`\`\`"
fi
```

## Advanced Configurations

### Rate Limiting

```bash
#!/bin/bash
RATE_LIMIT_FILE=".claude/cache/notification-rate"
RATE_LIMIT_SECONDS=60

should_notify() {
  local KEY="$1"
  local LAST_NOTIFY=$(cat "$RATE_LIMIT_FILE.$KEY" 2>/dev/null || echo 0)
  local NOW=$(date +%s)

  if [ $((NOW - LAST_NOTIFY)) -gt $RATE_LIMIT_SECONDS ]; then
    echo "$NOW" > "$RATE_LIMIT_FILE.$KEY"
    return 0
  fi
  return 1
}

# Usage
if should_notify "error-alerts"; then
  send_notification "$MESSAGE"
fi
```

### Priority-Based Routing

```bash
#!/bin/bash
PRIORITY="$1"
MESSAGE="$2"

case "$PRIORITY" in
  critical)
    send_slack "$MESSAGE"
    send_email "Critical Alert" "$MESSAGE"
    notify_desktop "$MESSAGE"
    ;;
  high)
    send_slack "$MESSAGE"
    ;;
  low)
    # Just log it
    echo "$MESSAGE" >> ".claude/logs/notifications.log"
    ;;
esac
```

### Aggregated Notifications

```bash
#!/bin/bash
# Collect events and send summary
QUEUE_FILE=".claude/cache/notification-queue"

queue_notification() {
  echo "$1" >> "$QUEUE_FILE"
}

flush_notifications() {
  if [ -f "$QUEUE_FILE" ]; then
    COUNT=$(wc -l < "$QUEUE_FILE")
    SUMMARY=$(cat "$QUEUE_FILE" | head -5)

    send_slack "*Session Summary*\n$COUNT events\n\`\`\`$SUMMARY\`\`\`"
    rm "$QUEUE_FILE"
  fi
}

# Call flush on session end
trap flush_notifications EXIT
```

## Best Practices

- **Avoid notification fatigue** with rate limiting
- **Use appropriate channels** for different priorities
- **Include actionable context** in messages
- **Test webhooks** before enabling in production
- **Respect team notification preferences**

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Notifications not sending | Verify webhook URLs and API keys |
| Too many notifications | Implement rate limiting |
| Missing context | Include more details in message |
| Delayed notifications | Check for network issues |

## Related

- [Logging and Analytics](./05-logging-analytics.md)
- [Session Automation](./07-session-automation.md)
