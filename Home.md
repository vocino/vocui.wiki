# VocUI wiki

The running record for the VocUI addon: charter, craft, mechanics,
API discipline, and module decisions. This wiki is maintained by the
agent working the repo, following the repo `AGENTS.md` wiki section;
the human curates. When this wiki and the code disagree, the code is
wrong until the wiki says otherwise (Principles #25).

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
- [Debugging](Debugging) — the BugGrabber/BugSack loop for Lua errors.
- [Toolchain](Toolchain) — the gates: tests, luacheck, wowlua_ls,
  StyLua, checks, CI, build currency.
- [Modules-Gear](Modules-Gear) — the gear module: the Forever-only
  subset of VocGear and its guest integrations.
- [Modules-XP](Modules-XP) — the xp module: the Forever-only subset
  of VocXP, rebuilt as rate math, rep math, and a native bar.
- [Modules-Vendor](Modules-Vendor) — the vendor module: the Forever
  half of VocVendor, rebuilt as junk sale, repair flow, and tooltip
  line under the contract.
- [Modules-Bars](Modules-Bars) — the bars module: action-bar and
  cooldown-manager customization, center-growing cooldown buff bars
  plus consumable macros that track the best in bags.
- [Modules-Map](Modules-Map) — the map module: one blue minimap
  button for the regular actions, left-click settings, right-click
  macro refresh.
- [Modules-Chat](Modules-Chat) — the graduated chat module: the
  outgoing dialect filter now lives in VocSpeak; this page keeps the
  design record.
- [Log](Log) — chronological record of wiki operations (append-only,
  newest at the bottom).

## Raw sources (read-only, never edited here)

- The repo itself (`D:\Code\vocui`): code is the truth for behavior.
- Blizzard's UI source mirror, `forever` branch
  (`.reference/wow-ui-source` in the repo): the truth for API facts.
- Installed addons under the Forever client (`Syndicator 289`,
  `Auctionator 341`): the truth for guest API shapes.
- The live Forever client: the truth for in-game behavior.
- The wow-addon-api-mcp `FOREVER.md` notes and the GitHub wiki pages
  they cite: leads to confirm, never sources.
