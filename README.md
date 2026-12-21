# Hide Donate

[Français](fr/README.md)

This CSS-only plugin hides the Donate link in the desktop and mobile Stash navigation bar for all users. It leaves donation links elsewhere alone. No settings or background tasks.

## Install

1. Open **Settings → Plugins → Available Plugins** and add a source named **Hide Donate** with local path `hide-donate`.
2. Paste this URL and save the source.

```text
https://raw.githubusercontent.com/NewLouwa/StashHideDonate/main/index.yml
```

3. Install **Hide Donate** and refresh the page.

Use only one installation. If you already copied the plugin manually, move that folder outside the plugins directory and reload plugins before installing from the source.

### Manual installation

Copy the inner `StashHideDonate` folder containing the YAML and CSS files into your Stash plugins directory. Reload plugins in Settings → Plugins, then refresh the page.

Designed for Stash 0.32.1 and browsers supporting CSS `:has()`. The selector checks both the Open Collective URL and the button classes. If Stash changes them, the link may reappear.

## Undo

Disable Hide Donate and refresh. To uninstall, remove its folder, reload plugins and refresh.
