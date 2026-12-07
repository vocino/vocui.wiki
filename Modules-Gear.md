# Gear module

Retired 2026-12-07: this module left with the scaffold strip (repo
673879a removes bars, chat, gear, map, vendor and xp back to the
eight-file core). The page below keeps the design record; the live
code is gone and its ledger rows are removed.

The Forever build of the VocGear job, rebuilt under the module
contract: equips bag upgrades out of combat. One module, one job, one
settings page under VocUI, `/vui gear` subcommands.

## Forever-only subset

Item level decides; Pawn has no Forever build, so the Pawn path, its
scale and margin options, and the Great Vault helper do not exist in
this module at all. What did cross over:

- Item-level verdicts with usability gates (class armor with the
  pre-40 leveling rule, ranged slot 18 shared by ranged, thrown, and
  relics (relic per its class, thrown warrior/rogue only), bags,
  quivers, and ammo refused outright, heirloom-unique-set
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
- **Baganator**: Gear registers its upgrade verdict as Baganator's
  upgrade plugin, so the bag badges match what the next scan would
  equip; display only, through `guests.WhenLoaded`, silent without it.
  Verified against installed Baganator 839 (see
  [API-Ledger](API-Ledger)).

## Decisions kept

- Loot is never touched: upgrades equip from bags already won.
- A worn fishing pole is never displaced: swapping a real weapon over
  the rod mid-trip breaks fishing, and no item level justifies it.
  The scan says it is keeping the pole, once per look, the heirloom
  way.
- Audit mode announces instead of equipping; a loop guard pauses
  auto-equip rather than fighting.
- Display math follows the client's own readout (floor of max of
  minimum and average item level), so the sheet agrees with itself.
