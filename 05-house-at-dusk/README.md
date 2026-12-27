# The house at dusk

What needs checking as you leave? Which way is electricity flowing? Build a dashboard around either question. Use the finished files without an AI account. The room art is embedded and the cards are built into Home Assistant.

## Pick one starting point

| Your goal | File | Destination |
| --- | --- | --- |
| Room, contacts, grid, solar, battery and car | [house.yaml](house.yaml) | Raw configuration editor of a new empty dashboard |
| Room and checks without energy | [no-energy.yaml](no-energy.yaml) | Same editor |
| Controls without art or energy | [simple.yaml](simple.yaml) | Same editor |
| Only the list of things to check | [check-card.yaml](check-card.yaml) | Add card → Manual |
| Editable modules on disk | [file-mode.md](file-mode.md) | Follow the file guide |
| AI design and debugging exercises | [prompts.md](prompts.md) | Your preferred assistant |

## First install

1. Use an administrator account. Unzip the download. Keep an untouched copy and edit a duplicate in a plain-text editor. On GitHub open a YAML file and choose Raw to see only its contents.
2. Open Settings → Devices & services → Entities. Search for your device. Open the result, then the gear. Copy the **full entity ID**. Verify the state meaning on your system. Replace every exact match of each example in your copy. Do one ID at a time, preserving quotes and indentation. Leave the long image line alone.
3. Go to Settings → Dashboards → Add dashboard → New dashboard from scratch. Give it a unique title, keep Add to sidebar on and click Create. Open the new name from the sidebar. Keep your original dashboard.
4. Click the pencil → three dots → Raw configuration editor. Check the dashboard name. If you see familiar rooms, close without saving. For a complete dashboard, copy your whole customized file starting with `views:`. Click inside the new editor, select all, paste, Save, Close, Done. Reopen it. Use Manual only for a single card.
5. On a phone the sections stack. Scroll down for power. On a wide screen read across from the room to the checks and energy section.

## Map your devices

| Example ID | Substitute | What to check |
| --- | --- | --- |
| `binary_sensor.kitchen_window` | Window contact | on means open and off means closed |
| `binary_sensor.back_door` | Door contact | Same convention. No lock action |
| `binary_sensor.office_window` | Third contact | Same convention |
| `light.sofa_lamp` | One light | The icon toggles this light. The glow and tile follow its reported state |
| `light.desk_lamp` | Another light | Independent tile |
| `sensor.grid_power` | Signed net power in kW | Positive imports, negative exports, zero balanced |
| `sensor.solar_power` | Current solar production in kW | Adjust the 8 kW maximum and gauge segments for your system |
| `sensor.battery_level` | Home battery charge in percent | Percentage alone cannot show power flow |
| `sensor.ev_power` | Charger draw in kW | Display only. It cannot start or stop charging |

Different sign or units? Verify against the inverter. Use a matching sensor or adapt and retest the logic. Watts divided by 1,000 gives kilowatts. Daily totals in kWh measure energy. Separate import and export sensors need different logic.

## Make it yours

* Remove an optional gauge or EV tile through its own menu in edit mode, then Done. In file mode omit its include. To drop the entire energy section start with no-energy.yaml.
* Add one quoted ID to the contacts list, separated by a comma. The warning pulls in the friendly name automatically. To add a permanent control, duplicate the Office window tile and change its ID too. Adding a tile or pairing a device alone does not update the warning list.
* To remove a contact, remove the list entry and tile, plus its state-icon block if pictured. To keep the picture without the lamp, remove both the conditional glow and lamp state-icon, then the tile. Never assign a lock to a light target.
* To change the room, replace only the picture-elements image value with your own image available to Home Assistant. Adjust the percentages for each icon and the glow separately. Keep ordinary controls available.

## Prove it and undo it

Use an isolated instance for experiments. Check that loading sends no commands. Toggle only a lamp you intend to change, then switch it back. Your other lamp should stay put. A contact icon opens details. The illustration is decorative.

1. Test one open contact and two open contacts. Close all except the newest one. Its name should remain visible. A missing, unknown or unavailable reading should show No reading. A stale closed reading can still be wrong. Check the actual door if in doubt.
2. Try a typo in one list entry in a disposable copy. Restore the exact ID after the warning. A wrong ID pointing to another real device requires a physical comparison.
3. In the simulated example solar stays at 5.2 kW and other demand at 2.2 kW with no battery flow. The house exports 3.0 kW. A 7.2 kW car load raises demand to 9.4 kW, importing 4.2 kW. The card reads the meter directly. It estimates no bill, forecast or savings.
4. Check a zero and an unavailable reading. Expect Balanced only for zero in the expected unit. If a card fails, check its ID, unit, editor and indentation. If the image is missing copy the complete file again or use simple.yaml.
5. Close without saving to discard an unsaved edit. Restore your untouched copy for a saved change. To retire a test dashboard choose Settings → Dashboards → the menu on its row → Delete. Check the name before confirming. Removing a dashboard cannot reverse a light you switched.

Tested on Core 2026.12.3 with synthetic devices and the native frontend in mobile and desktop browser sizes. [Dashboards](https://www.home-assistant.io/dashboards/dashboards/) · [Picture Elements](https://www.home-assistant.io/dashboards/picture-elements/) · [Markdown](https://www.home-assistant.io/dashboards/markdown/).
