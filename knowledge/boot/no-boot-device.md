---
id: PC-007
title: No Boot Device
category: boot
language: en
review_status: ai-generated-draft
---

# No Boot Device

## Symptoms
Firmware reports no bootable device.

## Possible causes
- Drive failure.
- changed boot order.
- missing EFI entry.
- wrong storage mode.

## Diagnostic procedure
1. Check firmware drive detection.
2. boot trusted recovery media.
3. inspect partitions read-only.

## Tools and evidence
Use firmware diagnostics and trusted recovery media; Linux recovery: `lsblk -f` and `journalctl` where available. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Restore correct boot entry or recover data before repairing boot files.

## Verification
Boot normally without recovery media.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no post](../boot/no-post.md)
- [uefi secure boot](../boot/uefi-secure-boot.md)
- [boot loop](../boot/boot-loop.md)

## Reference starting points
https://uefi.org/specifications

Reference links are suggested starting points, not individually verified citations.
