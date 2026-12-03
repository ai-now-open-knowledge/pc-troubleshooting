---
id: PC-014
title: High Memory Usage
category: memory
language: en
review_status: ai-generated-draft
---

# High Memory Usage

## Symptoms
System slows as RAM fills.

## Possible causes
- Large workload.
- leak.
- cache.
- insufficient RAM.

## Diagnostic procedure
1. Inspect process memory and available memory rather than free memory alone.
2. check swap activity.

## Tools and evidence
Linux: `free -h`, `vmstat 1`; firmware inventory and offline memory diagnostics for hardware faults. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Close or update confirmed offending application; increase RAM if workload requires it.

## Verification
Observe stable memory and responsive workload.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [ram errors](../memory/ram-errors.md)
- [missing ram](../memory/missing-ram.md)
- [xmp expo instability](../memory/xmp-expo-instability.md)

## Reference starting points
https://www.memtest86.com/

Reference links are suggested starting points, not individually verified citations.
