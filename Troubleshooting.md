# Troubleshooting

This page lists common problems and quick fixes for **ScreenshotsVisualizer**.

## Quick navigation

- [Users](#users)
  - [Global screenshots path does not scan files](#global-screenshots-path-does-not-scan-files)
  - [Per-game folder configured but nothing appears](#per-game-folder-configured-but-nothing-appears)
  - [Steam links work in theme but local folders do not](#steam-links-work-in-theme-but-local-folders-do-not)
- [Theme Modders](#theme-modders)
- [Need more help](#need-more-help)

## Users

### Global screenshots path does not scan files

#### Symptoms (Global screenshots path)

- Expected folder contains files, but plugin list is empty.

#### Likely causes (Global screenshots path)

- Variable expansion points to a wrong directory.
- Path is inaccessible (permissions or offline share).
- Variable values differ from expected runtime context.

#### Fix (Global screenshots path)

1. Test with a simple fixed path first, then reintroduce variables.
2. Verify variable usage with [Global screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Global-screenshots-path).
3. Ensure the folder is reachable by the current Windows user session.

### Per-game folder configured but nothing appears

#### Symptoms (Per-game folder)

- A folder was set for one game in plugin **Configuration**, but the screenshots manager or theme stays empty.

#### Likely causes (Per-game folder)

- The game was not added via **Add a game** in **Contexts** (path set elsewhere only).
- Resolved path does not exist or contains unsupported file extensions.
- Screenshot data was not refreshed after saving settings.
- **Override global sources** is off and merged global paths still point elsewhere.
- Theme checks plugin data while Steam **Links** still load remote images (see below).

#### Fix (Per-game folder)

1. Follow [Per-game screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Per-game-screenshots-path).
2. Use **Test game** in the source editor and confirm **Resolved folder exists**.
3. Refresh the game scan, then open the screenshots manager — files must appear there first.
4. Enable the correct `EnableIntegration...` toggles if the issue is theme-only ([Troubleshooting — Theme Modders](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting#theme-modders)).

### Steam links work in theme but local folders do not

#### Symptoms (Steam links vs local folders)

- Screenshots from Steam **Links** show in a custom theme but lag.
- Locally configured folders do not appear in the same theme slot.

#### Likely causes (Steam links vs local folders)

- The theme displays Steam link URLs, not plugin `ListScreenshots`.
- Local path is wrong, not scanned, or plugin manager is empty for that game.
- Both mechanisms are active; the theme prefers remote links.

#### Fix (Steam links vs local folders)

1. Validate local files in the plugin manager ([Per-game screenshots path — Validate in the theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Per-game-screenshots-path#validate-in-the-theme)).
2. Remove Steam screenshot entries from the game's **Links** section once local files work.
3. For Steam library captures, consider a global template `{SteamScreenshotsDir}\{GameId}\screenshots` from [Global screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Global-screenshots-path) instead of web links.

## Theme Modders

### Nothing appears in my custom theme

#### Symptoms (Nothing appears in custom theme)

- Plugin controls are not visible in game details.
- `ContentControl` slots exist in XAML, but no UI is rendered.

#### Likely causes (Nothing appears in custom theme)

- Related integration toggles are disabled in plugin settings.
- `ContentControl` `x:Name` does not match the expected registration name.

#### Fix (Nothing appears in custom theme)

1. Enable only the controls you use in plugin settings (`EnableIntegration...` flags).
2. Verify slot names exactly match supported names from [Addition in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Addition-in-a-custom-theme#3-ui-controls).
3. Reload Playnite theme view and re-check the selected game.

### My custom bindings return empty values

#### Symptoms (Custom bindings return empty values)

- `{PluginSettings Plugin=ScreenshotsVisualizer, Path=...}` returns empty.
- Screenshot count stays at `0` even for games with captures.

#### Likely causes (Custom bindings return empty values)

- Plugin name is incorrect in binding.
- Selected game has no scanned captures.
- Binding path typo.

#### Fix (Custom bindings return empty values)

1. Use `Plugin=ScreenshotsVisualizer` exactly.
2. Validate path keys against [Addition in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Addition-in-a-custom-theme#2-selected-game-data).
3. Confirm the game has screenshots in the manager UI.

### Localization keys do not resolve

#### Symptoms (Localization keys do not resolve)

- `DynamicResource LOCSsv...` shows blank text.
- Theme editor cannot resolve plugin localization keys.

#### Likely causes (Localization keys do not resolve)

- `LocSource.xaml` is not merged in theme resources.
- Key name mismatch.

#### Fix (Localization keys do not resolve)

1. Merge the plugin `LocSource.xaml` in your theme resources.
2. Check key names in [Use localization string in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Use-localization-string-in-a-custom-theme).
3. For safe UI, apply a string-to-visibility converter for empty text.

### Font icon does not display

#### Symptoms (Font icon does not display)

- Icon appears as a square or missing glyph.

#### Likely causes (Font icon does not display)

- Plugin font file is not copied into theme resources.
- Wrong font family resource used in XAML.

#### Fix (Font icon does not display)

1. Copy the plugin `font.ttf` into the theme `Fonts` folder.
2. Reference the same font resource used by your theme.
3. Validate using guidance from [Use font in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Use-font-in-a-custom-theme).

### Performance drops with large custom grids

#### Symptoms (Performance drops with large custom grids)

- Scrolling is stuttery when many screenshots are bound in custom XAML.

#### Likely causes (Performance drops with large custom grids)

- Custom `ListBox` + native `WrapPanel` disables virtualization.

#### Fix (Performance drops with large custom grids)

1. Prefer built-in gallery controls for large collections.
2. If using custom templates, keep item visuals light and avoid non-virtualized wraps.
3. See performance notes in [Gallery layouts — choosing a screenshot control](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Gallery-layouts#performance-and-custom-bindings).

## Need more help

- Open an issue: <https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/issues>
- Include your Playnite version, plugin version, theme name, and screenshots of the failing area.
