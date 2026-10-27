# 🚀 Welcome to the Chattter Platform Engineering Wiki

Welcome to the internal engineering headquarters for the **Chattter Platform**. This platform is a decoupled, containerized site reliability framework designed to automate website stability checking, manage log files cleanly, and maintain cloud state synchronization on autopilot.

## 📖 Wiki Navigation Matrix
To explore the implementation details, scripts, and automation layers of the ecosystem, jump into the specialized architecture sheets below:

*   [[1. Application Architecture & Data Pipelines]]: Deep dive into our core `uptime_monitor.sh` Bash script, container layers, local Cron scheduling configs, and our Phase 7 AWS S3 cloud data lake integration.
*   [[2. Continuous Integration & Mock Testing]]: Comprehensive breakdown of our automated GitHub Actions workflow (`ci.yml`) and how we leverage secure cloud token mocking to test live integrations safely without credential leakage.
*   [[3. Infrastructure as Code (IaC) Layer]]: Details regarding our secondary infrastructure repository (`Chattter-infra`), including declarative HCL provisioning scripts, macOS system link hacks, and modular tracking variables.

---

## 🏗️ Global System Architecture Topology
This block illustrates how our codebase moves seamlessly from local developer terminals into isolated cloud nodes and global network storage buckets:

```text
[ APPLICATION ENGINE ]                 [ DEPLOYMENT PIPELINE ]              [ CLOUD INFRASTRUCTURE ]
+---------------------+               +-----------------------+            +-------------------------+

|  uptime_monitor.sh  | --[Push]-->   |  GitHub Actions CI    | --[IaC]--> |   AWS EC2 Compute Node  |
|  (Core Bash Logic)  |               |  (Ubuntu Runner VM)   |            |   (Production Host)     |
+---------------------+               +-----------------------+            +-------------------------+

           |                                                                            |
     [Local Cron]                                                                  [Data Sync]

           |                                                                            |
           v                                                                            v
+---------------------+                                                    +-------------------------+

|  Alpine Linux Pod   |                                                    |      AWS S3 Bucket      |
|  (Docker Isolation) |                                                    |   (chattter-log-vault)  |
+---------------------+                                                    +-------------------------+
```