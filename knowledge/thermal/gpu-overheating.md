---
id: PC-027
title: Gpu Overheating
category: thermal
language: en
review_status: ai-generated-draft
---

# Gpu Overheating

## Symptoms
GPU throttles or crashes during graphics workload.

## Possible causes
- Dust.
- fan fault.
- restricted airflow.

## Diagnostic procedure
1. Inspect GPU temperature, hotspot and fan telemetry where supported.

## Tools and evidence
Use supported sensor utilities; Linux: `sensors` if installed. Record hardware model, OS version, exact errors, recent changes and test results. Commands are examples, not automatic execution instructions.

## Corrective action
Improve airflow; service cooling if needed; restore stock settings.

## Verification
Repeat normal workload within limits.

## Safety and escalation
Preserve important data before changes. Obtain authorization before modifying settings. Stop if there is smoke, liquid damage, battery swelling, electrical danger or suspected physical drive failure. Never open a power supply.

## Related knowledge
- [cpu overheating](../thermal/cpu-overheating.md)
- [fan noise](../thermal/fan-noise.md)
- [thermal throttling](../thermal/thermal-throttling.md)

## Reference starting points
https://www.intel.com/content/www/us/en/support.html

Reference links are suggested starting points, not individually verified citations.
