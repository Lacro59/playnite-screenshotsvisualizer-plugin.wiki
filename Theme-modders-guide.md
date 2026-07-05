# Theme modders guide

This page is the main entry point for integrating **ScreenshotsVisualizer** into custom Playnite themes.

## Start here

1. Add plugin controls with correct `ContentControl` names.
2. Choose the right gallery layout for your theme slot.
3. Add localization and icon font resources.
4. Use troubleshooting if controls or bindings are not visible.

## Main pages for modders

- [Addition in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Addition-in-a-custom-theme) — Identifiers, controls, bindings, and custom examples.
- [Gallery layouts — choosing a screenshot control](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Gallery-layouts) — Compare gallery controls and sizing behavior.
- [Use localization string in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Use-localization-string-in-a-custom-theme) — Merge localization resources and use plugin keys.
- [Use font in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Use-font-in-a-custom-theme) — Load icon font and use Unicode glyphs.
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting) — Fix common integration and binding problems.

## Suggested integration sequence

- Enable only required `EnableIntegration...` toggles.
- Validate one control first.
- Add advanced templates and custom grids after baseline works.

> **Screenshot placeholder:** Theme game details with at least two plugin controls visible (for example button + gallery strip).  
> Suggested file: `images/theme-modders-guide-integration-overview.png`

![Theme modders guide — integration overview](images/theme-modders-guide-integration-overview.png)

## Related

- [Home](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/User-guide)
