# Hide Donate

[Français](fr/README.md) · [Download ZIP](StashHideDonate-1.0.0.zip) · [Report an issue](https://github.com/NewLouwa/StashHideDonate/issues)

Hide **Donate** in the Stash navigation bar on desktop and mobile. The other controls and donation links elsewhere remain available.

| Before | With Hide Donate |
| --- | --- |
| ![Donate appears between New and Statistics](docs/clean-en-US-before.png) | ![New sits beside Statistics, followed by Settings and Help](docs/clean-en-US-after.png) |

*Scenes toolbar in Stash 0.32.1, captured in an isolated Docker instance.*

## Quick start

**Already using the NewLouwa source?** Install **Hide Donate** under **Settings → Plugins → Available Plugins**, then refresh the page.

Otherwise, open that same panel and add the shared source once. Set the name to **NewLouwa**, the local path to `newlouwa` and paste this URL.

```text
https://newlouwa.github.io/Stash-Plugins/index.yml
```

Save the source, install **Hide Donate** and refresh. The plugin uses one CSS rule for everyone on the instance. There are no settings or extra services.

## Try it on the Scenes page

1. Open **Scenes** and find **New** in the top bar.
2. Check that the heart and **Donate** label are gone. Statistics, settings and help should still be available.
3. To bring the link back, disable **Hide Donate** in **Settings → Plugins** and refresh. Enable it again to hide the link.

## Updates and manual installation

Use **Installed Plugins** to update or remove a copy installed from the catalog. Refresh after each change.

For a manual install, [download the ZIP](StashHideDonate-1.0.0.zip) and extract it into a folder named `StashHideDonate` inside your Stash plugins directory. The YAML and CSS files should be directly inside that folder. Reload plugins and refresh the page.

Keep one copy. If switching to the shared catalog, first uninstall the dedicated-source copy or move the manual folder outside the plugins directory and reload plugins.

## Compatibility and troubleshooting

Tested with Stash **0.32.1** in English and French. The browser must support CSS `:has()`. The rule matches the link address and button classes, so changing the interface language does not require a setting.

- **Plugin missing from the list?** Check that Stash can reach the source URL and that the URL ends in `index.yml`.
- **Donate still visible?** Check that Hide Donate is enabled, then hard-refresh the page. If Stash changed the button or link, [report the issue](https://github.com/NewLouwa/StashHideDonate/issues) with your Stash and browser versions.
- **Donate still hidden after disabling?** Check for a second copy or a custom CSS rule hiding the link.

## License

Hide Donate is released under the [MIT License](LICENSE). Copyright © 2026 NewLouwa.
