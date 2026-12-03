---
id: PC-008
title: Uefi Secure Boot
category: boot
language: en
review_status: ai-generated-draft
---

# Uefi Secure Boot

## Symptoms
Bootloader is rejected by firmware.

## Possible causes
- Unsigned loader.
- revoked signature.
- changed keys.

## Diagnostic procedure
1. Record exact firmware error.
2. verify image signature and vendor guidance.
3. check encryption recovery key availability.

## Tools and evidence
Use firmware diagnostics and trusted recovery media; Linux recovery: `lsblk -f` and `journalctl` where available. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Use a trusted signed loader or documented owner-approved key configuration; avoid casually disabling protections.

## Verification
Boot successfully with intended security policy intact.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no post](../boot/no-post.md)
- [no boot device](../boot/no-boot-device.md)
- [boot loop](../boot/boot-loop.md)

## Reference starting points
https://uefi.org/specifications

Reference links are suggested starting points, not individually verified citations.
