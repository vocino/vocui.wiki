# Integrations

The guest audit: every addon installed beside VocUI on the Forever
client, what public surface it offers, and what VocUI should read,
call, or deliberately leave alone. Audited 2026-12-13 against build
71346 (Interface 16001) by seven batch audits over the public surface
only (`.toc`, saved-variable keys, slash commands, exposed globals,
custom events, LibDataBroker feeds, minimap buttons, documented
APIs). Internals were not deep-read, and no other addon's files or
saved variables were modified.

The rules for every row (Principles #7): guests, not dependencies.
Optional detection only (the global exists and answers, checked at
call time, `pcall`-guarded), no vendoring, no new libraries, no
state outside `VocUIDB.modules.<id>`, and silence when a guest is
absent or broken. A name joins `core/Guests.lua` `KNOWN` only in the
same change as the module that reads it.

## Inventory

Every folder in the Forever client's `Interface/AddOns`, minus
VocUI itself and the `Blizzard_*` stock folders (none installed).
`%SystemDrive%` is a stray folder with no `.toc`, not an addon, and
is listed only so the count is honest.

| Addon | Version | Job in one line |
| --- | --- | --- |
| !BugGrabber | v12.1.4 | Grabs bugs for the bug sack (error capture) |
| !KalielsTracker | 8.13.0 | WoW Forever objective tracker replacing Blizzard's |
| +Wowhead_Looter | 16001 | Gathers data for Wowhead while you play |
| Auctionator | 359 | Lightweight buy, sell, and manage-auctions addon |
| AzerothWaypoint | 5.2.2 | Unified navigation and travel routing powered by TomTom |
| Baganator | 874 | Bag, bank, guild-bank, and warband replacement views |
| BugSack | v12.1.13 | Toss those bugs inna sack (BugGrabber display) |
| Collectionator | 89 | Finds and buys missing collectibles on top of Auctionator |
| CooldownManagerCentered | 6.1.0 | Cooldown Manager tweaks and styling |
| ForeverFishing | 0.9.330 | Smart fishing, gear, lures, stats, and a curated journal |
| ForeverLootSparkles | v2.2.0 | Always shows the sparkle effect on lootable quest items |
| Journalator | 173 | Data storage and recording (economy history) |
| Journalator_Display | (packager) | Journalator main view |
| Journalator_OptionsUI | (packager) | Journalator settings UI |
| Journalator_Statistics | (packager) | Journalator statistics and tooltips |
| LayerAnarchy | v0.2.7 | Swap layers through every layer network on WoW Forever |
| Leatrix_Maps | 1.60.42 | Map enhancements |
| Leatrix_Plus | 1.60.42 | Catch-all quality-of-life tweaks panel |
| LFGMessengerForever | 1.0.11 | One-click class-and-role whisper in the Group Finder |
| Pawn | 2.14.12 | Helps you compare items and find upgrades |
| RareScanner | 1.60.1.21 | Minimap scanner for rares, treasures, and events |
| Syndicator | 295 | Baganator's data backend: cached bags, bank, mail, currencies |
| Tabard | 1.2.19 | Dated guild record: joins, levels, alts, raids, export |
| TomTom | v4.5.0-release | Portable navigation assistant: waypoints and crazy arrow |
| Wowhead_CharacterExport | 16001 | Exports character data for Wowhead planners (needs the Looter) |
| ZygorGuidesViewerForever | 1.6 | Free multi-purpose leveling guide viewer, Forever edition |

## Ranked opportunities

Ranked by value over effort. Every idea is presence-gated and
degrades gracefully unless the row says it needs the addon.

| # | Guest idea into VocUI surface | Value | Effort | Risk | Verdict |
| --- | --- | --- | --- | --- | --- |
| 0 | Syndicator cache into Drawer, Consumables, Ammo, Crafting (`core/Inventory.lua`) | high | sunk | low | shipped already, keep |
| 1 | !KalielsTracker `KTF` frame fallback in the Conceal objective row | high | S-M | med | shipped in this pass |
| 2 | Auctionator documented v1 prices into Crafting hover and Drawer tooltips | high | S-M | med | shipped in this pass |
| 3 | Syndicator `GetInventoryInfoByItemID` alt and bank counts on tooltips | med | S-M | low-med | later, probe the return shape live first |
| 4 | BugGrabber and BugSack guest status, `BugSack:OpenSack()` diagnostics | med | S | low | later, cheap beside a guests change |
| 5 | `LayerAnarchy_Swap()` Drawer entry, presence-gated | med | S | low-med | later |
| 6 | RareScanner `RS_MACRO` presence read in Drawer, never create or edit it | med | S | med | later |
| 7 | ForeverFishing de-confliction: Drawer keeps its cast macro, Conceal skips while fishing | med | M | med | later |
| 8 | Collectionator known and purchased recipes suppress false Crafting [+N] | high | M | med-high | later, probe the item-to-spell map first |
| 9 | Baganator `RegisterCornerWidget` consumable and ammo badge | med | M | med | later, needs the addon and user enablement |
| 10 | Journalator Statistics mean-bought line in Crafting and Ammo | med | S-M | med-high | later, gate on a non-nil `pcall` result only |
| 11 | Syndicator `CallbackRegistry` Ready and BagCacheUpdate refresh | med | S | low | later, keep the Blizzard fallback events |
| 12 | LFGMessengerForever `/lfgmsg send` Drawer entry via slash presence | low-med | S | low | later |
| 13 | TomTom documented waypoint API, when a module ever needs coordinates | low now | M | med | defer until a module needs it |
| 14 | Zygor presence and options row, Conceal guide-visibility awareness | low | S-M | low-med | guest list only for now |
| 15 | Pawn upgrade globals for a future gear ranking | low today | M | med | defer, never reimplement its scoring |
| 16 | Leatrix_Plus `EnhanceXPBar` de-confliction hint from one saved key | med-low | S | low | optional later |
| 17 | ForeverFishing session snapshot in XP | low | S-M | low | skip unless XP gains a fishing line |
| 18 | AzerothWaypoint, RareScanner, Leatrix_Maps, CooldownManagerCentered, Tabard, Zygor presence only | low | S | low | no code until a reader exists |
| 19 | KalielsTracker `SetShown` instead of `KTF` opacity | med | S | med-high | rejected, its visibility subsystem would fight Conceal |
| 20 | Wowhead Looter and CharacterExport data reads | low | S-L | high | no integration, opaque upload blobs |
| 21 | CooldownManagerCentered tracker, ForeverFishing lure saved data, TabardDB, Pawn code | low | M-L | high | rejected, private namespaces and saved shapes |
| 22 | ForeverLootSparkles, direct Journalator saved reads, Auctionator search and shopping writes, Syndicator delete and hide writes, fading BugSack's frame | none-low | S | med-high | rejected, writes and telemetry stay the guest's |

Guest candidates (what another addon already does better, so VocUI
never builds it): Syndicator owns offline bag search and counts;
Collectionator's cross-character recipe cache beats local known
detection for that one fact; Journalator owns all money history and
VocUI must never re-log sales; Baganator is the sole bag UI;
KalielsTracker's per-context visibility beats Conceal for the
objective slice alone; ForeverFishing's flyouts beat Drawer for
fishing; Pawn beats any item-level diff; TomTom and AzerothWaypoint
own navigation; Tabard owns the guild ledger; BugGrabber and
BugSack own error capture and display, which
[Debugging](Debugging) already assumes.

## The top five

**1. !KalielsTracker in Conceal (shipped).** Conceal's objective
row faded `ObjectiveTrackerFrame` and nothing else, so with
Kaliel's Tracker installed (it replaces the Blizzard tracker with
its `KTF` frame) a shipped VocUI setting silently did nothing. The
fix prefers the guest frame by opacity through the existing Scan
engine, presence-gated on the `KalielsTracker` global, and never
calls its `SetShown` or deprecated toggle APIs, which its own
per-context visibility subsystem re-applies and would fight. When
the guest is absent the Blizzard frame fades exactly as before,
and turning Conceal off restores alpha 1 through the same path.

**2. Auctionator prices in Crafting and Drawer (shipped).**
`Auctionator.API.v1.GetAuctionPriceByItemID` and
`GetAuctionPriceByItemLink` are the audit's only README-stable,
documented price contract: copper, or nil until the auction house
has been scanned. VocUI has no price database, so an
`AH: 2s 50c each (Auctionator)` line under a Crafting buy row and
the same line on a Drawer item tooltip add gold value VocUI cannot
compute itself. Every call carries the literal caller id `VocUI`
inside a `pcall`; absent, unscanned, or broken guests add nothing
and both surfaces stay byte-identical to before. Write APIs
(search, shopping lists) stay out.

**3. Syndicator offline counts (later).** `core/Inventory.lua`
already proved the Syndicator guest pattern live, and
`GetInventoryInfoByItemID` can answer alt, bank, and guild-bank
counts that a bag scan cannot. It ranks third only because the
tooltip-info return shape was not opened in the audit and must be
probed live before coding; reading `SYNDICATOR_DATA` directly is
forbidden, the API is the contract.

**4. BugGrabber and BugSack diagnostics (later).** VocUI's debug
loop already assumes this pair, yet `KNOWN` listed neither, so
`/vui guests` could not say whether captured errors are being
shown. Adding both names plus a `pcall`-gated `BugSack:OpenSack()`
action on `_G.BugSack.healthCheck` costs no state and no writes;
registering VocUI as an `X-BugGrabber-Display` would duplicate
BugSack's whole job and is rejected.

**5. LayerAnarchy in Drawer (later).** `LayerAnarchy_Swap()` is a
plain binding-facing global, so one presence-gated flyout entry
gives a one-click layer hop that fits Drawer's macro pattern, with
the entry simply absent when the addon is not loaded. It ranks
fifth because it serves one hopping habit rather than fixing a
broken setting (row 1) or adding a broadly useful fact (rows 2
and 3), and no layer protocol or saved data is ever read.

## What shipped in this pass

Two integrations, both extending existing modules (no new module,
no new toggle, no new state):

- **Conceal objective tracker, guest frame.** The objective element
  in `modules/conceal/Conceal.lua` gains `guestName = "KTF"`,
  `guestGlobal = "KalielsTracker"`, and
  `guestAddon = "!KalielsTracker"`. `modules/conceal/Scan.lua`
  `resolveFrame` prefers the guest frame when the guest global
  exists, marks `!KalielsTracker` used, and falls back to
  `ObjectiveTrackerFrame` otherwise. Opacity only; the guest's
  show and hide APIs are never called. Re-resolution already runs
  on `ADDON_LOADED` and `PLAYER_ENTERING_WORLD`, so a late-loading
  guest is picked up without any load-order requirement.
- **Auctionator guest prices.** `core/Inventory.lua` gains
  `AuctionPriceByItemID`, `AuctionPriceByItemLink`, and the shared
  `PriceLine` copper formatter (Principles #11, one implementation
  for every price surface). `modules/crafting/Scan.lua` `tipFor`
  appends `AH: <price> each (Auctionator)` under each buy line only
  when a price answers, and `modules/drawer/Scan.lua`
  `auctionLine` adds the muted equivalent on item tooltips.
  `core/Guests.lua` `KNOWN` gains both new guests in the same
  change, per its own rule.

No new Blizzard API names were introduced: both integrations read
guest globals and the already-ledgered `C_AddOns.IsAddOnLoaded`
([API-Ledger](API-Ledger)), so no ledger row was needed; the guest
verdicts themselves live in this page. `Auctionator` joins
`.luacheckrc` and `.wowluarc.json` as a read-only guest global
beside `Syndicator`. The toc gains no `OptionalDeps`: detection
is lazy at call time, so load order stays irrelevant.

Craft review (from [Craft](Craft), decided and logged here): the
price line is secondary context under the answer, so it sits below
the buy line it prices, never above it; it reuses the tooltip's
existing muted literal instead of a new palette token, because
Craft allows data colours a module owns and forbids hex at call
sites, which neither surface writes. No sound, no chat line, and
no settings row were added: a guest price is hover detail, and
hover detail stays quiet.

Unverified in game (static audit only): whether Kaliel's Tracker
hides `KTF` outright in some contexts (which would make the fade
moot but harmless), and that Auctionator's v1 API loads on the
Forever flavour (every failure path is nil-silent, so shipping is
safe without the probe). Both probes belong to the next in-game
session, beside the Syndicator live checks.
