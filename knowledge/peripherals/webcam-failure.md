---
id: PC-038
title: Webcam Failure
category: peripherals
language: en
review_status: ai-generated-draft
---

# Webcam Failure

## Symptoms
Camera unavailable to applications.

## Possible causes
- Privacy switch.
- permission.
- busy device.
- driver.

## Diagnostic procedure
1. Check physical shutter and permissions.
2. test trusted camera application.

## Tools and evidence
Linux: `lsusb`, `journalctl -k`; Windows: Device Manager; macOS: System Information. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Grant only required permissions; close competing app; restore driver.

## Verification
Verify video in intended application.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [usb not detected](../peripherals/usb-not-detected.md)
- [keyboard mouse](../peripherals/keyboard-mouse.md)
- [audio no sound](../peripherals/audio-no-sound.md)

## Reference starting points
https://docs.kernel.org/

Reference links are suggested starting points, not individually verified citations.
