# 💾 Core Application Architecture & Log Aggregation

## 🔧 Automated Core Script (`uptime_monitor.sh`)
Our system logic is written in Unix shell formatting. It performs clean network pings, runs a conditional log check, executes automated file system rotation to save host disk space, and initiates external network stream transfers.

```bash
#!/bin/bash

# Target destination and constraints
URL="https://httpbin.org"
LOG_FILE="server_status.log"
MAX_LINES=10

echo "=== Starting Uptime Check ==="

# 1. Capture the raw network response code
STATUS_CODE=$(curl -s -o /dev/null -w "%{http_code}" "$URL")
TIMESTAMP=$(date "+%Y-%m-%d %H:%M:%S")

# 2. Evaluate environmental conditions
if [ "$STATUS_CODE" -eq 200 ]; then
    echo "[$TIMESTAMP] SUCCESS: Website is UP ($STATUS_CODE)" >> "$LOG_FILE"
else
    echo "[$TIMESTAMP] ALERT: Website is DOWN ($STATUS_CODE)" >> "$LOG_FILE"
fi

# 3. Log Rotation: Defends the host filesystem from running out of storage space
if [ -f "$LOG_FILE" ] && [ "$(wc -l < "$LOG_FILE")" -gt "$MAX_LINES" ]; then
    echo "[$TIMESTAMP] SYSTEM: Log file exceeded $MAX_LINES lines. Rotating logs..."
    tail -n "$MAX_LINES" "$LOG_FILE" > temp.log && mv temp.log "$LOG_FILE"
fi

# 4. Phase 7 Cloud Sync Pipeline
echo "[$TIMESTAMP] PIPELINE: Syncing logs to AWS S3 Cloud Storage..."
/usr/local/bin/aws s3 cp "$LOG_FILE" s3://chattter-log-vault-mrowens/server_status.log --quiet

echo "=== Check Complete. Log updated. ==="
```

## 📦 Container Environmental Isolation (`Dockerfile`)
To guarantee our script runs identically regardless of underlying host hardware quirks, it is baked into an isolated Linux image layer.

```dockerfile
FROM alpine:latest
RUN apk add --no-cache bash curl
WORKDIR /app
COPY uptime_monitor.sh .
RUN chmod +x uptime_monitor.sh
CMD ["./uptime_monitor.sh"]
```

## ⏱️ Local Automation Schedule (`crontab -e`)
To place checks on autopilot locally, we use the native macOS background cron daemon:

```text
PATH=/Users/mrOwens/.docker/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
* * * * * docker run --rm uptime-monitor:v1 >> /tmp/cron_uptime.log 2>&1
```
*SRE Engineering Note:* System daemons default to restricted environmental maps (`PATH=/usr/bin:/bin`). We explicitly appended our local application directories so the worker background process can seamlessly locate the isolated Docker binary engine.