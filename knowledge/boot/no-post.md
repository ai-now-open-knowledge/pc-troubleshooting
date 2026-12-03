---
id: PC-006
title: No Post
category: boot
language: en
review_status: ai-generated-draft
---

# No Post

## Symptoms
Power is present but firmware self-test does not complete.

## Possible causes
- Memory seating.
- unsupported CPU.
- firmware fault.
- GPU fault.

## Diagnostic procedure
1. Read board-specific POST LEDs or beep codes.
2. check CPU support list.
3. isolate external peripherals.

## Tools and evidence
Use firmware diagnostics and trusted recovery media; Linux recovery: `lsblk -f` and `journalctl` where available. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Reseat supported RAM with power disconnected; use documented recovery procedures only.

## Verification
Confirm firmware screen and stable memory detection.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no boot device](../boot/no-boot-device.md)
- [uefi secure boot](../boot/uefi-secure-boot.md)
- [boot loop](../boot/boot-loop.md)

## Reference starting points
https://uefi.org/specifications

Reference links are suggested starting points, not individually verified citations.
