# Spelunker module

Master Spelunker completion, read where the queue decision is
made. When the Looking For Group dungeon list paints a row, a
completed dungeon carries the Legacy Challenges check beside its
name; incomplete and uncovered dungeons keep Blizzard's row
exactly. Selecting and queueing are never touched: the hook only
reads the row setter's arguments and shows or hides its own
texture.

The check is the Legacy Challenges check itself, the
`worldquest-tracker-checkmark` atlas its cards use
(`Blizzard_LegacySystemTemplates.xml:123`), so the two windows
read as one system (Craft, stock first). It sits right of the
dungeon name on the pooled row, created once per recycled row and
only shown or hidden after that.

## How it stays true

Completion is read live from achievement 62033: the count from
`GetAchievementNumCriteria`, each criteria string and completed
flag from `GetAchievementCriteriaInfo`. Both are bare globals
Blizzard's own Forever Legacy code calls; the achievement name
and its criteria strings are client database data, so nothing
about them is trusted from a table. The read runs at init, on
`CRITERIA_UPDATE` and `ACHIEVEMENT_EARNED`, and before every
slash report, and the lists repaint through Blizzard's own
`LFGListingActivityView_UpdateActivities` and
`LFDQueueFrame_Update`. Finishing a dungeon therefore marks it
on the next open with no reload. There is no polling and no
OnUpdate driver.

The player's Looking For Group window is the Vanilla-style
listing view (`LFGListingFrame.ActivityView`), not the dungeon
queue list the first build hooked, so no mark could ever paint
there. The hooks now sit on both painters:
`LFGListingActivityView_InitActivityButton` for listing rows
(and its group-button sibling, hide-only, because both row
kinds share one pooled template) and
`LFGDungeonListButton_SetDungeon`
(`Blizzard_GroupFinder/Shared/LFGFrame.lua:1483`) for the queue
list. Neither is protected, the hooks never call the selection
or listing path, and header rows keep no mark. The first build's
wrong-window diagnosis is recorded in the Log (2026-12-13 fix).

## The name bridge

List names and criteria names agree on only 10 of 17 criteria.
`Data.lua` spells out every difference, and the suite pins each
one: `Zul'Farak` for `Zul'Farrak`, `Sunken Temple` for
`The Temple of Atal'Hakkar`, and the Dire Maul hyphen and
bracket forms for their colon criteria.

Stratholme is two rows in the listing window, each crediting
its own wing: `(Main Gate)` for `Stratholme: Live`,
`(Service Gate)` for `Stratholme: Dead` — the live client
spellings, confirmed on screen. The queue list's single
`Stratholme` row still waits for both wings, because anything
weaker would mark unfinished work as finished. The first
build keyed the listing rows from DB2 tables instead of the
live client and got both the window and these spellings
wrong; the running client is the database, and it wins.

Every other LFG dungeon is deliberately unmapped in `Data.lua`
with its reason (lower brackets, raids, and rows with no Master
criteria on this build), so a future criteria addition fails
the coverage test instead of silently showing no mark.

## Contract notes

- State only under `VocUIDB.modules.spelunker`: the toggle and
  nothing else. Completion is never persisted; it is re-read
  from the achievement every time.
- The toggle hangs on a new Group Finder page under VocUI, so
  the tree reads VocUI, then Group Finder, and stops. Off
  unregisters the criteria watch and repaints Blizzard's rows;
  the window is then exactly Blizzard's.
- `/vui spelunker` reports how many mapped dungeons remain
  incomplete, in chat voice; `/vui spelunker help` teaches the
  grammar. A typo teaches instead of acting.
- Known limit: 62033 and its criteria strings can only be
  confirmed in the live client (the running client is the
  database), and a duplicate achievement 64018 carries identical
  criteria in the DB2 data; the code keys on 62033 because the
  Legacy Challenges window links it, and credits only criteria
  strings that match the live read, so a wrong id would show no
  marks rather than wrong ones. The in-client probe
  (`/dump GetAchievementInfo(62033)`) is still owed.
