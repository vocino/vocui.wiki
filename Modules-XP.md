# XP module

Revived 2026-12-08: rebuilt from the standalone VocXP job under the
module contract (`modules/xp/`, descriptor first, state only under
`VocUIDB.modules.xp`). The design below is what shipped; the retired
2026-12-07 record underneath it described an earlier iteration and
no longer applies.

Rolling XP per hour and time to level on a Blizzard-native bar, with
rested reach and ready-to-turn-in quest XP overlaid, refreshed every
second. At max level the same bar follows reputation instead (rank
points in battlegrounds). One module, one job, one master toggle on
the Leveling page, `/vui xp` subcommands.

## Forever-only subset

Only Forever behavior crossed over:

- No retail aura entry, no flavor detection, no honor-level trio.
  The client flavor is never read; rank points come from the
  rank-points faction the sheet paints.
- Rank mode drops the old honor registry: battlegrounds pay rank
  points, and the aura scan is blind in instances anyway.

What crossed over:

- Trailing-ten-minute rate with a fifteen-minute forecast, same
  statuses (collecting, warming up, idle, ready, capped, untracked).
- Rested reach and banked quest XP stacked past progress, each ending
  in a hard edge, with the rested pip riding the reach.
- Native geometry read live every refresh, the native cluster hidden
  while the bar shows.
- Burst summaries netted to one chat line, rival-bar warning, Edit
  Mode drag cooperation, drag-anywhere position memory.
- Ding routing to party or guild chat, off by default: the local line
  prints on first sight, the routed copy waits for PLAYER_LEVEL_UP
  and for combat's end, and instance-only groups route to instance
  chat the way the edit box does.

## Bonuses registry

The tooltip's bonuses section answers one hover: what do I have, what
am I leaving on the table. The module keeps `xp.REGISTRY`, one entry
per effect that changes XP gain on the Forever client, aura names
matched first (every food grants its own Well Fed spell, so no ID
covers them all).

- Well Fed (+5% kill XP, cooked food) and Well-Rested (the Cozy
  Sleeping Bag buff, +1% per stack). Active lines show remaining time
  from `auraData.expirationTime` against `GetTime()`, the way
  Blizzard's own BuffFrame reads it on the forever branch.
- Missing lines name the source and flip to "food in bags" when any
  food sits in the player's bags (Consumable 0 / Food & Drink 5).
- Rep mode keeps its own +10% list (Faire pair, Wickerman pair,
  Spirit of Sharing). In instances the aura scan goes blind, so the
  scan line replaces the list.

## Pinned panel

Clicking the bar (a click, not a drag) pins the hover readout into
its own panel above the bar, with an `x` in the top-right to close
it. Clicking the bar again also closes it, moving the mouse away
does not, and the 1-second refresh repaints it so XP per hour stays
live. The panel wears native tooltip chrome: the
`TooltipBackdropTemplate` NineSlice, `TOOLTIP` strata,
`GameTooltipHeaderText` for its title and `GameTooltipText` for its
lines, the fonts and backdrop Blizzard's own tooltips render with
(API-Ledger). Dragging the panel moves it free of the bar, and the
refresh never re-anchors a moved panel; its place is session-only,
like the pin itself. While a drag is in progress the refresh leaves
the panel entirely alone: the engine owns its anchor mid-drag, and
re-anchoring there snapped edge-bound drags back to the old anchor. Nothing is saved, and hiding the bar, going
dormant, or turning the module off closes it. The hover tooltip is
unchanged and stays suppressed while the panel is open, so the two
never stack.

## Contract notes

- State only under `VocUIDB.modules.xp`. Trackers, baselines, and the
  mode are session-only; the tracked faction ID and the goal persist.
  Pause is session-only on purpose.
- The toggle fully enables or disables the module: events register
  and unregister with it. At cap with reputation tracking off, the
  module goes dormant: hidden bar, native bar back, nothing running.
- No settings rows: the toggle is the whole interface. Density,
  display, goal, announce, rep pin, and lock adjust on the slash
  line, baked to opinionated defaults.
- Data colors the bar owns (`rest` blue, `quest` gold) live in the
  core palette table, referenced by name.
- A standalone VocXP profile migrates once: position and habits copy
  across on first init, then the old table is left alone. If the
  standalone addon is still installed, the rival warning names it:
  both bars show until one is turned off.
