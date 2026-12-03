---
id: PC-021
title: No Display
category: display
language: en
review_status: ai-generated-draft
---

# No Display

## Symptoms
Monitor shows no signal while PC powers on.

## Possible causes
- Wrong input.
- cable.
- GPU.
- incomplete POST.

## Diagnostic procedure
1. Check monitor input and known-good cable.
2. distinguish POST failure from OS display issue.

## Tools and evidence
Linux: `lspci -nn`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Correct input or connection; test supported alternate output; service confirmed faulty hardware.

## Verification
Verify firmware and desktop display.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [display artifacts](../display/display-artifacts.md)
- [gpu driver crash](../display/gpu-driver-crash.md)
- [external monitor](../display/external-monitor.md)

## Reference starting points
https://www.kernel.org/doc/html/latest/gpu/

Reference links are suggested starting points, not individually verified citations.
