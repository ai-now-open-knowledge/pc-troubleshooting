---
id: PC-023
title: Gpu Driver Crash
category: display
language: en
review_status: ai-generated-draft
---

# Gpu Driver Crash

## Symptoms
Display resets or application reports GPU timeout.

## Possible causes
- Driver regression.
- unstable clocks.
- heat.
- power.

## Diagnostic procedure
1. Inspect driver logs and workload correlation.
2. restore stock settings.

## Tools and evidence
Linux: `lspci -nn`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Install supported driver or roll back confirmed regression; correct cooling.

## Verification
Repeat workload without resets.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no display](../display/no-display.md)
- [display artifacts](../display/display-artifacts.md)
- [external monitor](../display/external-monitor.md)

## Reference starting points
https://www.kernel.org/doc/html/latest/gpu/

Reference links are suggested starting points, not individually verified citations.
