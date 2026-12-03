---
id: PC-009
title: Boot Loop
category: boot
language: en
review_status: ai-generated-draft
---

# Boot Loop

## Symptoms
OS restarts before login.

## Possible causes
- Failed update.
- driver fault.
- filesystem issue.

## Diagnostic procedure
1. Use recovery environment.
2. inspect previous boot logs and recent changes.
3. check storage health.

## Tools and evidence
Use firmware diagnostics and trusted recovery media; Linux recovery: `lsblk -f` and `journalctl` where available. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Roll back confirmed faulty update or driver after backup; repair using OS-supported recovery.

## Verification
Complete repeated boots and login.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [no post](../boot/no-post.md)
- [no boot device](../boot/no-boot-device.md)
- [uefi secure boot](../boot/uefi-secure-boot.md)

## Reference starting points
https://uefi.org/specifications

Reference links are suggested starting points, not individually verified citations.
