# Use localization string in a custom theme

Use this guide to load and preview plugin localization keys in your custom theme.

Quick links:

- [Home](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting)

## Prerequisites

- A custom Playnite theme project.
- Access to plugin `LocSource.xaml`.
- Theme resources configured to merge external dictionaries.

## Setup

1. Locate and copy plugin `LocSource.xaml`.
2. Add or merge it into your theme resources (Blend or XAML dictionaries).
3. Reference localization keys via `DynamicResource`.

> **Screenshot placeholder:** Theme resources (Blend or XAML) with `LocSource.xaml` merged into the active dictionary.  
> Suggested file: `images/theme-locsource-merged.png`

![Theme — LocSource.xaml merged](images/theme-locsource-merged.png)

## Example usage

```xml
<TextBlock Text="{DynamicResource LOCSsvTitle}" Style="{DynamicResource BaseTextBlockStyle}" />
```

> **Screenshot placeholder:** Game details or theme preview showing a `LOCSsv...` label resolved at design time or runtime.  
> Suggested file: `images/theme-localization-label.png`

![Theme — resolved localization label](images/theme-localization-label.png)

## Runtime fallback when plugin keys are missing

If the plugin is not installed (or resources are missing), localization keys may resolve to empty text.

Use a string-to-visibility converter to hide empty labels:

```xml
<TextBlock Text="{DynamicResource LOCSsvTitle}"
           Margin="0,15,0,5"
           Style="{DynamicResource BaseTextBlockStyle}"
           Visibility="{Binding RelativeSource={RelativeSource Self}, Path=Text, Converter={converters:StringNullOrEmptyToVisibilityConverter}}" />
```

## Common errors

| Symptom                                 | Likely cause                         | Fix                                                                |
| --------------------------------------- | ------------------------------------ | ------------------------------------------------------------------ |
| `DynamicResource LOCSsv...` is empty    | `LocSource.xaml` not merged          | Merge `LocSource.xaml` into active runtime dictionaries            |
| Key works in editor but not in Playnite | Resource dictionary scope mismatch   | Ensure merge is done in dictionaries loaded by runtime theme       |
| Layout shows blank gaps                 | Missing fallback visibility handling | Use string-to-visibility converter for labels based on plugin keys |

***

> [!WARNING]
> Localization keys are embedded into the final theme by the Playnite toolbox, but this does not affect performance.
