---
id: PC-045
title: Driver Conflict
category: os
language: en
review_status: ai-generated-draft
---

# Driver Conflict

## Symptoms
Device fails after driver change.

## Possible causes
- Incompatible driver.
- kernel ABI mismatch.
- signature issue.

## Diagnostic procedure
1. Compare hardware ID, OS version and recent driver history.

## Tools and evidence
Linux: `journalctl -b -1`, `systemctl --failed`; Windows: Event Viewer and Reliability Monitor; macOS: Console and Recovery. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Install supported matching driver or roll back using official mechanism.

## Verification
Verify device function after reboot.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [linux boot failure](../os/linux-boot-failure.md)
- [windows blue screen](../os/windows-blue-screen.md)
- [macos startup failure](../os/macos-startup-failure.md)

## Reference starting points
https://support.microsoft.com/ ; https://support.apple.com/ ; https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
