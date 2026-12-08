# Drawer module

Flyout drawers from macro directives, under the VocUI module
contract. A macro carrying `#vui:drawer` 
—
 or the legacy
`#plumber:drawer` from the addon this replaces 
—
 pops a secure
flyout of buttons, one per `#/command` line: spells (rank shown),
items, mounts, battle pets, profession spells, and plain macros by
name. The click wiring lives on the macro
—
s last line as
`/click VUID<n>`; the module rewrites it whenever the roster changes,
never while in combat.

The module lives where its options live: its row on the Action Bars
screen carries the enable toggle and a chevron to its own screen,
which holds the five rows (enable, close after clicks, single row, hide
unusable, update frequently), and `/vui drawer` refreshes and surveys
from the slash line. The macro frame grows a companion strip: drag an
item, spell, pet, mount, or macro onto the receptor to append its
drawer line, drag preview icons to reorder, control-click one to take
its icon.

## Deliberately not ported

Plumber packs several macros into one addon. VocUI takes the drawer
only: the mount summoner (`drive`), the housing teleport overrides,
and MacroToolkit support stay behind. Drawer options live in VocUI
settings, not in the editor; the editor keeps the preview strip and
the drag-to-add receptor. Chrome is Blizzard
—
s own (action-bar
atlases, tooltip backdrop, count and cooldown widgets); no Plumber art
ships here. Handler names use the `VUID` prefix so both addons can
run side by side without claiming each other
—
s clicks.

## Contract notes

- State only under `VocUIDB.modules.drawer`. Macros keep their bodies;
the module only appends and repairs the `/click` line.
- The descriptor names its section (`Action Bars`); the window lists
the module's row on that area's screen, so the window reads VocUI,
then Action Bars, then Drawer, then the chevron to its screen.
- Secure work happens out of combat only; combat defers to
`PLAYER_REGEN_ENABLED` with a tooltip note on the macro.
- Every Blizzard name the module reads has a ledger row; names with
no mirror row (`GetProfessionInfo`, `MacroFrame.SelectMacro`, the
secure handler templates) are presence-gated, pcall-guarded, and
pinned by headless shape tests.
