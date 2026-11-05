# Bars module

Action-bar and cooldown-manager customization, under the module
contract. First job: the cooldown viewer's buff bars grow from the
center instead of the native left-to-right fill. One module, one job,
one settings page under VocUI, `/vui bars` subcommands.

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
- Action-bar customization lives here next, under the same descriptor,
  when the player asks for it.
