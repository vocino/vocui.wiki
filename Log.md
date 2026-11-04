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

## [2026-11-03] page | Modules-Vendor

Absorbed the VocVendor merchant job as the vendor module under the
contract: quality-0 scan with a Syndicator-first read, Blizzard's own
bulk sale with a money-delta total, guild-first repairs, audit mode,
and a deduped Vendor tooltip line. Old gear, disenchanting, and the
button hook stayed behind. Ledger rows for the new names in the same
pass; no TooltipDataProcessor exists on Forever, so the classic
setter hooks are the whole tooltip design.

## [2026-11-03] page | Modules-XP

Absorbed the VocXP job as the xp module under the contract: trailing
rate and forecast math, rested and quest overlays, native-geometry bar,
reputation at max level. Forever-only subset: no Regalia (retail-only
set), no flavor detection, only Rested ever suggested. Verdicts for the
new names land in API-Ledger in the same pass.

## [2026-11-03] ingest | StyLua gate

Installed StyLua 2.6.0 via cargo, added `.stylua.toml` (two-space,
CRLF), formatted the Lua tree, and added `stylua --check` as the
fourth gate, in CI, and in the documented gate lists.

## [2026-11-04] fix | shared systems stay in core

Gear, xp, and vendor each rebuilt the same four reads until they
were extracted to `core/` (`Combat.lua`, `Guests.lua`,
`Inventory.lua`, and `Settings.lua BuildModulePage`) and all three
modules migrated to them. Recorded the extract-on-second-
use rule in the module contract and the core inventory, and fixed
the settings-service name in Coding. No behavior changed and no new
Blizzard names were introduced, so no ledger rows; the suite stayed
at 289 passed throughout the migration.
