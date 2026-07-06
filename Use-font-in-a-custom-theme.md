# Use font in a custom theme

Use this guide to load and preview the plugin icon font in your custom theme.

Quick links:

- [Home](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting)

## Prerequisites

- A custom Playnite theme project.
- Access to the plugin install folder to copy `font.ttf`.
- A font resource key already used by your theme (for example `CommonFont`).

## Setup

1. Locate and copy `font.ttf` from the plugin folder.
2. Paste it into your theme `Fonts` folder.
3. Register or merge the font resource in your theme (Blend or XAML resource dictionary).

## Find Unicode icon codes

To inspect `font.ttf` and find icon Unicode values, you can use [FontDrop](https://fontdrop.info/).

> **Screenshot placeholder:** FontDrop showing `font.ttf` with the target glyph and its Unicode code highlighted.  
> Suggested file: `images/fontdrop-unicode-code.png`

![FontDrop — Unicode icon code](images/fontdrop-unicode-code.png)

## Example usage

Once the resource is available, use it with `DynamicResource` and an explicit Unicode code.

The built-in plugin button and view item use glyph **`U+EA38`** (`&#xEA38;`):

```xml
<TextBlock Name="PART_ButtonIcon" Text="&#xEA38;" FontFamily="{DynamicResource CommonFont}" />
```

> **Screenshot placeholder:** Theme preview or Playnite runtime showing the icon glyph rendered with the plugin font resource.  
> Suggested file: `images/theme-icon-font-rendered.png`

![Theme — rendered plugin icon font](images/theme-icon-font-rendered.png)

## Runtime fallback

If the font resource is missing at runtime, avoid relying on icon-only UI for critical actions:

- Pair icon with a text label where possible.
- Keep buttons readable even if the icon glyph does not render.

## Common errors

| Symptom                                 | Likely cause                                  | Fix                                                    |
| --------------------------------------- | --------------------------------------------- | ------------------------------------------------------ |
| Square/missing glyph                    | `font.ttf` not copied in theme resources      | Copy `font.ttf` into `Fonts`, then reload theme        |
| Glyph renders in editor but not runtime | Wrong font resource key in runtime dictionary | Reuse the same resource key loaded by the final theme  |
| Icon not visible on specific theme      | Foreground/color merge issue                  | Set explicit `Foreground` and verify style inheritance |
