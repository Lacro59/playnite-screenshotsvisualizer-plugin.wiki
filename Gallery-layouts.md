# Gallery layouts — choosing a screenshot control

ScreenshotsVisualizer exposes **six** custom theme elements; **three** of them are gallery layouts with different scroll and sizing behaviour. This page helps you pick the right gallery control and see how it fits with the other theme slots.

> For general theme integration (identifiers, settings bindings, `ContentControl` names), see [Addition in a custom theme](Addition-in-a-custom-theme).
>
> If a control does not show or behaves unexpectedly, see [Troubleshooting](Troubleshooting).

***

## Quick comparison

|                            | **Horizontal strip**                                                               | **Horizontal wrap grid**                                | **Vertical column**                                   |
| -------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------- |
| **Control**                | `PluginListScreenshots`                                                            | `PluginScreenshots`                                     | `PluginListScreenshotsVertical`                       |
| **Theme slot name**        | `ScreenshotsVisualizer_PluginListScreenshots`                                      | `ScreenshotsVisualizer_PluginScreenshots`               | `ScreenshotsVisualizer_PluginListScreenshotsVertical` |
| **Settings toggle**        | `EnableIntegrationShowPictures`                                                    | `EnableIntegrationPicturesList`                         | `EnableIntegrationShowPicturesVertical`               |
| **Layout panel**           | `VirtualizingStackPanel` (horizontal, single row)                                  | `VirtualizingWrapPanel` (rows left-to-right, then wrap) | `VirtualizingStackPanel` (vertical, single column)    |
| **Scroll direction**       | Horizontal                                                                         | Vertical (primary)                                      | **Vertical only**                                     |
| **Horizontal scroll**      | Yes (when items overflow width)                                                    | No (wraps to new rows)                                  | **No** (`HorizontalScrollBarVisibility=Disabled`)   |
| **Mouse wheel**            | Scrolls horizontally (custom handler)                                              | Standard vertical scroll                                | Standard vertical scroll                              |
| **Thumbnail size**         | **Dynamic** — fills available height in the theme slot (minus optional date label) | **Fixed** 170×96 px                                     | **Fixed** ~150 px cell height (image up to ~120 px)   |
| **Item width**             | Driven by image aspect ratio + slot height                                         | ~220 px column (filename + thumbnail + delete)          | Stretches to slot width (~**220 px** recommended)     |
| **Extra UI per item**      | Optional modification date below thumbnail                                         | Filename above thumbnail; delete button                 | Optional modification date below thumbnail            |
| **User actions**           | Select item (opens linked single picture if configured)                            | Select + delete                                         | Select only                                           |
| **Best theme slot**        | Narrow **fixed height** band (e.g. game details footer)                            | Wide **tall** area (dedicated screenshots tab / panel)  | **Narrow** column (~220 px wide), moderate/tall height |
| **Many screenshots (50+)** | Good — horizontal stack virtualization                                             | Good — wrap virtualization (~18 live items at scroll)   | Good — vertical stack virtualization                  |
| **Few screenshots (1–5)**  | Ideal — cinematic strip                                                            | Works; more chrome per item                             | Ideal — clean single column                           |

### Integration guardrails

Use this quick checklist before changing layout:

- Enable only the gallery toggles you actually use (`EnableIntegrationShowPictures`, `EnableIntegrationShowPicturesVertical`, `EnableIntegrationPicturesList`).
- Confirm the `ContentControl` `x:Name` matches the selected gallery control.
- Keep one gallery first, validate it, then add `PluginSinglePicture` link behavior.
- For **`PluginListScreenshotsVertical`**, set an explicit **narrow `Width`** on the theme slot (~220 px) so tiles stay in one column.
- For large libraries, avoid custom non-virtualized `WrapPanel` templates.

> **Screenshot placeholder:** Side-by-side comparison of the three gallery layouts (horizontal strip, horizontal wrap grid, vertical column) in a theme.  
> Suggested file: `images/gallery-layouts-comparison.png`

![Gallery layouts — visual comparison](images/gallery-layouts-comparison.png)

***

## Layout details

### Horizontal strip (`PluginListScreenshots`)

A **single-row** filmstrip. Items are laid out side by side; overflow scrolls horizontally.

#### Strip sizing

- Control `Height` is bound to the plugin setting `IntegrationShowPicturesHeight` (configurable in plugin settings).
- `MinHeight` / `MaxHeight` on the theme `ContentControl` still apply.
- Thumbnail `MaxHeight` is computed from the slot height minus the optional date label row.

#### Strip UX notes

- Mouse wheel over the list scrolls **left/right**, not up/down.
- Optional date label per item (`HideScreenshotsInfos` setting).
- Pairs well with `PluginSinglePicture` when `LinkWithSinglePicture` is enabled — selecting a strip item updates the large preview.

#### Strip typical use

- Horizontal banner under game metadata.
- Compact preview row where vertical space is limited.

### Horizontal wrap grid (`PluginScreenshots`)

A **multi-row grid** that fills available width, then wraps to the next row. Uses the `VirtualizingWrapPanel` library (virtualized; safe for large collections).

#### Grid sizing

- Control `Width` / `Height` come from the theme `ContentControl` (no fixed plugin height setting).
- Each item is a ~220 px wide column: filename, 170×96 thumbnail, delete button.

#### Grid UX notes

- Vertical scrollbar when content exceeds slot height.
- Delete is available per item (confirmation dialog).
- Filename is always shown above the thumbnail.

#### Grid typical use

- Full screenshots tab in game details.
- Grid-style browsing when the user may delete captures from the theme.

### Vertical column (`PluginListScreenshotsVertical`)

A **single-column** list. Items stack top to bottom; overflow scrolls **vertically only**. There is **no horizontal scrollbar** and no multi-column wrap.

Uses `VirtualizingStackPanel` with `Orientation=Vertical` (not `VirtualizingWrapPanel`).

#### Vertical column sizing

- Control `Width`, `Height`, `MinHeight`, and `MaxHeight` come from the theme `ContentControl` (not the `IntegrationShowPicturesHeight` plugin setting).
- Each item has a fixed **~150 px** cell height (image area up to ~120 px + optional date label below).
- Item width **stretches** to the slot width — use a **narrow** theme slot (~**220 px**) for a sidebar-column look.

Example theme slot:

```xml
<ContentControl x:Name="ScreenshotsVisualizer_PluginListScreenshotsVertical"
                Width="220" MinHeight="280" Height="400" MaxHeight="500"
                HorizontalAlignment="Left" />
```

#### Vertical column UX notes

- **Vertical scroll only** — horizontal scrolling is disabled on the built-in `ListBox`.
- Similar selection behaviour to the horizontal strip (no delete in-theme).
- Optional date label per item (`HideScreenshotsInfos` setting).
- Pairs well with `PluginSinglePicture` when `LinkWithSinglePicture` is enabled.

#### Vertical column typical use

- Side column in game details (narrow slot next to description or metadata).
- When you want a **scrollable thumbnail list** without horizontal overflow or multi-column wrapping.

> **Note:** Earlier plugin versions used `VirtualizingWrapPanel` (`Orientation=Vertical`), which filled height then wrapped to additional columns (and could introduce horizontal scrolling). The current control intentionally uses a **single vertical stack** for predictable sidebar behaviour.

***

## All custom theme elements

ScreenshotsVisualizer registers **six** `ContentControl` targets via `AddCustomElementSupport`. Each maps to a built-in control; enable it in plugin settings before placing the slot in your theme.

| Built-in control                | Theme `ContentControl` name                           | Settings toggle                                                               | Height / sizing                                    | Role                                                                 |
| ------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------- |
| `PluginViewItem`                | `ScreenshotsVisualizer_PluginViewItem`                | `EnableIntegrationViewItem`                                                   | Inherits `FontSize` / `Foreground` from theme slot | Small icon in **grid or list** game views when the game has captures |
| `PluginButton`                  | `ScreenshotsVisualizer_PluginButton`                  | `EnableIntegrationButton` (+ `EnableIntegrationButtonDetails` for count/date) | Theme slot                                         | Toolbar / details **button** that opens the screenshots manager      |
| `PluginSinglePicture`           | `ScreenshotsVisualizer_PluginSinglePicture`           | `EnableIntegrationShowSinglePicture`                                          | `IntegrationShowSinglePictureHeight` (settings)    | **Large preview** of the latest or selected capture (image or video) |
| `PluginListScreenshots`         | `ScreenshotsVisualizer_PluginListScreenshots`         | `EnableIntegrationShowPictures`                                               | `IntegrationShowPicturesHeight` (settings)         | **Horizontal filmstrip** gallery (strip layout on this page)         |
| `PluginListScreenshotsVertical` | `ScreenshotsVisualizer_PluginListScreenshotsVertical` | `EnableIntegrationShowPicturesVertical`                                       | Theme `ContentControl` width and height            | **Vertical column** gallery (single column on this page)             |
| `PluginScreenshots`             | `ScreenshotsVisualizer_PluginScreenshots`             | `EnableIntegrationPicturesList`                                               | Theme `ContentControl` width and height            | **Horizontal wrap** gallery with delete (full grid tab on this page) |

**Not a theme element:** `SsvScreenshotsManager` is opened from the sidebar, top panel, or `PluginButton` — it is not inserted as a `ContentControl` in custom themes.

**Alternative button:** any WPF `Button` named `PART_CustomSsvButton` receives the click handler that opens the manager (see [Addition in a custom theme](Addition-in-a-custom-theme#custom-clickable-button)).

***

## When to use which gallery control

Use this decision guide after you decided to show a **gallery** (not just an icon, button, or single large preview).

| Your goal                                                                           | Use                                                                                                                      |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Compact **horizontal band** under game info; height controlled from plugin settings | `PluginListScreenshots`                                                                                                  |
| **Dedicated tab or large panel**; user may **delete** captures from the theme       | `PluginScreenshots`                                                                                                      |
| **Narrow side column**; vertical scroll only, no horizontal overflow                | `PluginListScreenshotsVertical`                                                                                          |
| **Large preview + strip** — clicking a thumbnail updates the big picture            | `PluginListScreenshots` (or vertical column / full grid) **+** `PluginSinglePicture`, with `LinkWithSinglePicture` enabled |
| Only show that screenshots exist in library views                                   | `PluginViewItem` alone (no gallery)                                                                                      |
| Open manager without embedding a gallery                                            | `PluginButton` or `PART_CustomSsvButton`                                                                                 |

### Gallery control — quick chooser

```text
Need in-theme delete?
  yes → PluginScreenshots
  no  → Is the slot a short horizontal band?
          yes → PluginListScreenshots
          no  → Need vertical-only scroll in a narrow column?
                  yes → PluginListScreenshotsVertical
                  no  → PluginScreenshots (wide tab / panel)
```

### Recommended theme patterns

| Pattern                  | Elements                                        | Typical placement                                        |
| ------------------------ | ----------------------------------------------- | -------------------------------------------------------- |
| **Minimal**              | `PluginViewItem` + `PluginButton`               | Library indicator + one action in game details           |
| **Preview row**          | `PluginListScreenshots`                         | Footer of game details (fixed height band)               |
| **Preview + hero image** | `PluginSinglePicture` + `PluginListScreenshots` | Hero image on top, strip below (`LinkWithSinglePicture`) |
| **Full management tab**  | `PluginScreenshots`                             | Dedicated screenshots tab in game details                |
| **Sidebar column**       | `PluginListScreenshotsVertical`                 | Narrow column (~220 px) next to description or metadata    |

Enable only the integrations you place in the theme. Unused controls stay hidden when their setting is off.

***

## Performance and custom bindings

The built-in **`PluginScreenshots`** wrap control virtualizes items via `VirtualizingWrapPanel`: only a small number of `ListBoxItem` containers are alive while scrolling (typically on the order of **15–20**, regardless of total screenshot count).

The built-in **stack** galleries (`PluginListScreenshots`, `PluginListScreenshotsVertical`) use `VirtualizingStackPanel` for efficient scrolling along a single axis.

If you build your **own** `ListBox` with a native `WrapPanel` (as shown in [Addition in a custom theme](Addition-in-a-custom-theme#custom-grid-wrappanel-of-screenshots)), **virtualization is disabled**. That approach is acceptable for a handful of items but will degrade with large libraries. Prefer a built-in gallery control when games can have dozens of captures.

Thumbnails are pre-generated during library scan and loaded synchronously from cache paths (`ImageThumbnail` / `Thumbnail` bindings). No `IsAsync` binding is required.

***

## Related settings

| Setting                              | Affects                                                                         |
| ------------------------------------ | ------------------------------------------------------------------------------- |
| `IntegrationShowPicturesHeight`      | Height of **`PluginListScreenshots`** only                                      |
| `IntegrationShowSinglePictureHeight` | Height of **`PluginSinglePicture`**                                             |
| `HideScreenshotsInfos`               | Hides per-item date labels on strip and vertical column                         |
| `AddBorder`                          | Optional border around thumbnails (strip + vertical column; full grid uses `Tag`) |
| `AddBorderSinglePicture`             | Border on single-picture preview                                                |
| `LinkWithSinglePicture`              | Gallery selection updates `PluginSinglePicture` when enabled                    |
| `EnableIntegrationButtonDetails`     | Count and date on `PluginButton`                                                |

See [Addition in a custom theme — Plugin Settings](Addition-in-a-custom-theme#1-plugin-settings) for the full settings table.
