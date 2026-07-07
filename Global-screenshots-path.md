# Global screenshots path

You can configure a global directory path for all games by using replacement variables.

Quick links:

- [Home](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki)
- [Per-game screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Per-game-screenshots-path)
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting)

## Per-game alternative

If only one title needs a custom folder (or must ignore global sources), use [Per-game screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Per-game-screenshots-path) instead of duplicating global templates.

## Recommended workflow

Use this order to avoid hard-to-diagnose path issues:

1. Start with a simple fixed local path.
2. Confirm screenshots are detected.
3. Add variables incrementally (`{GameId}`, then `{Name}`, then provider-specific variables).
4. Keep the final path stable across runs.

## Ready-to-use path templates

| Use case                        | Template                                           |
| ------------------------------- | -------------------------------------------------- |
| Local extra metadata by game ID | `{PlayniteDir}\ExtraMetadata\{GameId}\Screenshots` |
| Steam per game                  | `{SteamScreenshotsDir}\{GameId}\screenshots`       |
| Dropbox folder by game name     | `{DropboxFolder}\Screenshots\{Name}`               |
| OneDrive folder by game name    | `{OneDriveFolder}\Screenshots\{Name}`              |
| Xbox Game Bar captures          | `{XboxGamebarScreenshotsDir}`                      |

## Examples

For a game with **GameId** `203160` and **Name** `Tomb Raider`:

| Global path                                        | Expanded path                                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------------- |
| `{PlayniteDir}\ExtraMetadata\{GameId}\Screenshots` | `C:\Playnite\ExtraMetadata\203160\Screenshots`                                  |
| `{DropboxFolder}\Screenshots\{Name}`               | `C:\Dropbox\Screenshots\Tomb Raider`                                            |
| `{SteamScreenshotsDir}\{GameId}\screenshots`       | `C:\Program Files (x86)\Steam\userdata\123456789\760\remote\203160\screenshots` |

![Global screenshots path — plugin settings](images/global-screenshots-path-settings.png)

***

## Operational recommendations

### Permissions and accessibility

- Make sure the current Windows user can read the target folder.
- If you use a network path (`\\server\share\...`), ensure the share is available at Playnite runtime.
- Avoid removable or intermittent drives for primary scan paths.

### Avoid path collisions

- Prefer `{GameId}` (stable unique key) over `{Name}` when possible.
- `{Name}` can create collisions between similarly named games.
- If you must use `{Name}`, combine it with another discriminator (for example `{Platform}` or `{GameId}`).

### Name safety and invalid characters

- Some game names may contain characters that are unsafe in folder names.
- If a `{Name}`-based path fails, switch to `{GameId}` first to validate your configuration quickly.

### Validation checklist

Before reporting a bug, validate:

- The expanded folder exists and contains files.
- Variables resolve to the expected runtime values.
- The path is reachable in the same Windows session as Playnite.
- A fixed non-variable path works in the same plugin setup.

***

## Playnite Built-in Variables

You can use standard [Playnite variables](https://api.playnite.link/docs/manual/advanced/gameVariables.html):

| Variable           | Description                               |
| ------------------ | ----------------------------------------- |
| `{InstallDir}`     | Game installation directory.              |
| `{InstallDirName}` | Name of the installation folder.          |
| `{ImagePath}`      | Game ISO/ROM path, if set.                |
| `{ImageName}`      | Game ISO/ROM file name.                   |
| `{ImageNameNoExt}` | Game ISO/ROM file name without extension. |
| `{PlayniteDir}`    | Playnite installation directory.          |
| `{Name}`           | Game name.                                |
| `{Platform}`       | Game platform.                            |
| `{GameId}`         | Game ID.                                  |
| `{DatabaseId}`     | Game database ID.                         |
| `{PluginId}`       | Game library plugin ID.                   |
| `{Version}`        | Game version.                             |
| `{EmulatorDir}`    | Emulator installation directory.          |

***

## Plugin-Specific Variables

The plugin also expands the following path and library-specific variables:

| Variable                      | Description                                   |
| ----------------------------- | --------------------------------------------- |
| `{DropboxFolder}`             | Dropbox home directory.                       |
| `{OneDriveFolder}`            | OneDrive home directory.                      |
| `{SteamId}`                   | Steam user ID.                                |
| `{SteamAccountId}`            | Steam account ID.                             |
| `{SteamInstallDir}`           | Steam installation directory.                 |
| `{SteamScreenshotsDir}`       | Steam screenshots directory.                  |
| `{GogScreenshotDir}`          | GOG screenshots directory.                    |
| `{XboxGamebarScreenshotsDir}` | Xbox Game Bar captures/screenshots directory. |
| `{UbisoftInstallDir}`         | Ubisoft Connect installation directory.       |
| `{UbisoftScreenshotsDir}`     | Ubisoft Connect screenshots directory.        |
| `{RetroArchScreenshotsDir}`   | RetroArch screenshots directory.              |
| `{WinDir}`                    | Windows directory path.                       |
| `{AllUsersProfile}`           | All Users profile folder path.                |
| `{AppData}`                   | Application Data folder path.                 |
| `{HomePath}`                  | User home directory path.                     |
| `{UserName}`                  | Current logged-in user name.                  |
| `{ComputerName}`              | Current computer name.                        |
| `{UserProfile}`               | User profile folder path.                     |
| `{HomeDrive}`                 | Home drive letter.                            |
| `{SystemDrive}`               | System drive letter.                          |
| `{SystemRoot}`                | System root folder path.                      |
| `{Public}`                    | Public directory path.                        |
| `{CommonProgramW6432}`        | Common Program Files (64-bit) folder path.    |
| `{CommonProgramFiles}`        | Common Program Files folder path.             |
| `{ProgramFiles}`              | Program Files folder path.                    |
| `{CommonProgramFiles(x86)}`   | Common Program Files (x86) folder path.       |
| `{ProgramFiles(x86)}`         | Program Files (x86) folder path.              |

## Related

- [Home](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/User-guide)
- [Per-game screenshots path](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Per-game-screenshots-path)
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting)
