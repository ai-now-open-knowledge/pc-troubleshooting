---
id: PC-024
title: External Monitor
category: display
language: en
review_status: ai-generated-draft
---

# External Monitor

## Symptoms
External display is missing or limited in resolution.

## Possible causes
- Unsupported port mode.
- dock bandwidth.
- cable.
- settings.

## Diagnostic procedure
1. Check port capabilities and display detection.
2. test direct connection.

## Tools and evidence
Linux: `lspci -nn`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Use supported cable, dock and resolution; adjust display settings.

## Verification
Confirm intended resolution and refresh rate.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no display](../display/no-display.md)
- [display artifacts](../display/display-artifacts.md)
- [gpu driver crash](../display/gpu-driver-crash.md)

## Reference starting points
https://www.kernel.org/doc/html/latest/gpu/

Reference links are suggested starting points, not individually verified citations.
