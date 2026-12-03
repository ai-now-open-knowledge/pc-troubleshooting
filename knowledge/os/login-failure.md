---
id: PC-043
title: Login Failure
category: os
language: en
review_status: ai-generated-draft
---

# Login Failure

## Symptoms
Authorized user cannot sign in.

## Possible causes
- Keyboard layout.
- account lock.
- authentication service.

## Diagnostic procedure
1. Check layout, network and exact error.
2. verify authorized recovery options.

## Tools and evidence
Linux: `journalctl -b -1`, `systemctl --failed`; Windows: Event Viewer and Reliability Monitor; macOS: Console and Recovery. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Use official account recovery or administrator assistance; do not bypass access controls.

## Verification
Confirm authorized login and normal account access.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [linux boot failure](../os/linux-boot-failure.md)
- [windows blue screen](../os/windows-blue-screen.md)
- [macos startup failure](../os/macos-startup-failure.md)

## Reference starting points
https://support.microsoft.com/ ; https://support.apple.com/ ; https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
