---
id: PC-011
title: Ram Errors
category: memory
language: en
review_status: ai-generated-draft
---

# Ram Errors

## Symptoms
Memory test reports errors or applications crash inconsistently.

## Possible causes
- Faulty DIMM.
- unstable timings.
- controller fault.

## Diagnostic procedure
1. Return to supported stock settings.
2. run bootable memory diagnostics.
3. isolate modules using board manual.

## Tools and evidence
Linux: `free -h`, `vmstat 1`; firmware inventory and offline memory diagnostics for hardware faults. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Replace confirmed faulty module or correct unsupported configuration.

## Verification
Repeat extended memory tests with zero reported errors.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [missing ram](../memory/missing-ram.md)
- [xmp expo instability](../memory/xmp-expo-instability.md)
- [high memory usage](../memory/high-memory-usage.md)

## Reference starting points
https://www.memtest86.com/

Reference links are suggested starting points, not individually verified citations.
