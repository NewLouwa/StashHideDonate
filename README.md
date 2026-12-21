# Hide Donate

[Français](fr/README.md)

This CSS-only plugin hides the Donate link in the desktop and mobile Stash navigation bar for all users. It leaves donation links elsewhere alone. No settings or background tasks.

## Install

Copy the inner `StashHideDonate` folder containing the YAML and CSS files into your Stash plugins directory. Reload plugins in Settings → Plugins, then refresh the page.

Designed for Stash 0.32.1 and browsers supporting CSS `:has()`. The selector checks both the Open Collective URL and the button classes. If Stash changes them, the link may reappear.

## Undo

Disable Hide Donate and refresh. To uninstall, remove its folder, reload plugins and refresh.
