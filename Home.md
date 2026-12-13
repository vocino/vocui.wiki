# VocUI wiki

The running record for the VocUI addon: charter, craft, mechanics,
API discipline, and module decisions. This wiki is maintained by the
agent working the repo, following the repo `AGENTS.md` wiki section;
the human curates. When this wiki and the code disagree, the code is
wrong until the wiki says otherwise (Principles, How this document evolves).

## Index

- [Principles](Principles) — the charter: the 25 numbered principles,
  the module contract, absorption and graduation, repository layout.
- [Craft](Craft) — the look and feel: palette, type, panels, sounds,
  hover, chat voice, tooltips, anti-patterns. Read before any UI work.
- [Coding](Coding) — how Lua is written here: file shape, naming,
  slash grammar, settings mechanics, module skeleton.
- [API-Verification](API-Verification) — the API procedure: sources of
  truth, the bump pass, the verification loop. Run before any API use.
- [API-Ledger](API-Ledger) — the verdict record: every Blizzard name
  relied on, with its Forever-branch verdict.
- [Integrations](Integrations) — the guest audit: every addon beside VocUI, its public surface, and the ranked reads VocUI takes or refuses.
- [Debugging](Debugging) — the BugGrabber/BugSack loop for Lua errors.
- [Toolchain](Toolchain) — the gates: tests, luacheck, wowlua_ls,
  StyLua, checks, CI, build currency.
- [Modules-Drawer](Modules-Drawer) — the drawer module: flyout
  drawers from macro directives, one Drawers toggle on the Action Bars page.
- [Modules-Consumables](Modules-Consumables) — the consumables
  module: five best-item macros, one Auto Consumables toggle on the
  Action Bars page.
- [Modules-Ammo](Modules-Ammo) — the ammo module: hands-free refills
  on a Hunter, one Auto Ammo toggle on the Gear page.
- [Modules-XP](Modules-XP) — the experience module: rolling XP/hr
  on a native bar, reputation at max level, one XP Bar toggle on the
  Leveling page.
- [Modules-Crafting](Modules-Crafting) — the crafting module:
  vendor-fillable recipe counts, one Vendor Craft Counts toggle on
  the Crafting page.
- [Modules-Spelunker](Modules-Spelunker) — the spelunker module:
  completed Master Spelunker dungeons checked in the Looking For
  Group list, one Spelunker dungeon marks toggle on the
  Group Finder page.
- [Modules-Conceal](Modules-Conceal) — the conceal module:
  default UI fades out of combat with no target, per-element
  rows under the master toggle on the Conceal page.
- [Modules-Gear](Modules-Gear) — retired 2026-12-07, design record only.
- [Modules-Vendor](Modules-Vendor) — retired 2026-12-07, design record only.
- [Modules-Bars](Modules-Bars) — retired 2026-12-07, design record only.
- [Modules-Map](Modules-Map) — retired 2026-12-07, design record only.
- [Modules-Chat](Modules-Chat) — the graduated chat module: the
  outgoing dialect filter now lives in VocSpeak; this page keeps the
  design record.
- [Log](Log) — chronological record of wiki operations (append-only,
  newest at the bottom).

## Raw sources (read-only, never edited here)

- The repo itself (`D:\Code\vocui`): code is the truth for behavior.
- Blizzard's UI source mirror, `forever` branch
  (`.reference/wow-ui-source` in the repo): the truth for API facts.
- Installed addons under the Forever client (`Syndicator 295`,
  `Baganator 872`, `Journalator`, `Plumber 1.9.7`): the truth for guest and replaced-feature API shapes.
- The live Forever client: the truth for in-game behavior.
- The wow-addon-api-mcp `FOREVER.md` notes and the GitHub wiki pages
  they cite: leads to confirm, never sources.
