# SRE Runbook: Managing Target Availability & Budget Depletion

## 📋 Standard Operational Protocol (SOP)
This runbook guides operators through isolating, diagnosing, and documenting infrastructure degradation events flagged by the synthetic testing cluster.

### 1. Initial Triage Phase
When the monitoring engine breaches the 3-check failure guardrail, it executes a high-priority terminal escalation. 
* Review the raw JSON telemetry logs immediately to determine the exact failure posture:
  * **Status Code 000:** Indicates a critical local network issue, DNS resolution failure, or completely unroutable remote target.
  * **Status Code 5xx:** Indicates an active upstream server error originating from the provider side.
  * **Status Code 4xx:** Indicates an immediate client-side structural misconfiguration or credential expiration event.

### 2. Error Budget Mitigation Execution
When the compliance output flags a `VIOLATION` status, the following deployment constraints must instantly go into effect:
1. **Deployment Freeze:** Freeze all active feature rollouts across production container runtimes.
2. **Telemetry Isolation:** Isolate the target endpoint's recent latency arrays (`latency_ms`) to evaluate if performance trends down linearly prior to a total hard crash.
3. **Rollback Baseline:** If the degradation follows a recent continuous integration workflow, trigger an immediate code rollback to the last known compliant Git commit checksum.

### 3. Postmortem Generation Routine
Every incident that drains the remaining allowed monthly error budget must be recorded using our standardized template (`INCIDENT-YYYY-MM-DD-OUTAGE.md`). Documentation must contain a verified chronological timeline of the event, concrete metric drop vectors, root cause analysis conclusions, and action items explicitly prioritized to harden future pipeline stability.