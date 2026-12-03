---
id: PC-010
title: Firmware Update Failure
category: boot
language: en
review_status: ai-generated-draft
---

# Firmware Update Failure

## Symptoms
Firmware update interrupted or system fails after update.

## Possible causes
- Wrong image.
- power loss.
- incompatible firmware.

## Diagnostic procedure
1. Identify exact board model and revision.
2. consult vendor recovery instructions.

## Tools and evidence
Use firmware diagnostics and trusted recovery media; Linux recovery: `lsblk -f` and `journalctl` where available. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Use only supported recovery or flashback mechanism with stable power; seek service if unavailable.

## Verification
Verify firmware version and restored settings.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no post](../boot/no-post.md)
- [no boot device](../boot/no-boot-device.md)
- [uefi secure boot](../boot/uefi-secure-boot.md)

## Reference starting points
https://uefi.org/specifications

Reference links are suggested starting points, not individually verified citations.
