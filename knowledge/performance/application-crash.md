---
id: PC-048
title: Application Crash
category: performance
language: en
review_status: ai-generated-draft
---

# Application Crash

## Symptoms
Application exits or freezes repeatedly.

## Possible causes
- Bug.
- dependency.
- corrupt configuration.
- resource exhaustion.

## Diagnostic procedure
1. Capture error and logs.
2. reproduce with clean supported profile if safe.

## Tools and evidence
Linux: `top`, `free -h`, `vmstat 1`; Windows: Task Manager; macOS: Activity Monitor. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Update or roll back application; preserve user data before resetting configuration.

## Verification
Repeat triggering operation successfully.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [slow computer](../performance/slow-computer.md)
- [high cpu](../performance/high-cpu.md)

## Reference starting points
https://docs.kernel.org/admin-guide/

Reference links are suggested starting points, not individually verified citations.
