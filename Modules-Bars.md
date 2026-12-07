# Bars module

Retired 2026-12-07: this module left with the scaffold strip (repo
673879a removes bars, chat, gear, map, vendor and xp back to the
eight-file core). The page below keeps the design record; the live
code is gone and its ledger rows are removed.

Action-bar and cooldown-manager customization, under the module
contract. Two jobs: the cooldown viewer's buff bars grow from the
center and its icon strips center on their anchor instead of the
native corner-anchored layouts, and four consumable macros track
the best usable food, drink, health potion, and mana potion in
bags. One module, one settings page under VocUI,
`/vui bars` subcommands.

## How the center fill works

The native buff bar is a plain horizontal `StatusBar` whose texture
spans the whole frame
(`Blizzard_CooldownViewer/CooldownViewer.xml`,
`CooldownViewerBuffBarItemTemplate`), so the client always fills left
to right; there is no reverse-fill setting. The module installs one
secure post-hook on the buff-bar item's per-frame update
(`CooldownViewerBuffBarItemMixin.RefreshCooldownInfo`,
`Blizzard_CooldownViewer/CooldownViewer.lua`) and re-anchors that same
texture every update: centered with a width of the filled fraction for
center growth, pinned to the right edge for right growth, handed back
to the client (`SetAllPoints`) for left growth. No new frames, no new
textures, nothing to clean up. The pip rides the texture's right edge
by Blizzard's own anchor, so it marks the leading edge.

## How the icon strips center

The icon viewers (essential, utility, and tracked buffs) lay out a
corner-anchored grid that hugs its content
(`GridLayoutFrameMixin.Layout`, `ResizeLayoutMixin.Layout`), so a
strip grows out from the placed anchor as icons come and go. The
module hooks each viewer's `RefreshLayout`
(`EssentialCooldownViewerMixin`, `UtilityCooldownViewerMixin`,
`BuffIconCooldownViewerMixin`) and, after Blizzard lays out, shifts
the viewer back by half its content size along each growth axis, so
the icons stay centered on that anchor. No new frames, no new
textures: one anchor move per layout, recorded and compared by
value, so a drag in EditMode re-bases instead of fighting the
player. Disabling, or any growth but center, hands the viewer back
to the client on the next layout. A refused move (combat can refuse
an EditMode-managed frame) fails silent and retries on the next
layout.

## How the consumable macros work

Four character macros (`VUI Food`, `VUI Drink`, `VUI Health`,
`VUI Mana`) hold `#showtooltip` plus `/use` for the best usable item
in their category, retargeted whenever bags, level, or macro state
changes. The player drags each macro to the bar once; the slot never
moves, so placement and keybinds survive every retarget. Best means
highest usable required level, then item level, then name. Only the
potion and food-and-drink subclasses can match, so elixirs, flasks,
bandages, and scrolls never land in a macro, and an item matching
both halves of a split matches neither: a miscategorized macro is
worse than an unchanged one. An empty category keeps its last item
(dim but stay) and says so once per session; creating says which
macro to drag, retargets stay silent. Nothing acts in combat: a bag
change mid-fight pends for the regen event. The page carries two
action buttons under Actions: Refresh points the macros now, Survey
prints the fields behind every match, so the word table is tuned from
observed bags, never from memory. Both are core `button` rows
(Craft's control vocabulary), not slash-only: nothing the player
needs lives on the slash line alone.

## Decisions kept

- Growth reads live on every buff-bar update, so the dropdown applies
  without a reload and disabling restores the native fill through the
  same hook.
- Anything unknown stays native: a missing method, an unknown growth
  value, or a vertical bar with a non-center choice hands the texture
  back to the client instead of erroring.
- The hook installs once, whenever `Blizzard_CooldownViewer` loads
  (now when loaded, else on `ADDON_LOADED`). Acquire ordering never
  matters: the first update after the hook restyles every live item.
- Each icon viewer hooks once the same way; a viewer mixin that never
  resolves stays native, and the bar hook is unchanged.
- Growth `center` centers bars and icon strips; `left` and `right`
  keep the native direction for icons while bars keep their fill
  choices. Icon centering applies on the next layout, not mid-frame.
- Macros are character macros, never account macros: bags differ per
  character. The addon never deletes a macro; a disabled category
  simply leaves its macro alone.
- The macro body is only rewritten when the target changed, so the
  client fires no macro update on an unchanged look.
- `enabled` is the module master for both jobs; `consumables` and the
  four category rows gate the macros beneath it.
