# Per-game screenshots path

Use per-game configuration when one title needs a **dedicated folder** that does not fit your global templates (custom location, renamed library entry, non-Steam game, or a path that would collide with `{Name}`).

Quick links:

- [Home](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/User-guide)
- [Global screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Global-screenshots-path)
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting)

## Global vs per-game

| Approach     | When to use it                                                                   |
| ------------ | -------------------------------------------------------------------------------- |
| **Global**   | Same folder pattern works for most or all games (Steam, Xbox Game Bar, cloud).   |
| **Per-game** | One game needs a unique folder, or global sources must be ignored for that game. |

If a global template already matches your case (for example `{SteamScreenshotsDir}\{GameId}\screenshots`), prefer [Global screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Global-screenshots-path) instead of duplicating settings per title.

## Local folders vs Steam links

These are **different mechanisms**:

| Mechanism                         | Where it is set                    | What the theme shows                            |
| --------------------------------- | ---------------------------------- | ----------------------------------------------- |
| **Steam screenshot links**        | Game **Links** section in Playnite | Remote URLs — can lag when the theme loads them |
| **ScreenshotsVisualizer folders** | Plugin **Configuration** tab       | Local files scanned into `ListScreenshots`      |

A custom theme (for example PS5Reborn) may still show Steam links even when local folders are configured. Once local files are detected by the plugin, remove Steam screenshot links from the game's Links section to avoid slow remote loading.

## Recommended workflow

1. Open plugin settings → **Configuration**.
2. Click **Add a game** and pick the title from your library.

![Per-game configuration — select a game to configure](images/per-game-add-game-dialog.png)

3. With that game selected in **Contexts**, review its sources on the right. Click **Add a source** to add a folder.

![Per-game configuration — contexts, sources, and override global](images/per-game-override-global.png)

4. Set the **Screenshot folder** path (fixed path or variables — same rules as [Global screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Global-screenshots-path)).
5. In the source editor, pick a **Test game** and confirm the resolved path status.

![Per-game configuration — add screenshot source editor](images/per-game-add-source-editor.png)

6. Save the source, then save plugin settings.
7. Refresh the game's screenshot data (see [Refresh after changes](#refresh-after-changes)).
8. Open the screenshots manager on that game and confirm files appear **before** checking the theme.

### Override global sources for this game

By default, applicable **global** sources are merged with per-game sources at scan time.

Enable **Override global sources for this game** when:

- only the per-game folder(s) should be used for that title, or
- a global source points to the wrong directory for this game.

When override is enabled, global sources are skipped for that game (archive folder rules still apply).

## Path examples (per-game)

| Situation                         | Example path                                       |
| --------------------------------- | -------------------------------------------------- |
| Fixed folder you maintain by hand | `D:\GameCaptures\My RPG\screenshots`               |
| Folder next to install directory  | `{InstallDir}\screenshots`                         |
| Playnite extra metadata           | `{PlayniteDir}\ExtraMetadata\{GameId}\Screenshots` |
| Dropbox by game name              | `{DropboxFolder}\Screenshots\{Name}`               |

Use **Test game** in the source editor to validate expansion. Prefer `{GameId}` over `{Name}` when folder names must stay unique.

## Refresh after changes

After adding or editing folder sources:

1. Save plugin settings.
2. Select the game in Playnite and refresh its screenshot data (context menu or plugin refresh action, depending on your setup).
3. Re-open game details so theme bindings reload `ListScreenshots`.

If the manager UI is empty, the theme will stay empty too — fix the path or scan first.

## Validate in the theme

Per-game folders feed the same theme bindings as global configuration:

- Built-in controls: see [Addition in a custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Addition-in-a-custom-theme).
- Enable the matching `EnableIntegration...` toggles in plugin settings.
- Troubleshooting: [Nothing appears in my custom theme](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting#nothing-appears-in-my-custom-theme).

![Per-game validation — screenshots detected in the manager](images/per-game-manager-validation.png)

## Related

- [User guide](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/User-guide)
- [Global screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Global-screenshots-path)
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting)
