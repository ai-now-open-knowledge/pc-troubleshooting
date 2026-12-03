---
id: PC-022
title: Display Artifacts
category: display
language: en
review_status: ai-generated-draft
---

# Display Artifacts

## Symptoms
Unexpected lines, blocks or corrupted pixels.

## Possible causes
- Cable.
- GPU memory.
- panel.
- driver.

## Diagnostic procedure
1. Compare screenshots with photographed display.
2. test alternate cable and monitor.
3. inspect temperatures.

## Tools and evidence
Linux: `lspci -nn`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Replace confirmed faulty cable or update/roll back driver; service GPU or panel if needed.

## Verification
Repeat affected workload without artifacts.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no display](../display/no-display.md)
- [gpu driver crash](../display/gpu-driver-crash.md)
- [external monitor](../display/external-monitor.md)

## Reference starting points
https://www.kernel.org/doc/html/latest/gpu/

Reference links are suggested starting points, not individually verified citations.
