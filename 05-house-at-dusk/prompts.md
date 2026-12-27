# Build around a question

## Edit one file

Open a new folder containing only a copy of the sample card. Save the following as `power.yaml` for the starting point. The finished version is already in the download. This exercise is optional.

```yaml
type: markdown
title: Power now
content: |
  {{ states('sensor.grid_power') }} kW
```

Before editing, ask for a plan. Check the tool's permissions. Do not give it access to Home Assistant. Adapt the examples to your meter and ask for a patch you can review. My actual edit request follows.

> Edit only power.yaml in this folder. No network, installations, device access or service calls. Use only a built-in Markdown card for Home Assistant. Omit the card title. Use native ha-icon in the heading if useful. Replace the raw number with a big readable heading and a short explanation for a phone. My signed sensor.grid_power reads kW. Positive 4.2 means Importing 4.2 kW. Negative -3.0 means Exporting 3.0 kW. Exact zero means Balanced. Missing, nonnumeric, unavailable or wrong units must say No grid reading. Keep the magnitude as read, with no minus sign. Use is_number and simple numeric comparisons. No other sensors. Use states and state_attr. Check those cases. Summarize what changed.

## Review the change

> Show the complete difference from the original. Name every changed file and external dependency. Explain the exact behavior for a missing entity, unexpected unit, negative reading, zero and positive reading. Identify what you haven't tested. Stop before installing anything.

## Make it yours

> Work only on this copy of house.yaml. Plan first. Preserve the embedded image exactly. Remove the EV tile and its entity reference. Keep solar and battery information. Preserve every tap target and the contacts check. List changed paths and show only the changed lines. Do not run any service. Ask me if a device mapping is ambiguous.

## Try the contact experiment

### 01   DESIGN ONE CARD     /     ChatGPT, Claude or your preferred assistant

Design a phone Home Assistant dashboard for leaving home. Start with a one-line sketch, then just one built-in Markdown card in YAML for Manual card. Title: Before you go. binary_sensor.kitchen_window = Kitchen window. binary_sensor.back_door = Back door. Each on means open, off means closed. List every open contact and every missing, unknown or unavailable reading separately by name. Only report both closed if both explicitly read off. No tools, device access, custom cards or other entities. Keep it short. Give a test and undo.

### 02   REPORT A FAILED TEST     /     adapt the actual and expected results

I added binary_sensor.office_window (Office window) to contacts. With the first two off and the office on, the card still says Both closed. Make contacts the only list I edit. Use a namespace, show All listed contacts report closed only for a nonempty list of explicit off readings, and warn on empty. Keep the other rules. Return just the card.

### 03   CHANGE THE DESIGN     /     keep the test

Sketch three genuinely different phone layouts for this same task. Compare the first glance, one-handed use and missing readings. Then return one built-in card at a time. Keep the contacts list and all failure behavior. Make the list readable without color. Explain where the card goes and how to remove it. No device access, tools, URLs, scripts or service calls.

Use invented aliases in chat. Map them privately to your own IDs. Never share account details, household screenshots, coordinates or keys. Inspect what comes back before trying it. Prefer the included tested version for your own home.
