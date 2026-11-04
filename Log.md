# Log

Append-only record of wiki operations. Newest at the bottom. Prefix
every entry `## [date] op | title`: `ingest` for new sources or
verdicts, `page` for new or moved pages, `fix` for corrections,
`lint` for health-check passes.

## [2026-11-03] page | wiki created from repo docs

Moved `CRAFT.md` and `docs/` (`coding`, `api`, `api-ledger`,
`debugging`) into this wiki as Craft, Coding, API-Verification,
API-Ledger, and Debugging; moved the 25 principles and module
contract from `README.md` into Principles; added Home (index),
Toolchain (gates), Modules-Gear (Forever-only subset, guests), and
this Log. The repo keeps `README.md` (identity, player, status),
`AGENTS.md` (agent entry point, points here), code, tests, and
checks; it consults this wiki for everything else.

## [2026-11-03] ingest | guest verdicts (Syndicator 289, Auctionator 341)

Recorded third-party guest verdicts in API-Ledger from the installed
Forever-client sources: `Syndicator.API` readiness/bag-cache calls
and `Auctionator.API.v1` price calls, both presence-gated and pcall-
guarded at every call site. `## OptionalDeps` keeps guest load order.

## [2026-11-03] ingest | StyLua gate

Installed StyLua 2.6.0 via cargo, added `.stylua.toml` (two-space,
CRLF), formatted the Lua tree, and added `stylua --check` as the
fourth gate, in CI, and in the documented gate lists.

## [2026-11-03] page | XP and Vendor module pages

Backfilled the module pages the XP and Vendor landings shipped
without: Modules-XP (the VocXP absorption, repo commit eac0da7) and
Modules-Vendor (the VocVendor absorption, repo commits d052e2b and
bcbf14d), written from the shipped code and the README status.
Home's index links both. Every landed module now has its page.

## [2026-11-03] page | Principle 11: shared needs promote to core

At the player's direction, principle 11 and the module contract's
Neighbors bullet now state the promotion rule plainly: a need shared
by two modules becomes a core service with one implementation,
promoted on its second use; duplication survives only for the
trivial. The earlier "duplicated in the small" allowance is
superseded. The Vendor landing already worked this way (repo commit
bcbf14d moved combat, guest, bag-walk, and page reads into core);
the charter now says what the code did. AGENTS.md carries the same
rule in its contract short form and its Adding-a-module steps.

## [2026-11-04] page | VocUI described as self-contained

At the player's direction, the family framing is removed across the
wiki and the repo. Principles: the absorption and graduation paths
are deleted and replaced by a Self-contained section (modules are
native to VocUI, designed here, and stay here; other addons are
runtime guests at most, never lineage); principle 16 now states
VocUI's own look and feel; principles 4, 7, and 23 and the contract's
worked example no longer reference a family. README, AGENTS.md, the
three module pages, Craft, Coding, and the module code comments now
describe every module by its job alone. While in Modules-XP, its
bonuses section and guest read were documented, which the XP
extension landing had missed.

## [2026-11-04] docs | Elements: the native element catalog

New page, Elements, extracted from the Forever client source at
build 1.60.1 (70755): the game's font objects listed by role (title,
heading, body, subtext, caption, tooltip, numbers), each with its
typeface, size, and color; the named font colors and the item
quality colors; and the frame templates VocUI surfaces are built
from (panels, buttons, tabs, checkboxes, dropdowns, tooltip
nine-slice layouts). The intent is a pick list: a design or a spec
names an element from this page and the name is the implementation,
so designed UI lands in code with the game's own text and chrome
rather than an approximation. Home links it; Craft's type levels
map onto its table.
