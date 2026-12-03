---
id: PC-013
title: Xmp Expo Instability
category: memory
language: en
review_status: ai-generated-draft
---

# Xmp Expo Instability

## Symptoms
Crashes begin after enabling memory performance profile.

## Possible causes
- Overclock instability.
- incompatible kit.
- controller limits.

## Diagnostic procedure
1. Compare behavior at default JEDEC settings.
2. run memory tests.

## Tools and evidence
Linux: `free -h`, `vmstat 1`; firmware inventory and offline memory diagnostics for hardware faults. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Keep stable supported settings or tune only within documented limits.

## Verification
Pass memory and workload tests.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [ram errors](../memory/ram-errors.md)
- [missing ram](../memory/missing-ram.md)
- [high memory usage](../memory/high-memory-usage.md)

## Reference starting points
https://www.memtest86.com/

Reference links are suggested starting points, not individually verified citations.
