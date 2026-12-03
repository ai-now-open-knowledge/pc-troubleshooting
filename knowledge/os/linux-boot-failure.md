---
id: PC-040
title: Linux Boot Failure
category: os
language: en
review_status: ai-generated-draft
---

# Linux Boot Failure

## Symptoms
Linux enters emergency mode or fails boot.

## Possible causes
- Mount failure.
- kernel regression.
- initramfs issue.

## Diagnostic procedure
1. Inspect journal and failed units from recovery.
2. check storage read-only.

## Tools and evidence
Linux: `journalctl -b -1`, `systemctl --failed`; Windows: Event Viewer and Reliability Monitor; macOS: Console and Recovery. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Correct confirmed mount configuration or boot known-good kernel; back up before repair.

## Verification
Boot normally and verify services.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [windows blue screen](../os/windows-blue-screen.md)
- [macos startup failure](../os/macos-startup-failure.md)
- [login failure](../os/login-failure.md)

## Reference starting points
https://support.microsoft.com/ ; https://support.apple.com/ ; https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
