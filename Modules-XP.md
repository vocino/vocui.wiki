# XP module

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

## Contract notes

- State only under `VocUIDB.modules.xp`. Trackers, baselines, and the
  mode are session-only; only the tracked faction ID persists, so a
  reload restores it. Pause is session-only on purpose.
- The toggle fully enables or disables the module: events register
  and unregister with it. At cap with reputation tracking off, the
  module goes dormant: hidden bar, native bar back, nothing running.
- Chat announcements (bursts, rivals, first-seen notes) honor a new
  `announce` toggle; confirmations always print.
- Six checkbox rows, no dropdowns: show, announce, hide the default
  bar, reputation at max level, follow latest gains, lock. Pause and
  reset stay slash-only: session actions, not state.
- Data colors the bar owns (`rest` blue, `quest` gold) live in the
  shared palette table, referenced by name.
