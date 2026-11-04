# XP module

The XP module: the leveling readout on its own bar. One module,
one job, one settings page under VocUI, `/vui xp` subcommands.

## Scope

The bar carries XP per hour and time to level, with rested reach
and ready-to-turn-in quest XP overlaid, refreshed every second. At
max level the same bar follows reputation instead, with Rep/hr.

While leveling, the bar's tooltip carries a bonuses section. The
module keeps a registry of Forever effects that change XP gain,
every entry verified against Forever sources before it is added.
Active effects show with time left; missing effects show dimmed in
the same list, and when the food granting a missing bonus is in the
player's bags, the line says so. At max level the section does not
appear.

What is not in it:

- War Mode, Mentored, and the event buffs are unconfirmed on
  Forever: a lit one shows on the bar, but none is ever suggested
  to the player, and none has a registry entry.
- Detection stays presence-gated throughout: a missing API means a
  missing overlay, never an error.

Defaults: the bar replaces the default XP bar (`hideDefault`), sits
unlocked at the bottom of the screen until the player moves it, and
announces itself once. Pause is session-only and lives outside the
defaults table on purpose. State only under `VocUIDB.modules.xp`.

## Guests

The bar itself needs none: it reads the player's own XP, rested,
quest, and reputation state from the game. The tooltip's in-bags
hint reads bag contents through the core's shared inventory
service (Syndicator when present, the core's own walk otherwise);
without it, the hint simply does not appear and the bonuses
section still works.

## Decisions kept

- One bar, two modes: leveling until max level, reputation after,
  with no settings visit required at the transition.
- The anchor is validated against the client's real points on load;
  a hand-edited anchor the client cannot use falls back to the
  default instead of erroring on every login.
