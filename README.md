# Hide Donate

[Français](fr/README.md)

Hide the Donate button in the Stash navigation bar on desktop and mobile. Other links stay visible. This plugin uses CSS only and needs no configuration.

| Before | After |
| --- | --- |
| ![New, Donate, statistics, settings and help](docs/clean-en-US-before.png) | ![New, statistics, settings and help](docs/clean-en-US-after.png) |

## Install and update

1. Open **Settings → Plugins → Available Plugins**. If **NewLouwa** is already listed, skip to step 3.
2. Add **NewLouwa** with local path `newlouwa` and save this source URL.

```text
https://newlouwa.github.io/Stash-Plugins/index.yml
```

3. Install **Hide Donate** and refresh the page. Use **Installed Plugins** for updates or removal.

Already using the dedicated source or a manual copy? Keep that installation or remove it before installing from the shared source. Use only one copy.

## Manual installation

Extract [the ZIP](StashHideDonate-1.0.0.zip) into a new `StashHideDonate` folder inside the plugins directory. Reload plugins and refresh the page. To restore Donate, disable Hide Donate and refresh.

Tested on Stash 0.32.1. Requires CSS `:has()`. Changes to the donation URL or button classes may make the link reappear.
