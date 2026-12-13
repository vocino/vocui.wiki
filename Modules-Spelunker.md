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
slash report, and the list repaints through Blizzard's own
`LFDQueueFrame_Update`. Finishing a dungeon therefore marks it
on the next open with no reload. There is no polling and no
OnUpdate driver.

The row hook is `LFGDungeonListButton_SetDungeon`
(`Blizzard_GroupFinder/Shared/LFGFrame.lua:1483`), the setter
both LFD lists paint through. It is not protected, the hook
never calls the queue or selection path, and header rows
(negative dungeon ids) are skipped.

## The name bridge

LFG names and criteria names agree on only 10 of 17 criteria.
`Data.lua` spells out every difference, and the suite pins each
one: `Zul'Farak` for `Zul'Farrak`, `Sunken Temple` for
`The Temple of Atal'Hakkar`, and the three `Dire Maul - X`
hyphen forms for their colon criteria.

One taste call, decided from the data: Forever has a single
`Stratholme` LFG row for both `Stratholme: Live` and
`Stratholme: Dead`, and the `(Main Gate)` / `(Service Gate)`
spellings exist in neither Forever table, so the row earns its
check only when both wings are done. Anything weaker would mark
unfinished work as finished.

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
