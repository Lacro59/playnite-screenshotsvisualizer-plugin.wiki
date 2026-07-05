# Addition in a custom theme

For general instructions on how to integrate plugins into Playnite custom themes, refer to the official documentation:

- [Playnite Theme Extension Integration Guide](https://api.playnite.link/docs/tutorials/themes/extensionIntegration.html)

Quick links:

- [Home](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki)
- [Gallery layouts — choosing a screenshot control](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Gallery-layouts)
- [Troubleshooting](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Troubleshooting)

***

## Specific Plugin Resources

To integrate **ScreenshotsVisualizer** into your theme, you will need the following identifiers:

- **Plugin ID**: `c6c8276f-91bf-48e5-a1d1-4bee0b493488` (used with `{PluginStatus}`)
- **SourceName**: `ScreenshotsVisualizer` (used with `{PluginSettings}`)

### Integration sanity checklist

Before troubleshooting deeper, verify these basics:

- `Plugin=ScreenshotsVisualizer` is used exactly in bindings.
- `ContentControl x:Name` matches one of the registered names exactly.
- The matching `EnableIntegration...` setting is enabled in plugin settings.
- Test on a game that actually has screenshots/captures.

***

### 1. Plugin Settings

These properties are accessible through:

```text
{PluginSettings Plugin=ScreenshotsVisualizer, Path=SettingName}
```

| Setting Property                        | Type | Default | Description                                                    |
| --------------------------------------- | ---- | ------- | -------------------------------------------------------------- |
| `EnableIntegrationButton`               | bool | false   | Displays or hides the plugin button.                           |
| `EnableIntegrationButtonDetails`        | bool | false   | Displays or hides the details count/date on the plugin button. |
| `EnableIntegrationViewItem`             | bool | false   | Displays or hides the screenshots view item in game lists.     |
| `EnableIntegrationShowSinglePicture`    | bool | false   | Displays or hides the single screenshot control.               |
| `EnableIntegrationShowPictures`         | bool | false   | Displays or hides the horizontal screenshots list control.     |
| `EnableIntegrationShowPicturesVertical` | bool | false   | Displays or hides the vertical screenshots list control.       |
| `EnableIntegrationPicturesList`         | bool | false   | Displays or hides the full screenshots grid/tab control.       |

***

### 2. Selected Game Data

These properties correspond to the currently selected game and are exposed through:

```text
{PluginSettings Plugin=ScreenshotsVisualizer, Path=Property}
```

| Data Property     | Type               | Description                                                            |
| ----------------- | ------------------ | ---------------------------------------------------------------------- |
| `HasData`         | bool               | Indicates whether the selected game has screenshots or video captures. |
| `ListScreenshots` | `List<Screenshot>` | Contains the screenshots associated with the selected game.            |

Each `Screenshot` object exposes the following properties for custom UI bindings:

- `FileName` (`string`): Absolute path to the screenshot or video file.
- `FileNameOnly` (`string`): File name including its extension.
- `Modifed` (`DateTime`): Last modification timestamp of the file.
- `IsVideo` (`bool`): `True` if the file is a video (`.mp4`, `.avi`, `.mkv`, `.webm`).
- `FileSize` (`long`): File size in bytes.
- `FileSizeString` (`string`): User-friendly file size, for example `1.8 MB`.
- `SizeString` (`string`): Image resolution or video dimensions, for example `1920x1080`.
- `ImageThumbnail` (`string`): Absolute path to the cached image thumbnail; falls back to `FileName` if disabled.
- `Thumbnail` (`string`): Absolute path to the cached video thumbnail.

For implementation details, see [Screenshot.cs](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/blob/main/source/Models/Screenshot.cs).

***

### 3. UI Controls

To display the built-in plugin UI components, insert a `ContentControl` with one of the following registration names:

```xml
<!-- View item (game list/grid details indicator) -->
<ContentControl x:Name="ScreenshotsVisualizer_PluginViewItem" />

<!-- Action button -->
<ContentControl x:Name="ScreenshotsVisualizer_PluginButton" />

<!-- Single screenshot viewer -->
<ContentControl x:Name="ScreenshotsVisualizer_PluginSinglePicture" />

<!-- Horizontal screenshot list -->
<ContentControl x:Name="ScreenshotsVisualizer_PluginListScreenshots" />

<!-- Vertical screenshot list -->
<ContentControl x:Name="ScreenshotsVisualizer_PluginListScreenshotsVertical" />

<!-- Full grid / screenshot manager tab -->
<ContentControl x:Name="ScreenshotsVisualizer_PluginScreenshots" />
```

> **Screenshot placeholder:** Theme editor or game details view showing at least one `ContentControl` slot filled by the plugin (for example horizontal strip or button).  
> Suggested file: `images/theme-contentcontrol-slots.png`

![Theme integration — ContentControl slots](images/theme-contentcontrol-slots.png)

***

### 4. Custom Integration Examples

#### Custom Clickable Button

Use the name `PART_CustomSsvButton` on any WPF `Button` to automatically assign the click handler that opens the screenshots manager window:

```xml
<Button Name="PART_CustomSsvButton">
    <StackPanel Orientation="Horizontal">
        <TextBlock Text="📷 Screenshots: " />
        <TextBlock Text="{PluginSettings Plugin=ScreenshotsVisualizer, Path=ListScreenshots.Count}" />
    </StackPanel>
</Button>
```

> **Screenshot placeholder:** Custom `PART_CustomSsvButton` in game details with screenshot count visible.  
> Suggested file: `images/theme-custom-ssv-button.png`

![Custom clickable button example](images/theme-custom-ssv-button.png)

#### Custom Grid (WrapPanel) of Screenshots

You can bind your own UI elements to the raw screenshots list to display a grid layout:

> [!WARNING]
> Native `WrapPanel` in a custom `ListBox` is not virtualized. For large screenshot collections, prefer built-in gallery controls. See [Gallery layouts — Performance and custom bindings](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin/wiki/Gallery-layouts#performance-and-custom-bindings).

```xml
<ListBox ItemsSource="{PluginSettings Plugin=ScreenshotsVisualizer, Path=ListScreenshots}"
         ScrollViewer.HorizontalScrollBarVisibility="Disabled">
    <ListBox.ItemsPanel>
        <ItemsPanelTemplate>
            <WrapPanel />
        </ItemsPanelTemplate>
    </ListBox.ItemsPanel>

    <ListBox.ItemTemplate>
        <DataTemplate>
            <Border BorderThickness="1"
                    BorderBrush="#FF555555"
                    CornerRadius="5"
                    Margin="5"
                    Padding="5"
                    Width="160">
                <StackPanel>
                    <Grid Height="90">
                        <Image Source="{Binding ImageThumbnail}" Stretch="UniformToFill" />

                        <Border Background="#88000000"
                                CornerRadius="3"
                                Padding="4,2"
                                Margin="3"
                                HorizontalAlignment="Right"
                                VerticalAlignment="Bottom"
                                Visibility="{Binding IsVideo, Converter={StaticResource BooleanToVisibilityConverter}}">
                            <TextBlock Text="🎥 Video"
                                       Foreground="White"
                                       FontSize="10"
                                       FontWeight="Bold" />
                        </Border>
                    </Grid>

                    <TextBlock Text="{Binding FileNameOnly}"
                               TextTrimming="CharacterEllipsis"
                               Margin="0,5,0,0"
                               FontWeight="SemiBold" />

                    <TextBlock Text="{Binding SizeString}"
                               Foreground="#FF888888"
                               FontSize="11" />
                </StackPanel>
            </Border>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

> **Screenshot placeholder:** Custom `WrapPanel` grid bound to `ListScreenshots` in game details (few items visible).  
> Suggested file: `images/theme-custom-wrap-grid.png`

![Custom WrapPanel grid example](images/theme-custom-wrap-grid.png)

#### Custom Horizontal Scrollable List of Screenshots

Here is the same template configured for horizontal scrolling:

```xml
<ListBox ItemsSource="{PluginSettings Plugin=ScreenshotsVisualizer, Path=ListScreenshots}"
         ScrollViewer.HorizontalScrollBarVisibility="Auto"
         ScrollViewer.VerticalScrollBarVisibility="Disabled">
    <ListBox.ItemsPanel>
        <ItemsPanelTemplate>
            <VirtualizingStackPanel Orientation="Horizontal" />
        </ItemsPanelTemplate>
    </ListBox.ItemsPanel>

    <ListBox.ItemTemplate>
        <DataTemplate>
            <Border BorderThickness="1"
                    BorderBrush="#FF555555"
                    CornerRadius="5"
                    Margin="5"
                    Padding="5"
                    Width="160">
                <StackPanel>
                    <Grid Height="90">
                        <Image Source="{Binding ImageThumbnail}" Stretch="UniformToFill" />

                        <Border Background="#88000000"
                                CornerRadius="3"
                                Padding="4,2"
                                Margin="3"
                                HorizontalAlignment="Right"
                                VerticalAlignment="Bottom"
                                Visibility="{Binding IsVideo, Converter={StaticResource BooleanToVisibilityConverter}}">
                            <TextBlock Text="🎥 Video"
                                       Foreground="White"
                                       FontSize="10"
                                       FontWeight="Bold" />
                        </Border>
                    </Grid>

                    <TextBlock Text="{Binding FileNameOnly}"
                               TextTrimming="CharacterEllipsis"
                               Margin="0,5,0,0"
                               FontWeight="SemiBold" />

                    <TextBlock Text="{Binding SizeString}"
                               Foreground="#FF888888"
                               FontSize="11" />
                </StackPanel>
            </Border>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```
