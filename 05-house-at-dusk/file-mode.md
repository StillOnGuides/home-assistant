# Let an agent work on one file

Use this optional path on a disposable Home Assistant instance first. If you use the Raw configuration editor, follow [the main guide](README.md) instead. It needs no server file access.

### Set up the workspace

Keep one untouched original. Open a separate folder with only the card you want to edit. Replace personal names with aliases. Keep the rest of the server configuration and any credentials outside the workspace. Use an editor with a review pane, or compare the old and new files in a local diff tool. A folder name or a sentence in a prompt cannot enforce access control.

Using an already configured [Codex](https://learn.chatgpt.com/docs/agent-approvals-security) CLI, start from this folder with `codex --sandbox workspace-write --ask-for-approval on-request`. Check the active policy and writable roots. Workspace write may still allow reads elsewhere. With [Claude Code](https://code.claude.com/docs/en/permissions), start with `claude --permission-mode plan`, read the plan, then use scoped approvals to edit the copy. Disable extra tools and network access for commands. An online AI service still receives your prompt and file context. An isolated environment with no secrets is best.

Try [the edit request](prompts.md). Refuse requests for unrelated access. Compare against the original. In particular check URLs, templates, action targets, dependencies and any changed IDs. Test in a separate instance before moving changes yourself. The agent does not need a connection to your home.

### Register a separate file-backed dashboard

Use the configuration directory of your **test instance**. Back up the original configuration and keep an independent way to restore the file. Choose another hyphenated dashboard key and filename if either is in use. Put the six module files beside the new `house-demo.yaml`. Only include the ones you use. Adjust the IDs and units as in [the main guide](README.md).

Save this as `house-demo.yaml`. Keep the indentation. Each included file supplies one section or one card.

```yaml
views:
  - title: Home
    type: sections
    max_columns: 3
    background: radial-gradient(ellipse at top left, rgba(135, 63, 108, .32), transparent 65%), radial-gradient(ellipse at top right, rgba(74, 73, 159, .3), transparent 70%)
    sections:
      - !include room.yaml
      - !include checks.yaml
      - type: grid
        cards:
          - !include power.yaml
          - !include solar.yaml
          - !include storage.yaml
          - !include ev.yaml
```

Remove just the `ev.yaml` line to omit the charger. For no energy section remove the whole final grid starting at `- type: grid` and set max_columns to 2. The room picture is embedded. Change the included files, not the flattened house.yaml, on this path.

Merge this block into the test instance's `configuration.yaml`. Reuse existing lovelace and dashboards keys. Never duplicate them or replace the whole config.

```yaml
lovelace:
  dashboards:
    house-demo:
      mode: yaml
      title: My house
      show_in_sidebar: true
      filename: house-demo.yaml
```

Validate the configuration using the [instructions for your installation](https://www.home-assistant.io/docs/configuration/). Resolve errors before applying. A new registration can require a restart of the test instance. Our offline lab loaded that block on startup. Once registered, open My house and use the three dots → Refresh after editing an included file. A browser reload alone may use the old configuration. Restore the previous card and use Refresh again to undo. To remove the file dashboard, restore the previous registration, validate and apply it before retiring the now unused files.

See [Managing dashboards](https://www.home-assistant.io/dashboards/dashboards/) and [Splitting configuration](https://www.home-assistant.io/docs/configuration/splitting_configuration/).
