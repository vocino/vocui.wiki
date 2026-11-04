# XP module

The Forever build of the VocXP job, rebuilt under the module
contract: the leveling readout on its own bar. One module, one job,
one settings page under VocUI, `/vui xp` subcommands.

## Forever-only subset

The bar carries XP per hour and time to level, with rested reach
and ready-to-turn-in quest XP overlaid, refreshed every second. At
max level the same bar follows reputation instead, with Rep/hr.
What did not cross over:

- The Regalia set is retail-only and does not exist here, so it has
  no line and no option.
- War Mode, Mentored, and the event buffs are unconfirmed on
  Forever: a lit one shows on the bar, but none is ever suggested
  to the player.
- Detection stays presence-gated throughout: a missing API means a
  missing overlay, never an error.

Defaults: the bar replaces the default XP bar (`hideDefault`), sits
unlocked at the bottom of the screen until the player moves it, and
announces itself once. Pause is session-only and lives outside the
defaults table on purpose. State only under `VocUIDB.modules.xp`.

## Guests

None. The module reads the player's own XP, rested, quest, and
reputation state from the game and needs no other addon's data.

## Decisions kept

- One bar, two modes: leveling until max level, reputation after,
  with no settings visit required at the transition.
- The anchor is validated against the client's real points on load;
  a hand-edited anchor the client cannot use falls back to the
  default instead of erroring on every login.
