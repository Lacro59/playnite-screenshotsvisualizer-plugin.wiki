# Troubleshooting

This page lists common problems and quick fixes for **ScreenshotsVisualizer**.

## Quick navigation

- [Users](#users)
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
