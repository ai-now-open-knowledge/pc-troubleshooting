---
id: PC-042
title: Macos Startup Failure
category: os
language: en
review_status: ai-generated-draft
---

# Macos Startup Failure

## Symptoms
Mac fails to reach login.

## Possible causes
- Storage.
- update.
- startup configuration.

## Diagnostic procedure
1. Use model-specific Apple recovery instructions.
2. check disk health and backup status.

## Tools and evidence
Linux: `journalctl -b -1`, `systemctl --failed`; Windows: Event Viewer and Reliability Monitor; macOS: Console and Recovery. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Use supported recovery or reinstall without erasing where appropriate.

## Verification
Verify normal startup and data access.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [linux boot failure](../os/linux-boot-failure.md)
- [windows blue screen](../os/windows-blue-screen.md)
- [login failure](../os/login-failure.md)

## Reference starting points
https://support.microsoft.com/ ; https://support.apple.com/ ; https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
