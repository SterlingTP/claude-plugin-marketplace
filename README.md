# SterlingTP Claude Code plugins

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins/marketplace-reference) for SterlingTP's
plugins.

| Plugin | What it does |
|---|---|
| [code-reviews](plugins/code-reviews/README.md) | `/code-reviews:pre-push-review` reviews a change before it is pushed with five parallel read-only reviewer subagents, verifies each finding, fixes the real ones and re-reviews once. |

## Install

In Claude Code:

```
/plugin marketplace add SterlingTP/claude-plugin-marketplace
/plugin install code-reviews@sterlingtp-plugins
```

Or from a terminal:

```powershell
claude plugin marketplace add SterlingTP/claude-plugin-marketplace
```

```powershell
claude plugin install code-reviews@sterlingtp-plugins
```

To pick up new versions later, run `/plugin marketplace update sterlingtp-plugins`.

### Suggest it to everyone on a project

Add this to the project's `.claude/settings.json`. Claude Code then knows the marketplace in that project; each person
still installs the plugin once (`claude plugin install code-reviews@sterlingtp-plugins --scope project`).

```json
{
  "extraKnownMarketplaces": {
    "sterlingtp-plugins": {
      "source": { "source": "github", "repo": "SterlingTP/claude-plugin-marketplace" }
    }
  },
  "enabledPlugins": { "code-reviews@sterlingtp-plugins": true }
}
```

## Layout

```
.claude-plugin/marketplace.json     the marketplace: its name and the list of plugins
plugins/<plugin>/                   one folder per plugin
  .claude-plugin/plugin.json        name, version, description
  agents/  skills/  templates/      the plugin's parts
```

## Changing a plugin

1. Edit the files under `plugins/<plugin>/`.
2. Bump `version` in that plugin's `.claude-plugin/plugin.json`. Installed copies only update when it changes.
3. Validate the marketplace and the plugin:

   ```powershell
   claude plugin validate . --strict
   ```

   ```powershell
   claude plugin validate ./plugins/code-reviews --strict
   ```

4. Try it without installing: `claude --plugin-dir ./plugins/code-reviews` in a project to review.

## License

[MIT](LICENSE)
