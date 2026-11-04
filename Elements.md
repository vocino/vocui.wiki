# Elements

The native element catalog: every text style, color, and frame
element VocUI is allowed to reach for, listed by the job it does.
Extracted from the Forever client's own UI source (the `forever`
branch of the UI source mirror, build 1.60.1 (70755):
`Blizzard_Fonts_Shared`, `Blizzard_Colors`, `Blizzard_SharedXML`,
`Blizzard_UIPanelTemplates`). Re-extract when the build moves, in
the same pass as the API ledger.

How to use it: name the element, and the name is the implementation.
A design, a prompt, or a spec that says "the title in
`GameFontNormalLarge`, the subtext in `GameFontHighlightSmall`" is
already a build instruction, because these names are the game's own
font objects and templates. Nothing here is invented, and nothing
outside this page gets used for text or chrome without being added
here first, with its source.

## Text, by role

All Friz Quadrata unless noted. Sizes are the game's own heights.

| Role | Element | Size | Color |
|---|---|---|---|
| Panel title | `GameFontNormalLarge` | 16 | gold `ffd100` |
| Heading | `GameFontNormal` | 12 | gold `ffd100` |
| Heading, larger | `GameFontNormalMed2` | 14 | gold `ffd100` |
| Heading, huge | `GameFontNormalHuge` | 20 | gold `ffd100` |
| Body | `GameFontHighlight` | 12 | white |
| Body, small | `GameFontHighlightSmall` | 10 | white |
| Body, larger | `GameFontHighlightLarge` | 16 | white |
| Subtext | `GameFontDisable` | 12 | gray 0.5 |
| Subtext, small | `GameFontNormalSmall` | 10 | gold `ffd100` |
| Caption | `GameFontDisableSmall` | 10 | gray 0.35 |
| Muted small | `GameFontDarkGraySmall` | 10 | gray 0.35 |
| Restriction, warning | `GameFontRed` | 12 | (1, 0.1, 0.1) |
| Restriction, small | `GameFontRedSmall` | 10 | (1, 0.1, 0.1) |
| Positive state | `GameFontGreen` | 12 | (0.1, 1, 0.1) |
| Button label | `DialogButtonNormalText` | 16 | gold `ffd100` |
| Button label, hovered | `DialogButtonHighlightText` | 16 | white |
| Tooltip title | `GameTooltipHeaderText` | 14 | white |
| Tooltip body | `GameTooltipText` | 12 | white |
| Tooltip small | `GameTooltipTextSmall` | 10 | white |
| Numbers on bars | `NumberFontNormal` | system | white, outlined |
| Numbers, large | `NumberFontNormalLarge` | system | white, outlined |
| Numbers, huge | `NumberFontNormalHuge` | 30, Skurri | white, outlined |
| Chat | `ChatFontNormal` | system | white |
| Quest heading | `QuestTitleFont` | 18, Morpheus | black, on parchment |
| Quest body | `ItemTextFontNormal` | 15, Morpheus | (0.18, 0.12, 0.06) |
| Spell sub-line | `SubSpellFont` | 10 | (0.35, 0.2, 0) |
| Error line | `ErrorFont` | 16 | gold `ffd100` |

The four VocUI type levels in [Craft](Craft) map onto this table:
title is `GameFontNormalLarge`, heading is `GameFontNormal`, body
is `GameFontHighlight`, muted is `GameFontDisable`. A design that
needs a fifth level takes it from this table and says so in Craft.

## Colors

Font colors, as constants in code and values in design:

- `NORMAL_FONT_COLOR`: gold (1, 0.82, 0), `ffd100`. The heading
  color everywhere in the game.
- `HIGHLIGHT_FONT_COLOR` / `WHITE_FONT_COLOR`: white (1, 1, 1).
- Disabled gray: (0.5, 0.5, 0.5); caption gray: (0.35, 0.35, 0.35).
- Red: (1, 0.1, 0.1). Green: (0.1, 1, 0.1).
- Parchment ink: (0.18, 0.12, 0.06), for text on light surfaces.

Item quality colors (`ITEM_QUALITY_COLORS`, used by every tooltip
in the game): Poor `9d9d9d`, Common `ffffff`, Uncommon `1eff00`,
Rare `0070dd`, Epic `a335ee`, Legendary `ff8000`, Artifact
`e6cc80`, Heirloom `00ccff`.

VocUI's own palette tokens live in [Craft](Craft) and in
`core/Palette.lua`; where a token and a game color are the same
value, the game name wins in designs and the token name wins in
code, and they are never allowed to drift apart.

## Frame elements

Templates are the game's own; using one is how a VocUI surface
looks native instead of adjacent.

Panels and chrome:

- `DefaultPanelTemplate`, `DefaultPanelFlatTemplate`: the standard
  options-style panel.
- `NineSlicePanelTemplate`: a panel built on a nine-slice layout,
  for custom chrome.
- `InsetFrameTemplate`: a recessed inner area inside a panel.
- `PortraitFrameTemplate`, `PortraitFrameFlatTemplate`: a panel
  with the round portrait cutout.
- `BasicFrameTemplate`, `TranslucentFrameTemplate`: plain bordered
  and translucent windows.
- `PanelDragBarTemplate`, `PanelResizeButtonTemplate`,
  `MaximizeMinimizeButtonFrameTemplate`: the moving, resizing, and
  collapsing furniture, so a VocUI frame drags like a Blizzard one.

Controls:

- `MagicButtonTemplate`: the standard gold dialog button.
- `PanelTabButtonTemplate`: tabs along a panel's edge.
- `NineSliceCheckButtonTemplate`: the native checkbox.
- `DropdownWithSteppersTemplate`: dropdown with stepper arrows.
- `KeyBindingTemplate`: a keybind capture row.
- The settings pages use the Settings interface's own controls, not
  these; see the settings standard in [Craft](Craft).

Tooltip chrome: the nine-slice layouts `TooltipDefaultLayout` and
`TooltipDefaultDarkLayout` are what the game's tooltips wear.
VocUI tooltips are the game's tooltip with VocUI lines in it, per
the tooltip contract in [Craft](Craft); custom tooltip frames
start from the same layouts.

## Keeping it current

This page is a snapshot of the client's source at the build named
at the top. When the build-currency check reports a moved build,
the font and template files named at the top are re-read in the
bump pass, and any changed element is updated here in the same
commit series as the API ledger.
