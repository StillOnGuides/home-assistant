# Show only the lights still on

Start with [rooms.yaml](rooms.yaml) for the bedtime tutorial. Try the [individual lights demo](#follow-along-with-individual-lights) if you only want to practice without setting up helpers.

## Bedtime checklist by room

Use [rooms.yaml](rooms.yaml) for the room version. It is a complete Manual card for your own installation. Keep the checklist at the top of the view. Each room with a light on has one row. **Turn on bedroom fan** appears only when the fan reports off. The upper switch controls lights only. Loading the dashboard never starts the fan.

Keep the regular controls below the checklist. Use a single column of sections, with the checklist in the first section and the regular controls in the next. For a single section, drag the finished Manual card above your room controls.

1. In **Settings → Devices & services → Helpers**, choose **Create helper → Group → Light group**. Choose your own rooms. The example calls the first group **Living room lights**. Select the individual lights you want to switch off together. The room switch controls the selected lamps either way. **All entities** determines when the group reports on. Leave it off so even one light left on keeps the room visible. Turn it on and a room with one lamp on and one off will disappear. Repeat for **Bedroom lights**. Rooms and areas alone do not create these helpers.
2. Find the two group IDs and your fan ID under **Settings → Devices & services → Entities**. Keep your usual controls on the dashboard. Add a separate **Manual** card and paste all of [rooms.yaml](rooms.yaml). Before saving, check both `light.` IDs against your groups and `fan.bedroom_fan` against your fan. Leave an ID unchanged if it already matches. In the code editor, select just an ID and type its domain and part of the name, such as `light.liv`. Choose the group in the suggestions. If suggestions are missing, paste the exact ID from Entities. If you have no fan, skip the fan tile and remove the entire second `- type: entity-filter` block through the end of the file.
3. If you use a fan, keep its regular Tile card beneath the two lights in Bedroom. To add it, edit that section, choose **+ → By card → Tile**, select the same fan and save. Use a fan that supports on and off commands. A read-only entity may show its state without a switch. No fan? Skip this step and the fan checks below.
4. Turn on one light in each room. The switch beside **Lights still on** targets the listed rooms that report on. A row switch targets just that room. With the fan off, switch off the lights from the header. Only the fan task should remain. Use the switch beside **Turn on bedroom fan**. That row disappears and the Bedroom tile reads **On**. Turn the fan off from its regular tile and the task returns. Repeat with the fan already running. Switching off the lights leaves the fan running. Check outside edit mode. An unavailable, unknown or missing fan will not appear as an off task. If the task is missing when the fan is off, check the regular tile and verify the ID in the second filter. The optional bulb warning checks lights only.
5. Test each bulb on its own, including new bulbs. A missing or unavailable light can leave a room off the list. See the [optional warning](#optional-warning-for-missing-readings). Check the physical result before relying on it. To undo, remove this card. Remove only helpers you created for it after checking for other uses.

[Group behavior](https://www.home-assistant.io/integrations/group/) · [Tile card](https://www.home-assistant.io/dashboards/tile/) · [Optional glass theme](#optional-glass-styling)

## Optional warning for missing readings

A group can report off when one bulb is off and another is unavailable. [check-reporting.yaml](check-reporting.yaml) adds a separate warning that checks individual members of your Light groups.

1. Add another **Manual** card, paste that entire file and replace the two quoted group IDs on the line that starts with `{% set rooms`. Keep the quotes and brackets. Use Light groups that contain individual bulbs directly.
2. Save and choose **Done**. Outside edit mode the card hides when every listed member reports a value. An unknown or unavailable member gets a warning. If the group ID is missing or has no member list, verify the ID and the helper type. Also check whether all the bulbs in the room have lost power or stopped reporting.
3. Check that each intended group ID appears in both cards. To undo, remove the warning card.

It cannot detect a bulb left out of the group, a stale reading still marked on or off, or a physical fault that Home Assistant cannot see. It never operates a device. [Markdown card](https://www.home-assistant.io/dashboards/markdown/)

### When your setup changes

- **Another lamp in a room**. Add it to the existing Light group. Both cards use that membership automatically. Turn on just that lamp and check that its room appears.
- **Another room**. Create its Light group. Add its ID under the first (lights) `entities` list in [rooms.yaml](rooms.yaml). To include that room in missing-reading alerts, add a comma after the last ID, then add the new quoted ID before the closing bracket in the `rooms` list in [check-reporting.yaml](check-reporting.yaml). If you rename a group ID or remove a room, update both lists where used.
- **Test the warning**. Leave a known working light on, then temporarily use a nonexistent group ID in the warning card only. Check for the group warning and restore the exact ID. This tests a missing group reference. An individual bulb must report unknown or unavailable to trigger its own warning.

## Follow along with individual lights

**[Open start.yaml](start.yaml)** and use the copy button to copy all 13 lines. [The finished version](with-spotlights.yaml) adds the living room spotlights. Both are complete dashboard cards.

1. Open the [Home Assistant demo](https://demo.home-assistant.io/) on a computer. The devices are simulated. At home, use a dashboard you can already edit. If asked to take control of an automatic dashboard, cancel and use a separate editable dashboard instead.
2. Select the pencil at the top right. Select **+** in a section, choose **By card**, search for **Manual**, and open it.
3. Select everything in the card editor and paste the whole file. The initial configuration error should clear. A notice about the visual editor is expected. In the demo, keep the example IDs. With the floor and bar lamps on and the flood light off, you should see two switches. If the demo starts differently, use the regular tiles to match those states first.
4. At home, under `entities:`, select only `light.floor_lamp`. Leave the indentation, dash and space. Start typing `light.` and part of your light’s ID. Choose the right suggestion. If no suggestions appear, open **Settings → Devices & services → Entities** in a separate tab and copy the full ID. Replace only the ID after the dash. Repeat for your other lights and remove any unused lines.
5. Keep the quotes around `"on"`. Check the preview, then **Save** and **Done**. Switch off one demo light and watch its row disappear. Switch off the other and the card disappears. Use an original light tile to turn it on again.

## The missing spotlights

The list only checks the IDs you supply. Open the card editor again. Immediately below the flood light, add this single line with the same indentation as its neighbors.

```yaml
  - light.living_room_spotlights
```

The editor can show a temporary error while the line is incomplete. With the spotlights and both lamps on, look for three switches. Save and select Done. Compare against [with-spotlights.yaml](with-spotlights.yaml) if yours looks different.

## Two optional changes to the routine

For one-tap lights out, edit the existing card. Under `card`, change `show_header_toggle: false` to `show_header_toggle: true`. Leave `show_empty: false` alone. Save and choose Done. The switch beside Still on turns off the lights currently shown, then the whole card disappears. Use the regular tiles to turn them back on. Set the toggle back to false to remove that switch.

[Bedtime example](bedtime-example.yaml) is a separate automation idea for Home Assistant 2024.10 or later. Keep it out of the dashboard card. On an installation with an occupancy sensor, start a new empty automation, open its YAML editor and replace all three example entity IDs with your own before enabling it. The example checks at 11 PM in Home Assistant's configured time zone and turns off two lamps only when the occupancy sensor reports off. If the room is occupied or the sensor is unavailable then, the action is skipped. It will not try again that night. A motion sensor may miss someone sitting still.

The individual lights walkthrough demonstrates the header switch with simulated lights. The scheduled automation is an illustration. For a safe rehearsal use a test installation and a notification in place of the light action. Test a nearby scheduled time with both occupancy states, then inspect the traces. Run actions skips the top-level condition. Disable or delete the test automation afterward.

[Automation basics](https://www.home-assistant.io/docs/automation/basics/) · [Testing](https://www.home-assistant.io/docs/automation/testing/)

## Optional glass styling

The checklist works on its own. [Bedtime glass](bedtime-glass.yaml) changes the appearance of a whole dashboard view, including other cards on that tab. It uses Home Assistant themes and needs no custom cards or HACS. Try it in a separate view on an installation where you can edit configuration files. Skip this section in the public demo.

1. Back up your configuration. If you already use `themes: !include_dir_merge_named themes` under `frontend:`, copy [bedtime-glass.yaml](bedtime-glass.yaml) into that folder. For a different folder, use yours. If you define themes inline, indent the entire file so **Bedtime glass** sits one level below the existing `themes:` key. Keep the relative indentation of the remaining lines. Keep only one `frontend:` and one `themes:` entry. Check that there is no existing theme called **Bedtime glass**.
2. If you have no theme configuration yet, create a `themes` folder beside `configuration.yaml` and put the file there. Merge the following into `configuration.yaml`. If `frontend:` already exists, add just the indented line beneath it.

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

3. Run **Developer tools → YAML → Check configuration**. Fix any errors before continuing. For a new include or a change to `configuration.yaml`, restart Home Assistant after a successful check. For an existing folder include, run **Developer tools → Actions → frontend.reload_themes**.
4. Edit the dashboard, then edit the **view** using the pencil next to the tab name. Choose **Bedtime glass** in **Theme**, save and finish editing. The video uses dark mode for a black background with pink accents. Choose **Dark** in your profile for the same look, or keep light mode for a pale pink version. This mode setting affects the rest of the interface on this device too. For the rooms version, keep the regular fan tile beneath the two lights in Bedroom. For the individual lights example, place the finished checklist above a Living room heading and four regular Tile cards for the same lights. Give the living room spotlights tile the short name **Spotlights**. Those tiles stay available when the list is empty.
5. Check both light and dark modes on your devices. Some styling variables can change across frontend releases. If the effect or contrast looks wrong, restore the view's previous theme. On a slow tablet, try removing the blur line. To uninstall after deselecting, delete just `bedtime-glass.yaml` from the theme folder and reload themes. For inline themes remove only the Bedtime glass definition, check and restart. Remove a folder include only if you added it solely for this theme and the folder is empty.

[Theme configuration](https://www.home-assistant.io/integrations/frontend/) · [Dashboard views](https://www.home-assistant.io/dashboards/views/)

## If nothing appears

Turn on one listed light with its original control. Check its exact ID and state. An unavailable light won’t match `"on"`. Temporarily set `show_empty: true` if you want to see the card when there are no matches. Keep the regular controls so you can turn lights back on.

Remove just this card to undo the change. The demo can reset on refresh.

[Entity filter card](https://www.home-assistant.io/dashboards/entity-filter/) · [Entities card](https://www.home-assistant.io/dashboards/entities/) · [Find entity IDs](https://www.home-assistant.io/docs/configuration/entities_domains/)
