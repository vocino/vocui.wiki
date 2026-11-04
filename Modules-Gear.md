# Gear module

The gear module: equips bag upgrades out of combat. One module,
one job, one settings page under VocUI, `/vui gear` subcommands.

## Scope

Item level decides. Forever has no stat weights to configure, so
there is no weight path, no scale or margin options, and no vault
helper in this module at all. What it does:

- Item-level verdicts with usability gates (class armor with the
  pre-40 leveling rule, Forever ranged slot 18, heirloom-unique-set
  protection, weapon kind and handedness rules).
- One equip per scan, combat/death/pet-battle guards, loop and settle
  guards, rival stand-down (Outfitter, ItemRack).
- Ten Forever-relevant options (no `minUpgradePct`, no `scale`, no
  `includeIlvl`); state only under `VocUIDB.modules.gear`.

## Guests (presence-gated, never required)

- **Syndicator** (Baganator's backend): the scan reads bag links from
  Syndicator's settled current-character cache instead of re-walking
  bags; pending or absent Syndicator falls back to `C_Container`.
  Verified against installed Syndicator 289 (see
  [API-Ledger](API-Ledger)); `## OptionalDeps` keeps load order.
- **Auctionator**: `/vui gear why` lines carry the value
  (`(auction 12g 34s 56c)`, else vendor), from the stable v1 API with
  vendor fallback. Queries only; VocUI never posts or shops.

## Decisions kept

- Loot is never touched: upgrades equip from bags already won.
- Audit mode announces instead of equipping; a loop guard pauses
  auto-equip rather than fighting.
- Display math follows the client's own readout (floor of max of
  minimum and average item level), so the sheet agrees with itself.
