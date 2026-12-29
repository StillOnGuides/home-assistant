# Give your whole Home Assistant a new look

One file changes the colors, cards, menus and background across Home Assistant. Your dashboards stay as they are, and you can go back at any time.

- [still-on-glass.yaml](still-on-glass.yaml) is the theme from the video, in pink. It has a dark version and a daytime version.
- [more-colors.yaml](more-colors.yaml) adds three more: ocean, forest and ember.

You need an administrator account and a way to edit Home Assistant's files. The video uses the **File editor** app. To install it, open **Settings → Apps**, click **Install app** and choose File editor. After it installs, turn on **Show in sidebar** and click **Start**. If you don't see Apps in your settings, your type of installation doesn't include them, so edit the same files the way you usually do.

Make a [backup](https://www.home-assistant.io/common-tasks/general/#backups) first, as you would before any change to your configuration.

## Add the theme

1. Open File editor from the sidebar, click the folder in the top corner and open `configuration.yaml`. Look for these two lines. A new installation already has them.

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

   - **Both lines are missing.** Add them and save.
   - **There's a `frontend:` line with no `themes:` line under it.** Add only the second line beneath it and save. Never have two `frontend:` lines, because Home Assistant only keeps the last one.
   - **Your `themes:` line names a different folder.** Leave it alone and use that folder in the next steps.
   - **Your themes are written out in this file, or your `themes:` line names one file.** Don't add a second `themes:` line, because your own themes would disappear. Paste the new theme below your other themes in the same place, with its first line level with their names, and go to step 5.

2. Click the folder again. You should see `configuration.yaml` in the list. If there is no folder called `themes` beside it, click **New folder**, type `themes` in lowercase and click **OK**.
3. Open the `themes` folder, click **New file**, type `still-on-glass.yaml` and click **OK**. Then open the new file.
4. Open [still-on-glass.yaml](still-on-glass.yaml) here, use the copy button, paste everything into your new file and save it. Keep the spaces at the start of each line.
5. Click the search icon in Home Assistant, type `reload themes` and choose **Themes**. There's no message when it's done.
6. Click your name at the bottom of the sidebar, open the **Theme** list and choose **Still On glass**.

The choice is saved to your user, so your phone and tablet follow. Other people keep their own look. With **Theme mode** set to **Auto**, each device uses the daytime version when it is in light mode.

## Other colors

Add [more-colors.yaml](more-colors.yaml) to the same folder in the same way and reload themes. **Still On glass ocean**, **Still On glass forest** and **Still On glass ember** then appear in the Theme list.

To mix your own, change `primary-color` under `dark:`. That's the color of buttons and links, and of lights, switches and fans that are on. There is a second `primary-color` under `light:` for the daytime version. Choose something darker there, because pale colors are hard to read on white. Reload themes to see the change. If you want to keep the original as well, make a second file from `still-on-glass.yaml`, give it a new name and change the theme's name on its first line. Two themes can't share a name.

## Give one section its own theme

This works in dashboards that are laid out in sections. Edit your dashboard, open the menu with three dots above a section and click **Edit**. Choose a theme under **Appearance**, click **Save** and then **Done**. In other versions the tab may be called **Settings**.

## If you write your own theme

Put dark colors under `modes:` and `dark:`, as in this small example. Without those two lines Home Assistant treats the theme as a light one. It fills in the rest with daytime colors, and menus can end up with white text on a white background.

```yaml
My theme:
  modes:
    dark:
      primary-color: "#ff7eb6"
      lovelace-background: "#130f1d"
      ha-card-background: "#261d36"
      primary-text-color: "#ffffff"
      secondary-text-color: "#d9cbd8"
```

This one has no daytime version, so it stays dark in light mode too.

## Put it back

Open your profile and click the X next to the theme's name. If you gave a section its own theme, edit that section and clear its theme too.

To remove the files as well, first make sure everyone who chose one of these themes has cleared it in their own profile. Home Assistant remembers the choice even when the theme is gone. Then delete `still-on-glass.yaml` and `more-colors.yaml` from the `themes` folder and reload themes. You can leave the two lines in `configuration.yaml`, and they're ready if you add another theme.

## If something looks wrong

- **The theme isn't in the list.** Check that `configuration.yaml` has one `frontend:` line and that the folder is called `themes`. Reload themes again. If it still isn't there, open **Settings → Tools → YAML** and click **Check configuration**. Fix any error it shows. Restart Home Assistant only after the check passes.
- **There's an error after you saved.** The spaces at the start of a line have probably changed. Paste the whole file again.
- **A tablet feels slow.** Delete the `ha-card-backdrop-filter` line, which blurs what's behind the cards, and reload themes.
- **A custom card keeps its old colors.** Some cards from the Marketplace set their own colors and ignore part of a theme. A built-in card with a color you picked yourself keeps that color, too.

Tested with Home Assistant 2026.12.3 and its built-in cards, in dark and light mode, on a computer and at phone and tablet sizes. Theme settings can change between versions. [Theme documentation](https://www.home-assistant.io/integrations/frontend/)

This independent tutorial project is unaffiliated with Home Assistant or Nabu Casa.
