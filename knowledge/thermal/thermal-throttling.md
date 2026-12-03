---
id: PC-029
title: Thermal Throttling
category: thermal
language: en
review_status: ai-generated-draft
---

# Thermal Throttling

## Symptoms
Clock speed falls under sustained load.

## Possible causes
- Temperature limit.
- power limit.
- cooling design.

## Diagnostic procedure
1. Compare clocks, temperatures and limit indicators.
2. distinguish normal power management.

## Tools and evidence
Use supported sensor utilities; Linux: `sensors` if installed. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Correct confirmed cooling issue or use supported power profile.

## Verification
Measure sustained workload performance.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [cpu overheating](../thermal/cpu-overheating.md)
- [gpu overheating](../thermal/gpu-overheating.md)
- [fan noise](../thermal/fan-noise.md)

## Reference starting points
https://www.intel.com/content/www/us/en/support.html

Reference links are suggested starting points, not individually verified citations.
