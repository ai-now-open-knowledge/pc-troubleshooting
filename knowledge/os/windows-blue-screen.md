---
id: PC-041
title: Windows Blue Screen
category: os
language: en
review_status: ai-generated-draft
---

# Windows Blue Screen

## Symptoms
Windows stops with bug check.

## Possible causes
- Driver.
- memory.
- storage.
- hardware fault.

## Diagnostic procedure
1. Record stop code.
2. inspect minidump and event logs.
3. correlate recent changes.

## Tools and evidence
Linux: `journalctl -b -1`, `systemctl --failed`; Windows: Event Viewer and Reliability Monitor; macOS: Console and Recovery. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Roll back confirmed driver or replace diagnosed hardware; use supported recovery.

## Verification
Repeat triggering workload without bug check.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [linux boot failure](../os/linux-boot-failure.md)
- [macos startup failure](../os/macos-startup-failure.md)
- [login failure](../os/login-failure.md)

## Reference starting points
https://support.microsoft.com/ ; https://support.apple.com/ ; https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
