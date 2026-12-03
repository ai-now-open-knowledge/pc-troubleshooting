---
id: PC-012
title: Missing Ram
category: memory
language: en
review_status: ai-generated-draft
---

# Missing Ram

## Symptoms
Installed memory exceeds detected or usable memory.

## Possible causes
- Unseated module.
- slot fault.
- reserved memory.
- OS limit.

## Diagnostic procedure
1. Compare firmware and OS totals.
2. check board slot population and supported capacity.

## Tools and evidence
Linux: `free -h`, `vmstat 1`; firmware inventory and offline memory diagnostics for hardware faults. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Reseat modules safely; correct population; replace confirmed faulty part.

## Verification
Verify expected firmware and OS totals accounting for reservations.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [ram errors](../memory/ram-errors.md)
- [xmp expo instability](../memory/xmp-expo-instability.md)
- [high memory usage](../memory/high-memory-usage.md)

## Reference starting points
https://www.memtest86.com/

Reference links are suggested starting points, not individually verified citations.
