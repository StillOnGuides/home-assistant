# Daily battery check

A single reminder in Home Assistant's Notifications sidebar. It updates in place and clears on the next healthy check. It sends no phone push and controls no devices. The reminder can be visible to other users of your Home Assistant.

## Install

1. Use an account that can create automations. You'll need at least one sensor in the battery device class with % as its unit. Tested in Home Assistant Core 2026.12.3.
2. Open [battery-check.yaml](battery-check.yaml) and choose Raw. Copy the entire file.
3. Open Settings → Automations & scenes → Create automation → Create new automation. In the top-right menu choose Edit in YAML. Select all the starter text in this **new** automation and paste. This file replaces one automation only.
4. Keep the quoted local time in 24-hour format. To test, put it a few minutes ahead. Set cutoff to a number between 0 and 100. 20 includes 20. Save and leave enabled. Confirm the name if prompted. If you still see YAML, switch back to the visual editor from the top-right menu.
5. From the top menu use Run actions, then look in Notifications. This tests the check, skipping the clock. After your test time, open Traces → Trace timeline. Look for a time trigger. Restore your preferred time and save.

## What to expect

With an 8% sensor and a 20% sensor, both appear at the default cutoff. At 21% the second drops off at the next check. New matching sensors join automatically. Phones may appear. Low/normal flags, voltage-only readings and sensors without the expected metadata are excluded. Two sensors with identical names can be hard to distinguish. Give them unique names.

Check reading means a matching sensor has an unknown, unavailable, invalid or out-of-range value. It cannot detect a stale but plausible value or a missing entity. No note can also mean no matching sensors. Under Settings → Tools → States, find the sensor and read its current value and attributes. Look for device_class set to battery and unit_of_measurement set to %. Leave its state unchanged. A battery estimate can jump. Treat this as a convenience reminder.

The check runs once a day while Home Assistant is running. A missed check waits for the next run. Dismiss a note manually if needed. A later check can recreate it. Use just one copy per installation because the notification ID is shared.

## Undo

Disable or delete Daily battery check in Automations & scenes, then dismiss any remaining Battery check note.
