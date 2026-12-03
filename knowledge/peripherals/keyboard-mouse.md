---
id: PC-036
title: Keyboard Mouse
category: peripherals
language: en
review_status: ai-generated-draft
---

# Keyboard Mouse

## Symptoms
Input device stops responding.

## Possible causes
- Battery.
- cable.
- receiver.
- driver.

## Diagnostic procedure
1. Test firmware input where supported and alternate port.
2. check batteries.

## Tools and evidence
Linux: `lsusb`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Replace battery or cable; restore supported driver.

## Verification
Verify input before and after login.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [usb not detected](../peripherals/usb-not-detected.md)
- [audio no sound](../peripherals/audio-no-sound.md)
- [webcam failure](../peripherals/webcam-failure.md)

## Reference starting points
https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
