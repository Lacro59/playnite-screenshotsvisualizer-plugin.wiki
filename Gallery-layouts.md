# Gallery layouts — choosing a screenshot control

ScreenshotsVisualizer exposes **six** custom theme elements; **three** of them are gallery layouts with different scroll and sizing behaviour. This page helps you pick the right gallery control and see how it fits with the other theme slots.

> For general theme integration (identifiers, settings bindings, `ContentControl` names), see [Addition in a custom theme](Addition-in-a-custom-theme).
>
> If a control does not show or behaves unexpectedly, see [Troubleshooting](Troubleshooting).

***

## Quick comparison

|                            | **Horizontal strip**                                                               | **Horizontal wrap grid**                                | **Vertical wrap grid**                                |
| -------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------- |
| **Control**                | `PluginListScreenshots`                                                            | `PluginScreenshots`                                     | `PluginListScreenshotsVertical`                       |
| **Theme slot name**        | `ScreenshotsVisualizer_PluginListScreenshots`                                      | `ScreenshotsVisualizer_PluginScreenshots`               | `ScreenshotsVisualizer_PluginListScreenshotsVertical` |
| **Settings toggle**        | `EnableIntegrationShowPictures`                                                    | `EnableIntegrationPicturesList`                         | `EnableIntegrationShowPicturesVertical`               |
| **Layout panel**           | `VirtualizingStackPanel` (horizontal, single row)                                  | `VirtualizingWrapPanel` (rows left-to-right, then wrap) | `VirtualizingWrapPanel` (`Orientation=Vertical`)      |
| **Scroll direction**       | Horizontal                                                                         | Vertical (primary)                                      | Vertical (primary)                                    |
| **Mouse wheel**            | Scrolls horizontally (custom handler)                                              | Standard vertical scroll                                | Standard vertical scroll                              |
| **Thumbnail size**         | **Dynamic** — fills available height in the theme slot (minus optional date label) | **Fixed** 170×96 px                                     | **Fixed** 200×150 px per cell                         |
| **Item width**             | Driven by image aspect ratio + slot height                                         | ~220 px column (filename + thumbnail + delete)          | 200 px column                                         |
| **Extra UI per item**      | Optional modification date below thumbnail                                         | Filename above thumbnail; delete button                 | Optional modification date below thumbnail            |
| **User actions**           | Select item (opens linked single picture if configured)                            | Select + delete                                         | Select only                                           |
| **Best theme slot**        | Narrow **fixed height** band (e.g. game details footer)                            | Wide **tall** area (dedicated screenshots tab / panel)  | Medium width, moderate height                         |
| **Many screenshots (50+)** | Good — horizontal virtualization                                                   | Good — wrap virtualization (~18 live items at scroll)   | Good — same wrap virtualization                       |
| **Few screenshots (1–5)**  | Ideal — cinematic strip                                                            | Works; more chrome per item                             | Works; grid may look sparse                           |

### Integration guardrails

Use this quick checklist before changing layout:

- Enable only the gallery toggles you actually use (`EnableIntegrationShowPictures`, `EnableIntegrationShowPicturesVertical`, `EnableIntegrationPicturesList`).
- Confirm the `ContentControl` `x:Name` matches the selected gallery control.
- Keep one gallery first, validate it, then add `PluginSinglePicture` link behavior.
- For large libraries, avoid custom non-virtualized `WrapPanel` templates.

> **Screenshot placeholder:** Side-by-side comparison of the three gallery layouts (horizontal strip, horizontal wrap grid, vertical wrap grid) in a theme.  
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

### Vertical wrap grid (`PluginListScreenshotsVertical`)

A **multi-column grid** that fills available height, then wraps to the next column (vertical orientation on the wrap panel).

#### Vertical grid sizing

- Fixed **200×150** px cells (image area + optional date label).
- Control `Height` / `MaxHeight` / `MinHeight` come from the theme `ContentControl` (not the `IntegrationShowPicturesHeight` plugin setting).

#### Vertical grid UX notes

- Similar selection behaviour to the horizontal strip (no delete in-theme).
- Optional date label per item.

#### Vertical grid typical use

- Side column in game details.
- When you want a grid look but prefer a taller, narrower slot than `PluginScreenshots`.

***

## All custom theme elements

ScreenshotsVisualizer registers **six** `ContentControl` targets via `AddCustomElementSupport`. Each maps to a built-in control; enable it in plugin settings before placing the slot in your theme.

| Built-in control                | Theme `ContentControl` name                           | Settings toggle                                                               | Height / sizing                                    | Role                                                                 |
| ------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------- |
| `PluginViewItem`                | `ScreenshotsVisualizer_PluginViewItem`                | `EnableIntegrationViewItem`                                                   | Inherits `FontSize` / `Foreground` from theme slot | Small icon in **grid or list** game views when the game has captures |
| `PluginButton`                  | `ScreenshotsVisualizer_PluginButton`                  | `EnableIntegrationButton` (+ `EnableIntegrationButtonDetails` for count/date) | Theme slot                                         | Toolbar / details **button** that opens the screenshots manager      |
| `PluginSinglePicture`           | `ScreenshotsVisualizer_PluginSinglePicture`           | `EnableIntegrationShowSinglePicture`                                          | `IntegrationShowSinglePictureHeight` (settings)    | **Large preview** of the latest or selected capture (image or video) |
| `PluginListScreenshots`         | `ScreenshotsVisualizer_PluginListScreenshots`         | `EnableIntegrationShowPictures`                                               | `IntegrationShowPicturesHeight` (settings)         | **Horizontal filmstrip** gallery (strip layout on this page)         |
| `PluginListScreenshotsVertical` | `ScreenshotsVisualizer_PluginListScreenshotsVertical` | `EnableIntegrationShowPicturesVertical`                                       | Theme `ContentControl` height                      | **Vertical wrap** gallery (vertical grid on this page)               |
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
| **Side column** or medium-width area; grid of fixed-size tiles without delete       | `PluginListScreenshotsVertical`                                                                                          |
| **Large preview + strip** — clicking a thumbnail updates the big picture            | `PluginListScreenshots` (or vertical grid / full grid) **+** `PluginSinglePicture`, with `LinkWithSinglePicture` enabled |
| Only show that screenshots exist in library views                                   | `PluginViewItem` alone (no gallery)                                                                                      |
| Open manager without embedding a gallery                                            | `PluginButton` or `PART_CustomSsvButton`                                                                                 |

### Gallery control — quick chooser

```text
Need in-theme delete?
  yes → PluginScreenshots
  no  → Is the slot a short horizontal band?
          yes → PluginListScreenshots
          no  → PluginListScreenshotsVertical (narrow/medium column)
                or PluginScreenshots (wide tab)
```

### Recommended theme patterns

| Pattern                  | Elements                                        | Typical placement                                        |
| ------------------------ | ----------------------------------------------- | -------------------------------------------------------- |
| **Minimal**              | `PluginViewItem` + `PluginButton`               | Library indicator + one action in game details           |
| **Preview row**          | `PluginListScreenshots`                         | Footer of game details (fixed height band)               |
| **Preview + hero image** | `PluginSinglePicture` + `PluginListScreenshots` | Hero image on top, strip below (`LinkWithSinglePicture`) |
| **Full management tab**  | `PluginScreenshots`                             | Dedicated screenshots tab in game details                |
| **Sidebar column**       | `PluginListScreenshotsVertical`                 | Narrow column next to description or metadata            |

Enable only the integrations you place in the theme. Unused controls stay hidden when their setting is off.

***

## Performance and custom bindings

The built-in wrap controls virtualize items: only a small number of `ListBoxItem` containers are alive while scrolling (typically on the order of **15–20**, regardless of total screenshot count).

If you build your **own** `ListBox` with a native `WrapPanel` (as shown in [Addition in a custom theme](Addition-in-a-custom-theme#custom-grid-wrappanel-of-screenshots)), **virtualization is disabled**. That approach is acceptable for a handful of items but will degrade with large libraries. Prefer a built-in gallery control when games can have dozens of captures.

Thumbnails are pre-generated during library scan and loaded synchronously from cache paths (`ImageThumbnail` / `Thumbnail` bindings). No `IsAsync` binding is required.

***

## Related settings

| Setting                              | Affects                                                                         |
| ------------------------------------ | ------------------------------------------------------------------------------- |
| `IntegrationShowPicturesHeight`      | Height of **`PluginListScreenshots`** only                                      |
| `IntegrationShowSinglePictureHeight` | Height of **`PluginSinglePicture`**                                             |
| `HideScreenshotsInfos`               | Hides per-item date labels on strip and vertical grid                           |
| `AddBorder`                          | Optional border around thumbnails (strip + vertical grid; full grid uses `Tag`) |
| `AddBorderSinglePicture`             | Border on single-picture preview                                                |
| `LinkWithSinglePicture`              | Gallery selection updates `PluginSinglePicture` when enabled                    |
| `EnableIntegrationButtonDetails`     | Count and date on `PluginButton`                                                |

See [Addition in a custom theme — Plugin Settings](Addition-in-a-custom-theme#1-plugin-settings) for the full settings table.
