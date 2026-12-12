# Conceal module

Default UI fades back while out of combat with no target, and
returns at once on combat, on a target, or on the mouse resting
over the faded element. Only opacity changes: positions, sizes,
and Edit Mode layouts are never touched, and while Edit Mode is
active every fadeable element sits at full opacity. Two elements
hide outright instead of fading, because opacity is the wrong
tool for them: the minimap at 0% (parts of it ignore opacity, and
a hidden frame can never receive hover, so combat or a target
revives it, never the mouse; it now fades to 0 over the fade-out
time first and hides only when that fade lands, instantly when
fade-out is 0 or the opacity slider just moved, and a show
decision mid-fade cancels the pending hide),
and the player cast bar whenever its checkbox is on, which turns
the cast bar off entirely and ignores the fade rules.

## The settled reading

Conceal is the one module whose job is per-element choice, so it
is the one module with rows beneath its master toggle (Craft,
"Settings panels", and Coding, "Settings mechanics", now say
so): element checkboxes with hide-in-combat children, the faded
opacity slider, fade-in and fade-out time sliders, and the
action target mode checkbox. The core still builds every row
through its one page builder; the descriptor extension is a
`rows()` function the toggle builder appends after the enabled
checkbox, and the enabled row gates the rest. Behavior stays
baked in as defaults: every element starts enabled except the
cast bar, hide-in-combat starts off everywhere, faded opacity
35%, both fades half a second.

The decision order is pure logic in `modules/conceal/Logic.lua`:
master or element off means never touched; the cast bar rule
wins over everything; Edit Mode shows; hover shows, even
with hide-in-combat (except the minimap at 0%, which is hidden
and so can never be hovered); a spell flyout keeps action bars (pet and stance
bars included) shown; hide-in-combat holds through combat even with a
target, because a target in combat would otherwise undo it at
once; a target alone never shows in action target mode. Fades
animate on a temporary OnUpdate driver that removes itself when
every element lands. A 0.25-second `C_Timer` ticker (started only
while the module is on, cancelled when it turns off) re-reads
`IsMouseOver()` per element and the combat/target/flyout context
and re-applies only when something changed, so a missed hover
leave or a Blizzard-side re-show self-heals within a tick without
restarting running fades; the `HookScript` hover hooks stay as
the fast path. Moving the faded-opacity slider applies instantly
with no fade; every other row keeps fading. The cast bar also
re-hides on `UNIT_SPELLCAST_START` and
`UNIT_SPELLCAST_CHANNEL_START` for `player`, since starting a
cast re-shows it.

## Contract notes

- State only under `VocUIDB.modules.conceal`: flat scalars, one
  enable key and one hide-in-combat key per element, built from
  the element table in the descriptor file so defaults, rows,
  and logic can never disagree about an element.
- Frames resolve by their Forever names through `_G`, presence
  gated, and re-resolve on `ADDON_LOADED` and entering world, so
  load-on-demand frames (cooldown viewers, swing timers) join
  when they appear and absent frames are skipped, never errors.
  Action bars 1-8 map onto Forever's `MainActionBar` plus the
  `MultiBar` frames in the order `MultiBar1-4_IsVisible()` checks
  them (`MultiBarBottomLeft`, `MultiBarBottomRight`, `MultiBarRight`,
  `MultiBarLeft` for bars 2-5), which is Edit Mode's numbering.
  Saved-settings meaning change: `elBar2` through `elBar5` now
  fade different physical bars than the first mapping did, so a
  returning user's per-bar choices follow the Edit Mode numbers.
  The experience row resolves the status tracking manager's
  container.
- Turning the module or an element off restores alpha 1 and
  shows again only what Conceal itself hid, so a later restore
  never resurrects a frame Blizzard hid for its own reasons.
- Hover hooks are additive (`HookScript` only, never replacing
  Blizzard handlers) and attach once per frame, with the polled
  `IsMouseOver()` pass above as the self-heal; the flyout rule
  reads `SpellFlyout:IsShown()` at evaluation time and on
  `SPELL_FLYOUT_UPDATE`, since no flyout open event exists.
- Known limits, by design: the pet frame parents to the player
  frame in Forever, so fading both compounds; Blizzard's own
  action-bar fade states can still move a bar underneath
  Conceal, and the next event or poll tick re-applies; the experience row
  fades the same native container the XP module may hide
  outright, which composes harmlessly (a hidden frame at any
  alpha stays hidden).
