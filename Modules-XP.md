# XP module

Retired 2026-12-07: this module left with the scaffold strip (repo
673879a removes bars, chat, gear, map, vendor and xp back to the
eight-file core). The page below keeps the design record; the live
code is gone and its ledger rows are removed.

The Forever build of the VocXP job, rebuilt under the module
contract: XP per hour and time to level on its own bar, with rested
reach and ready-to-turn-in quest XP overlaid, refreshed every second.
At max level the same bar follows reputation instead. One module, one
job, one settings page under VocUI, `/vui xp` subcommands.

## Forever-only subset

Only Forever behavior crossed over, the way the gear module left Pawn
and the Great Vault behind:

- No Regalia. The set is retail-only and does not exist on Forever, so
  it has no line and no code: no heirloom counting, no burn reduction.
- No flavor detection. The package is Forever-only, so there is no
  retail branch to detect; the client flavor is never read.
- Suggestions stay confirmed. War Mode, Mentored, and the event buffs
  are unconfirmed on Forever, so a lit one shows but none is ever
  suggested: the missing list holds only Rested. Detection stays
  presence-gated throughout (a lit flag is real anywhere); a missing
  API means a missing overlay, never an error.
- Rep mode keeps every kind the client reports (standard, Renown,
  Paragon, friendship) minus the rep-buff suggestions, unconfirmed
  there like the XP ones.

What did cross over:

- Trailing-ten-minute rate with a fifteen-minute forecast, same
  statuses (collecting, warming up, idle, ready, capped, untracked).
- Rested reach and banked quest XP stacked past progress, each ending
  in a hard edge, with the rested pip riding the reach.
- Native geometry read live every refresh (Camelot seats 1192x17 with
  20 divider ticks), the native cluster hidden while the bar shows.
- Burst summaries netted to one chat line, rival-bar warning, Edit
  Mode drag cooperation, drag-anywhere position memory.

## Bonuses registry

The tooltip's bonuses section answers one hover: what do I have, what
am I leaving on the table. The module keeps `xp.REGISTRY`, one entry
per effect that changes kill-XP gain on the Forever client. Each entry
names the effect, what it grants, and where it comes from, in the
player's terms, plus the aura that marks it live and how to spot its
granting item in the bags.

- One entry so far: Well Fed, the eat-triggered food aura, matched
  by name first: every food grants its own Well Fed spell, so one ID
  only ever covers one dish (aura 24870 stays as the locale-proof
  fallback since spell names are client-locale; Wowhead Era lead:
  classic spell 24870; kill-XP raise confirmed on Forever). Active
  lines show remaining time from `auraData.expirationTime` against
  `GetTime()`, the way Blizzard's own BuffFrame reads it on the
  forever branch.
- Missing lines name the source ("eat food") and flip to "food in
  bags" when any food sits in the player's bags. The bag read goes
  through the core's inventory service (guest cache first, core
  Blizzard walk second, the gear module's order); food is
  Consumable 0 / Food & Drink 5 from the forever branch's own
  ItemConstantsDocumentation. Without a bag source the section
  still works and the hint stays off.
- The section is leveling-only: at max level, where the bar follows
  reputation, it does not appear, and rep bonuses are out of scope.
  Rested reach and ready quest XP stay on the bar and out of the
  section; no bonus touches rested, because eating does not feed
  rested on Era-line data. In instances the aura scan goes blind,
  so the scan line replaces the list. An empty registry renders no
  section at all.

Left out, checked against Forever and Era-line sources: War Mode,
Mentored, and the Faire and Wickerman auras (unconfirmed on
Forever; spell 24705 is the stamina-regen Invocation on Era-line
data, not Grim Visage); Joyous Journeys (Era-excluded by Blizzard's
own notice); Sayge's Faire fortunes (damage and resistance, not XP);
Brewfest Enthusiast (Cata and later); eating feeding rested (Food
restores health, Well Fed adds stamina and spirit, rested accrues
in rest areas); camp objects touching XP (no camp-granted XP effect
found in Era-line data; most camp buffs are combat stats and stay
out by the Camp boundary).

## Contract notes

- State only under `VocUIDB.modules.xp`. Trackers, baselines, and the
  mode are session-only; only the tracked faction ID persists, so a
  reload restores it. Pause is session-only on purpose.
- The toggle fully enables or disables the module: events register
  and unregister with it. At cap with reputation tracking off, the
  module goes dormant: hidden bar, native bar back, nothing running.
- Chat announcements (bursts, rivals, first-seen notes) honor a new
  `announce` toggle; confirmations always print. Level-up guild posts
  were removed outright: any `SendChatMessage` from addon code trips
  the blocked-action guard, which no pcall can catch, so the module
  never sends chat.
- Six checkbox rows, no dropdowns: show, announce, hide
  the default bar, reputation at max level, follow latest gains, lock.
  Pause and reset stay slash-only: session actions, not state.
- Data colors the bar owns (`rest` blue, `quest` gold) live in the
  shared palette table, referenced by name.
