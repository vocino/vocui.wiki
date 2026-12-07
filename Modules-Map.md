# Map module

Retired 2026-12-07: this module left with the scaffold strip (repo
673879a removes bars, chat, gear, map, vendor and xp back to the
eight-file core). The page below keeps the design record; the live
code is gone and its ledger rows are removed.

One blue button on the minimap for the package's regular actions,
under the module contract. Left-click pops the actions out of the
icon; right-click opens the VocUI settings tree; the page carries a
position slider plus Refresh and Survey buttons, with `/vui map`
subcommands. One module, one settings page under VocUI.

## How the button works

The button is one 31-pixel `Button` frame on the minimap's edge,
layered on LibDBIcon-1.0's recipe (as shipped in BugSack, the display
half of the BugGrabber pair: studied, not vendored, per Craft): the
ring (`Interface\Minimap\MiniMap-TrackingBorder`) rides `OVERLAY`
outside the button, an opaque disk
(`Interface\Minimap\UI-Minimap-Background`) sits behind the icon, and
the toc's stock gear (`INV_Misc_Gear_01`) centers on `ARTWORK`,
tinted the palette's blue (`rest`) at rest and gold while hovered. The
frame sits on `MEDIUM` at level 8 so minimap art never covers it. No
custom art, no custom font, nothing a Blizzard button does not
already do.

Position is one stored angle in degrees on a fixed ring radius
(`OffsetForAngle`, shared with the headless tests): 0 faces right, 90
faces up, 225 sits bottom-left like the classic buttons. The slider
re-anchors live; a bad angle falls back to the default instead of
stranding the button. Without a minimap the button hangs off the
screen corner; without tooltips the hover still repaints. Hover
follows the tooltip contract: gold title, one white job line, one
muted line teaching the clicks.

## How the pop-out works

The window is one Blizzard dialog panel hung under the button: the
backdrop numbers are Blizzard's own `BACKDROP_DIALOG_32_32`, the rows
are native `UIPanelButtonTemplate` buttons (Refresh macros, Survey
bags, VocUI settings), and the title is the package name in gold. It
re-anchors under the button on every show so it follows the button
around the ring, clamps to the screen, and starts put away. The
toggle sounds open and close; a row press plays its own sound and
puts the window away silently, like a menu that served its press.
Right-click puts a stale window away before opening settings.

## How the quick actions stay honest

The window rows, the page rows, and the slash all dispatch through
one helper (`RunBarsAction`) that calls the core slash line
(`bars refresh`, `bars survey`), so the module never calls the bars
module directly (Principles #11: modules meet only at the core). The
bars side already no-ops while disabled and pends in combat, so a
press from here is safe whatever bars is doing. Refresh sounds on,
survey sounds open, the toggle sounds like the checkbox it is.

## Decisions kept

- No drag-to-move in v1: the slider moves the button with no cursor
  math and no new API surface, and every position is a testable
  number.
- No template inheritance: Blizzard's minimap-button template only
  adds a press nudge and needs a named child; a plain button with our
  own textures is fewer moving parts.
- The map slash mirrors the buttons it dispatches (`refresh`,
  `survey`) so the regular actions read the same everywhere, and the
  help lines sit ahead of the bars lines with the house grammar
  intact.

## Available for future features

The minimap button is package affordance, not bars-only chrome.
Future regular actions should reuse this button rather than adding
another minimap icon: add them as map button rows and slash
subcommands, dispatched through core services. Other modules must not
call map directly, and map must not call them; if an action needs
shared behavior, promote it to a core service under Principles #11
and keep map as the presentation and dispatch surface.
