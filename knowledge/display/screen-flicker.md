---
id: PC-025
title: Screen Flicker
category: display
language: en
review_status: ai-generated-draft
---

# Screen Flicker

## Symptoms
Display intermittently flickers.

## Possible causes
- Refresh mismatch.
- cable.
- panel.
- driver.

## Diagnostic procedure
1. Test supported refresh rate and alternate display.
2. check whether firmware screen flickers.

## Tools and evidence
Linux: `lspci -nn`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Correct settings or replace confirmed faulty cable; service panel if persistent.

## Verification
Observe stable image across workloads.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no display](../display/no-display.md)
- [display artifacts](../display/display-artifacts.md)
- [gpu driver crash](../display/gpu-driver-crash.md)

## Reference starting points
https://www.kernel.org/doc/html/latest/gpu/

Reference links are suggested starting points, not individually verified citations.
