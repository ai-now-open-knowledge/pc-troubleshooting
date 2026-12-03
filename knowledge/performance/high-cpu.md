---
id: PC-047
title: High Cpu
category: performance
language: en
review_status: ai-generated-draft
---

# High Cpu

## Symptoms
CPU utilization remains high unexpectedly.

## Possible causes
- Background task.
- runaway application.
- malware.

## Diagnostic procedure
1. Identify process and workload.
2. inspect provenance and logs.

## Tools and evidence
Linux: `top`, `free -h`, `vmstat 1`; Windows: Task Manager; macOS: Activity Monitor. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Update or stop confirmed unnecessary task with authorization; investigate suspicious software.

## Verification
Verify utilization returns to expected baseline.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [slow computer](../performance/slow-computer.md)
- [application crash](../performance/application-crash.md)

## Reference starting points
https://docs.kernel.org/admin-guide/

Reference links are suggested starting points, not individually verified citations.
