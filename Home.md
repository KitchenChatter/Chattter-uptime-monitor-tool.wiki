 Chattter-uptime-monitor-tool wiki!

# 🚀 Engineering Journal: Building "Chattter" Autonomous Uptime Monitor

## Introduction
 Welcome to the documentation for "Chattter" a lightweight, automated site reliability tool. As a new Site Reliability Engineer (SRE), I wanted to build a bulletproof infrastructure monitoring loop completely from scratch. 

This project explores the journey of taking raw shell logic, isolating it within a lightweight Linux container, automating local scheduling, and deploying a secure continuous integration (CI) pipeline in the cloud.

---

## 🏗️ Architectural Overview
The system relies on a strictly layered, automated stack designed to eliminate manual intervention:

---
```text
[ LOCAL DEVELOPMENT ]                     [ CLOUD ORCHESTRATION ]
+-------------------------+               +-----------------------------------+

|  Mac Terminal Terminal  |               |       GitHub Cloud Servers        |
|  ====================== |               |       ====================        |
|  1. Edit logic in Vim   |               |                                   |
|            |            |               |  5. Wakes up on Code Push Event   |
|            v            |               |                 |                 |
|  2. Version with Git    |               |                 v                 |
|            |            |               |  6. Provision Ubuntu Runner VM    |
|            v            |               |                 |                 |
|  3. Run Local Cron Job  |               |                 v                 |
|            |            |               |  7. Pull 'actions/checkout@v5'    |
|            v            |               |                 |                 |
|  4. Test Local Docker   |               |                 v                 |
|                         |               |  8. Fire 'docker build' Pipeline  |
+-------------------------+               |                 |                 |

             |                            |                 v                 |
             +---- [ git push main ] ---->|  9. Pass Integration Tests (200)  |
                                          +-----------------------------------+
```
## 💾 Layer 1: Core Automation Logic (Bash & Vim)
Everything starts at the system layer. Using **Vim** as a terminal-native workspace, I constructed an executable script that queries an endpoint, assesses its structural stability, and cleans up after itself.

### The Code (`uptime_monitor.sh`)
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

echo "=== Check Complete. Log updated. ==="
```

### Essential Commands Used:
* `chmod +x uptime_monitor.sh`: Modifies file system permissions to grant execution privileges.
* `cat server_status.log`: Inspects the generated log payload directly on the terminal.

---

## 📦 Layer 2: Environmental Isolation (Docker)
To guarantee this automation runs flawlessly regardless of host system configuration, I wrapped the script inside an isolated, containerized Linux image.

### The Blueprint (`Dockerfile`)
```dockerfile
FROM alpine:latest
RUN apk add --no-cache bash curl
WORKDIR /app
COPY uptime_monitor.sh .
RUN chmod +x uptime_monitor.sh
CMD ["./uptime_monitor.sh"]
```

### Essential Commands Used:
* `docker build -t uptime-monitor:v1 .`: Compiles the declarative blueprint into a static local image.
* `docker run --rm uptime-monitor:v1`: Spins up a temporary container instance, completes the check loop, and wipes its runtime footprint to preserve host memory.

---

## ⏱️ Layer 3: Local Task Scheduling (Cron)
To transition the tool to autopilot locally, I mapped out an asynchronous background scheduler via Unix `cron`.

### The Automation Schedule (`crontab -e`)
```text
PATH=/Users/mrOwens/.docker/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
* * * * * docker run --rm uptime-monitor:v1 >> /tmp/cron_uptime.log 2>&1
```

### Lessons Learned:
* **The Environment Trap:** Background system daemons run in heavily stripped environments (`PATH=/usr/bin:/bin`). We explicitly exposed the custom application path to point directly to `mrOwens`' user directory so the background worker could reliably find the Docker binary.

---

## ☁️ Layer 4: Cloud Integration Testing (GitHub Actions)
Finally, I built a continuous integration engine to safeguard our codebase from breaking changes using a declarative YAML workflow.

### The Pipeline (`.github/workflows/ci.yml`)
```yaml
name: DevOps CI Build Pipeline
on:
  push:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout Repository Code
      uses: actions/checkout@v5

    - name: Test Docker Container Build
      run: docker build -t cloud-uptime-monitor:latest .

    - name: Execute Container Integration Test
      run: docker run --rm cloud-uptime-monitor:latest
```

### Essential Commands Used:
* `git add .github/workflows/ci.yml`
* `git commit -m "ci: implement automated docker build and test workflow"`
* `git push origin main`

*SRE Maintenance Note:* Faced a warning regarding Node.js deprecation. Successfully debugged the infrastructure pipeline by immediately bumping the workflow core parameters from `checkout@v4` to `checkout@v5`, securing a clean build state!
