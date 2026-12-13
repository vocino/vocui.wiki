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

## [2026-11-04] fix | settings panel audit and standard

Audited the core settings service and all three module panels
against the new settings standard (now in [Craft](Craft),
"Settings panels"). Verified the native control vocabulary against
the `forever` branch at 1.60.1 (70755); build currency was CURRENT
at the start of the pass. Every row below keeps its key, meaning,
and default; only presentation changed.

Findings, option by option (today's control, the control the value
wants, verdict):

| Module | Option | Today | Wants | Verdict |
| --- | --- | --- | --- | --- |
| gear | enabled | checkbox | checkbox | conforming |
| gear | announce | checkbox | checkbox | conforming |
| gear | audit | checkbox | checkbox | conforming |
| gear | autoTwoSlot | checkbox | checkbox | conforming |
| gear | keepHeirlooms | checkbox | checkbox | conforming |
| gear | protectSets | checkbox | checkbox | conforming |
| gear | swapWeapons | checkbox | checkbox | conforming |
| gear | equipSound | dropdown | dropdown | conforming |
| gear | sessionIlvl | checkbox | checkbox | conforming |
| gear | sheetButton | checkbox | checkbox | conforming |
| xp | enabled | checkbox | checkbox | conforming |
| xp | announce | checkbox | checkbox | conforming |
| xp | hideDefault | checkbox | checkbox | conforming |
| xp | repMode | checkbox | checkbox | conforming |
| xp | followLatest | checkbox | checkbox | conforming |
| xp | locked | checkbox | checkbox | conforming |
| vendor | enabled | checkbox | checkbox | conforming |
| vendor | sellJunk | checkbox | checkbox | conforming |
| vendor | autoRepair | checkbox | checkbox | conforming |
| vendor | guildFunds | checkbox | checkbox | conforming |
| vendor | audit | checkbox | checkbox | conforming |
| vendor | tooltipPrice | checkbox | checkbox | conforming |

No checkbox stands in for a range or a choice: the only
range-or-choice values in the package (gear's equip sound) already
had the dropdown. The xp anchor (`point`, `x`, `y`) is position
set by dragging, not a range the player picks, so it stays off the
panel by design.

Service findings, fixed in the same pass: the service could render
only checkboxes and dropdowns, so a number row would have
registered type `number` then hit `CreateCheckbox`, whose
initializer asserts boolean. Added `slider` rows (`min`/`max`/`step`
through `Settings.CreateSliderOptions` and `Settings.CreateSlider`,
ledger rows added; no current option needs one, covered by a
headless test). Added `header` rows so pages declare section
labels as data. Moved the dropdown container builder into the core
(`settings.DropdownOptions` from declarative `choices` data);
gear's panel lost its private control code and its row declares
the choices. Unavailable modules got full live-looking pages whose
toggle wrote store into an uninitialized module; the core now
skips their pages, mirroring `Modules.InitAll` (charter #12).

Every page now leads with its toggle and job, groups its rows
under headers (gear: Announcements, Equipping, Feedback,
Character sheet; xp: Display, Reputation, Position; vendor: At the
merchant, Reporting), and carries a tooltip on every row (22 of
22). Vendor's bare "Enabled" label became "Sell and repair at
vendors", matching the sibling toggles. Disabled-module gating
(disable, never hide), live apply with no reload, one parent, and
stable page order were already conforming and stayed untouched.

Known compromise: free text. The native Settings interface offers
no edit-box factory on Forever (the inventoried factories are
checkbox, slider, dropdown, color swatch, and section headers), so
free-text options stay on the slash line per the existing rule,
with the panel saying so. The color swatch is inventoried but
unwrapped: no option wants one, and a future color option extends
the service the way the slider did.

Rules captured: the standard lives in [Craft](Craft); the row
mechanics in [Coding](Coding); the module contract
([Principles](Principles)) and the Adding-a-module procedure
(`AGENTS.md`) require new pages to conform from landing. Suite at
299 passed (289 before, 10 new) with `luacheck`, `wowlua_ls`,
`stylua`, and `checks/run-all.sh` green.

## [2026-11-04] page | XP bonuses registry

The XP bar's hover now answers what the player has and what they are
leaving on the table. `modules/xp/Bonuses.lua` keeps `xp.REGISTRY`,
one entry per Forever-verified kill-XP effect, and the tooltip gains
a Bonuses section: active lines in green with remaining time, missing
lines dimmed with the source and a food-in-bags hint. The registry
opens with Well Fed (aura 24870), the food buff that raises kill XP;
the bag read goes through the core inventory service and its guests,
the way gear reads bags, and food is Consumable 0 / Food & Drink 5
from the forever branch's own ItemConstantsDocumentation. The section
is leveling-only, never re-reports the bar's rested and quest reach,
and renders nothing when the registry holds nothing verified.

Checked and left out: War Mode, Mentored, and the Faire and
Wickerman retail auras (unconfirmed on Forever; 24705 is the
stamina-regen Invocation on Era-line data), Joyous Journeys
(Era-excluded by Blizzard), Sayge fortunes (combat stats),
Brewfest Enthusiast (Cata and later), eating feeding rested (no link
in Era-line data), and camp objects touching XP (none found; combat
camp buffs stay out by the Camp boundary). The rep side is untouched
(rep bonuses out of scope). Suite at 305 passed (14 new checks replace
8 retired) with `luacheck`, `stylua`, and `checks/run-all.sh` green;
`wowlua_ls` is not installed on this machine, so that gate awaits CI.
## [2026-11-04] page | Tag-driven releases

Versioning follows Principles #22 now that the machinery exists:
annotated `vMAJOR.MINOR.PATCH` tags ship the addon. New
`.github/workflows/release.yml` re-runs the five gates on every
version-tag push (Principles #20: nothing red ships) and then runs the
BigWigsMods packager, whose current `release.sh` was read to confirm
the token names (`CF_API_TOKEN`, `GH_API_TOKEN`) and the skip-empty
behavior. Targets are GitHub releases today plus CurseForge when its
one-time setup lands (project, `CF_API_TOKEN` secret, toc project
id); the packager skips CurseForge while the secret is empty, so early
tags stay green. Changelogs are the commit subjects since the previous
tag. `.pkgmeta` also ignores `checks/` and `tools/`, and `.gitignore`
takes `.release/` for local dry runs. Toolchain documents the release
order, the CurseForge setup, and the dry run. No tag cut: the first
`v0.1.0` (or `v1.0.0`) waits on explicit approval naming it.
## [2026-11-04] fix | Secret-guard the aura time read

The v0.1.0 release run failed its gates before shipping anything:
stylua wanted CRLF that Linux checkouts did not have (fixed by
pinning `*.lua` to CRLF in `.gitattributes`), then wowlua_ls
flagged two secret warnings in `modules/xp/Bonuses.lua`:
`AuraData.expirationTime` may arrive secret, and comparing or
subtracting it errors in addon code. The read now goes through
`canaccessvalue`, verified as a documented FrameScript function on
the forever branch, with its ledger row in this commit. The guard
shape matters: the analyzer only narrows the bare
`canaccessvalue and not canaccessvalue(expires)` form, so the
presence check rides along in the same condition instead of a
`type()` wrapper or a nested `if`. Three headless checks cover
secret, allowed, and absent guard; the suite holds at 308.
`checks/` also ignores `.release/`, so the documented packager dry
run no longer trips the tree-walking gates.
## [2026-11-04] page | v0.1.0 ships

The first release is out: `v0.1.0` on GitHub with
`VocUI-v0.1.0-forever.zip`, notes generated from the commit
subjects. Getting there fixed three real gaps the gates caught:
Linux checkouts landed LF against the Windows stylua config (fixed
by pinning `*.lua` to CRLF in `.gitattributes`), wowlua_ls flagged
secret-unsafe aura time math (fixed with a `canaccessvalue`
short-circuit guard and three headless checks), and the first two
release runs stayed green but uploaded nothing because
packager@v2 only reads the legacy `CF_API_KEY`/`GITHUB_OAUTH`
token names — the workflow now passes both generations from the
same secrets. The tag moved twice before anything published, so
no player ever saw a broken v0.1.0.
## [2026-11-04] ingest | build currency 70755 -> 70790

tools/check-build.sh reported the Forever branch moved from
1.60.1 (70755) to 1.60.1 (70790) with the interface unchanged at
16001. The inter-build diff touches only BattleNet whisper handling
(C_BattleNet.GetDefaultTitleWhisperTarget, chat edit-box
title-friend routing, unit-popup whisper gating), none of it read by
this package, and every API-Ledger row still resolves at the new
build, so the ledger header moves to (70790) with no code changes.
## [2026-11-04] ingest | Baganator guest verdicts (839)

The live load carries Baganator 839, whose bags the player actually
sees. Gear registers its upgrade verdict as Baganator's upgrade
plugin and Vendor registers its junk verdict as the junk plugin, so
the badges match what the modules themselves would do; both are
display-only and silent without Baganator, through the new shared
core guests.WhenLoaded waiter (now when loaded, else on
ADDON_LOADED, never an error). Chattynator, Platynator, and Zygor
need nothing: no shared slashes, globals, or compartment names, and
Zygor's only equip path is a popup-confirmed quest reward, not a
background rival. Ledger gains the two Baganator rows; the suite
holds at 335.

## [2026-11-05] fix | gear matches Zygor on relics, thrown, and never-gear

Zygor auto-equip (inventory monitor, popup with stat comparison, optional fully-automatic mode, spec stat weights, quest-reward advisor) held against VocUI gear (item level decides, auto by default, audit announces instead). The loop is on par or better where it matters to one player: one equip per scan, combat, death, and pet-battle guards, loop and settle guards, rival stand-down, Baganator badges, and value on /vui gear why. Deliberately different where the charter says so: no popup (principle 4), no stat weights (Pawn has no Forever build; equal-ilvl ties already stand). Three real gaps closed in modules/gear/Evaluate.lua: relics and thrown had no home slot and never equipped (they share the ranged slot 18; the Camelot PaperDollFrame paints the relic texture onto the RangedSlot button for relic classes), relic usability now gates per class (Libram 7 paladin, Idol 8 druid, Totem 9 shaman, Sigil 10 death knight, from ItemConstantsDocumentation on the forever branch), thrown gates to warrior and rogue like shields, and bags, quivers, and ammo refuse outright instead of churning the unsure path (/vui gear why no longer says waiting on item data for a bag). Nine headless checks cover the new verdicts; the suite holds at 344. Open, not built: a quest-reward advisor in Zygor style would need new quest-choice APIs and an advise-only design (principle 6: the choice is irreversible), so it stays a follow-up.

## [2026-11-05] page | xp guild-ding option

The xp module gains an opt-in guild chat post on level-up ("Ding <level>" to GUILD): a new `guildDing` checkbox, off by default, firing from PLAYER_LEVEL_UP through a presence-gated SendChatMessage (documented in ChatInfoDocumentation on the forever branch; ledger row added). Guildless, or no chat API, means silence, never an error. Seven checkbox rows now; headless checks cover off-by-default, the post, the guildless and no-API silences, and the UnitLevel fallback.

## [2026-11-05] page | bars module lands

The bars module houses action-bar and cooldown-manager customization, starting with cooldown buff bars that grow from the center instead of the native left-to-right fill: one secure post-hook on CooldownViewerBuffBarItemMixin.RefreshCooldownInfo re-anchors the bar texture every update (center, right, or native left), with a Center/Left/Right dropdown on its own page under VocUI and /vui bars subcommands. Anything unknown stays native; disabling restores the native fill through the same hook. Ledger gains the mixin row; headless checks cover the descriptor, the three growth anchors, the vertical centering, the disable restore, and the install-once load waiter. The suite holds at 373.

## [2026-11-06] fix | xp guild ding asks the client before sending

Leveling with the guild ding on could log ADDON_ACTION_BLOCKED against the addon: the send ran whenever combat was over, but combat is not the only state that refuses chat, and a refused send raises no Lua error, so the pcall reported success while the client logged the block. The module now asks `C_ChatInfo.InChatMessagingLockdown` (documented on the forever branch; ledger row added) before every send and treats a held line like a combat ding: stashed, flushed later, latest wins. The send itself goes through the documented `C_ChatInfo.SendChatMessage`; the bare global is Blizzard's deprecated shim over the same function, so it only runs when the namespace is missing, never as a retry that would book a second block. Headless checks cover the stash, the held flush, the namespace preference, and the missing-query fail-open; the suite holds at 377. Build currency is current: the mirror head, the toc interface, and the ledger build agree at 1.60.1 (70790).
## [2026-11-06] page | bars consumable macros

The bars module grows its planned second job: four character macros (VUI Food, VUI Drink, VUI Health, VUI Mana) retargeted at the best usable consumable in bags, so one drag onto the bar lasts. Best means highest usable required level, then item level, then name; only the potion and food-and-drink subclasses can match, and a split match on both halves matches neither. Empty keeps the last item and says so once; creates say which macro to drag; nothing acts in combat. A survey subcommand prints the fields behind every match so the word table tunes from observed bags. Ledger rows for the macro globals, the item spell call, the macro limits, and the consumable subclass enum in the same pass; headless checks cover matchers, ranking, create/retarget/empty/combat/slots, events, and slash; the suite holds at 407. Build currency is current: the mirror head, the toc interface, and the ledger build agree at 1.60.1 (70790).
## [2026-11-06] page | settings button rows for bars actions

Slash alone is not enough for the bars macros: the page gains Refresh and Survey buttons under Actions. Buttons become a core settings row kind, built through Blizzard's own CreateSettingsButtonInitializer (verified on the forever branch; ledger row added) so the control vocabulary stays in core exactly once, with Craft and Coding updated to name it. Presses report through the same change callback with the action; nothing is stored. Headless checks cover the factory args, the press routing, the toggle gating, and both bars actions; the suite holds at 413.
## [2026-11-06] page | vendor asks about surplus consumables

The vendor module gains its one asked-for exception to nothing-but-junk: food, drink, and potions worse than the best in bags are asked about first through Blizzard's own generic confirmation, never sold blind. The best verdicts move to a core consumables service (Principle 11) with bars migrated to it; the confirmed sale revalidates the open flag and every slot, counts only emptied slots behind the money delta, and declines stay quiet for the session. Ledger rows for the use-at-merchant call, the popup show, and the dialog table in the same pass; headless checks cover the scan, the ask, the sale, the guards, and the audit; the suite holds at 428. Build currency is current at 1.60.1 (70790).
## [2026-11-06] page | deterministic changelog posts on tagged releases

Each tag now ships one changelog in two places from one formatter: tools/changelog.sh reads the player-facing commits between the previous tag and this one (root commit when there is no previous tag), prints feat: under New and fix: under Fixed with subjects stripped of prefix, capitalized, unpunctuated, module-led in bold, truncated whole-bullet with a +N more line past one embed, and prints nothing when there is nothing player-facing. The release workflow writes that text into the GitHub notes and, when DISCORD_CHANGELOG_WEBHOOK is set, posts it as one gold ffd100 VocUI embed titled for the version and linked to the release; a missing secret or a failed post warns and never fails the release. No bot, no service, no schedule, no AI rewrite, same tags and packaging. Verified on synthetic history: quoted names and backslashes survive jq into JSON, first-tag ranges resolve, empty stays empty. Toolchain documents the secret and the format.
## [2026-11-07] fix | remove the xp level-up guild post

The opt-in `Ding` post to guild chat kept logging ADDON_ACTION_BLOCKED against the addon: combat and messaging-lockdown gating could not cover every state that refuses chat, and a refused send raises no Lua error, so no pcall could catch the block. Removed outright instead of gating further: the `guildDing` option, the send and stash helpers, and the `PLAYER_LEVEL_UP` registration are gone from `modules/xp/`; the settings page drops to six rows. `C_ChatInfo` and `SendChatMessage` leave `.luacheckrc` with them, and their three ledger rows go with the feature (`IsInGuild` stays: vendor repairs still read it). Headless checks pin the removal (no level-up event, no send helpers); the suite holds at 417.
## [2026-11-07] page | map minimap button lands

The map module puts one blue button on the minimap for the package's regular actions: left-click opens the VocUI settings, right-click runs the bars macro refresh, and the page carries a position slider plus Refresh and Survey buttons with /vui map subcommands. The button is Blizzard's own minimap ring with the stock gear tinted the palette's blue, gold on hover; position is one stored angle re-anchored live, with a screen-corner fallback and no drag math. Every press dispatches through the core slash line, so the module never calls bars directly. Ledger gains the Minimap row; headless checks cover the descriptor, the ring math, the clicks, the tooltip, the toggle, the fallback, and the panel; the suite holds at 447. Build currency is current: the mirror head, the toc interface, and the ledger build agree at 1.60.1 (70840).
## [2026-11-07] page | map button reuse note

Modules-Map now records the blue minimap button as the package's reusable quick-action surface: future regular actions should be added as map button rows and slash subcommands through core services, not as new minimap icons or direct module-to-module calls.
## [2026-11-07] fix | map icon follows the BugSack recipe

The blue gear rendered wrong: the button had no opaque disk behind the icon, the ring was scaled onto the button instead of riding outside it, and the frame sat under minimap art. !BugGrabber owns no button; the icon belongs to BugSack, which draws it through LibDBIcon-1.0. The button now follows that recipe (studied, not vendored): 31 pixels on MEDIUM level 8, ring OVERLAY outside, UI-Minimap-Background disk behind, 18-pixel icon centered, keeping the blue rest tint and gold hover. Headless checks pin the three layers; the suite holds at 448.
## [2026-11-07] page | map pop-out actions on left-click

Left-click now pops the regular actions out of the minimap icon instead of opening settings: a Blizzard dialog panel with Refresh macros, Survey bags, and VocUI settings rows, re-anchored under the button on every show. Right-click opens the settings tree. Rows dispatch through the same core slash helper, so the module still never calls bars directly. Headless checks cover the toggle, every row press, and the silent put-away; the suite holds at 454.
## [2026-11-07] page | Modules-Chat

The chat module recreates the Dwarvenizer/Trollizer job under the contract: outgoing chat is rewritten in a dwarven or troll dialect (ported tables, MIT, attributed in the file) through a wrapper on the documented `C_ChatInfo.SendChatMessage` call, with a chance slider, per-channel toggles, and the (( escape hatch. The 2007 bare-global hook is dead on Forever (shim-gated; the stock edit box calls the namespace directly), verified on the forever branch with the ledger row in the same pass; replacement frames need no integration. Headless checks cover the descriptor, the engine, the markers, the links, the gate, the hook, the slash, and the panel; the suite holds at 508. Build currency is current: the mirror head, the toc interface, and the ledger build agree at 1.60.1 (70840).
## [2026-11-07] page | chat voice rebuild

Deep research rebuilt both dialect tables in their lore registers: Ironforge dwarven (Brann, Muradin, Falstad) and Darkspear troll (Vol'jin, Sen'jin, Rokhan), via parallel voice researchers, a critic, and engine-executed vectors. Cut the wrong-family filler (Cockney compressions, London `wot`, generic slang with zero Darkspear attestation, the digit-1 `on its` bug) and anchored the loose words that ate substrings; twenty-seven voice vectors pin the rebuild and the suite holds at 535 with every gate green. No new API names, so the ledger stands unchanged.

## [2026-11-07] fix | gear refuses best armor before proficiency

The armor gate let a transitioning class wear its best type early: a hunter under 40 saw mail as an upgrade because the best-type check passed before the leveling check without ever looking at the player's level. `ArmorBestBuiltin` now holds the best type until the transition level for classes with a leveling type (hunter, shaman, warrior, paladin); below 40 only the leveling type passes, and the already-worn same-type exception is unchanged. `WhyNot` reports the refusal as the wrong armor type with no code change. Headless checks pin the refusal pre-40 and the equip post-40 for a hunter; the suite holds at 537. No new API names, so the ledger gains only the 70862 re-verification note.

## [2026-11-07] fix | xp names every food's Well Fed

The Bonuses section only recognized one dish: the registry matched aura 24870 by ID, but every food grants its own Well Fed spell, so any other food's buff read as missing and the active line never showed. The entry now matches by name first through `C_UnitAuras.GetAuraDataBySpellName` (documented on the forever branch; the return is the same `AuraData`, so the remaining-time read is unchanged), with the 24870 ID as the locale-proof fallback since spell names are client-locale. Headless checks pin a non-24870 Well Fed showing with its time and the missing list clearing; the suite holds at 538. One new ledger row, no `.luacheckrc` change (the `C_UnitAuras` namespace is already allowed).

## [2026-11-07] feat | bars centers the cooldown icon strips

The icon groups had no centering: the module only re-anchored buff-bar fills, so essential, utility, and tracked-buff icons kept growing out from the placed anchor. Each of the three icon viewers now gets a post-layout hook that shifts the strip back by half its content size along each growth axis, idempotent across layouts and re-based on EditMode drags; disabling or any non-center growth hands the viewer back on the next layout. Headless checks pin the offsets, the idempotence, the restore paths, and the hook counts; the suite holds at 547. Three new ledger rows and the same three names join `.luacheckrc` (the namespace pattern the bar mixin set).

## [2026-11-07] fix | gear keeps the equipped fishing pole

The module refused to equip a fishing pole but would equip a weapon over one: with the rod worn, every bag scan read the rod's low item level as an upgrade and yanked it mid-trip. `ScanSingle` now checks the worn side first with `IsFishingRod` (same subclass read as the candidate-side `Cosmetic` gate) and announces keeping the pole once per look, the heirloom way, instead of equipping. Headless checks pin the kept rod, the announcement, and the re-announce on manual looks; the suite holds at 550. No new API names, no settings change.

## [2026-11-07] fix | dialect speaks only in say and yell

The filter rewrote every enabled channel, so whispers, guild chat, and numbered channels came out dwarven or troll too. `MangleForSend` now stops everything but `/say` and `/yell` at the gate; the other five channel toggles, their settings rows, and the general alias are gone, and the panel subtitle teaches the new scope. Headless checks pin the narrowed gate, the removed rows, and the help path for the old names; the suite holds at 550. No new API names, no settings migration (stored toggles linger unread).


## [2026-11-09] page | chat graduates to VocSpeak

The chat module stands alone now as VocSpeak (D:\Code\vocspeak), a Forever-only addon for roleplay speaking: the same send wrapper, the same dwarven and troll tables, the same chance slider, say/yell toggles, and (( escape hatch, with its own settings page, /vs slash, and VocSpeakDB state. Graduation follows Principles (the graduation path runs this way): the module leaves VocUI behind, so modules/chat, its toc lines, its README bullet, its headless blocks, its .luacheckrc names, and its ledger row are gone from this repo. The VocSpeak suite holds at 96; wiki/Modules-Chat keeps the design record with a graduation notice.

## [2026-12-07] fix | strip the suite back to the scaffold

The suite crowded the scaffold it was built on, so bars, gear, map,
vendor and xp (plus the chat graduation already landed) leave the
repo, with the domain core services only they used (Combat,
Consumables, Guests, Inventory, Prices). What stays is the eight-file
core (Palette, Chat, Sounds, Config, Modules, Settings, Slash, Main),
the toc, the headless tests (73 checks), the README Status, and the
lint configs pruned to the scaffold surface. Principles #8 (modules
earn their place in play), #9 (a small core), #25 (the procedure, run
in reverse). The ledger drops every module-added row and keeps the
scaffold surface; Modules-Bars/Gear/Map/Vendor/XP keep their design
records with retirement notices. Follow-ups open: the ledger header
still records build 70840 against the current 71309 (re-verification
pass), and stored VocUIDB.modules.<id> sections linger unread.

## [2026-12-07] page | future-area sections frame the native tree

The scaffold grows blank rooms before it grows furniture: five fixed
subcategory pages under VocUI (Interface, Action Bars, Combat, Social,
Nameplates) mirror the native Gameplay subgroups, each holding its
purpose line plus the empty line until its first options arrive. A
module building on an area uses that area's page through
`settings.SectionPage` instead of opening its own; sections skip
silently where the client cannot build subcategories. Principles #24
gains the frame sentence, Craft gains the blank-page note, and the
headless suite pins the five names, the empty lines, the lookup, and
the silent skip (81 checks).

## [2026-12-08] page | drawer replaces Plumber's Drawer Macro

The suite grows its first module back: drawers. A macro carrying
#vui:drawer (or the legacy #plumber:drawer) pops a secure flyout, one
button per #/command line: spells with ranks, items, mounts, pets,
profession spells, plain macros. Options live on the Action Bars
section page (the first module to build on a shared section instead
of opening its own page), `/vui drawer` refreshes and surveys, and
the macro frame grows a companion strip for drag-to-add authoring.
No Plumber art or templates ship: Blizzard chrome throughout, `VUID`
handlers so both addons run side by side. Every Blizzard name has a
ledger row; the three without a mirror row ride presence-gated with
shape tests. Principles #8 (the module earns its place by replacing
a dependency) and #9 (small core, now with section pages). The suite
holds at 127. Follow-up: in-game pass with Plumber disabled, side by
side against the original.

## [2026-12-08] fix | opinionated options: sections with master toggles

The options pane held per-module pages with per-macro and specialist
rows; it now holds themed section pages with one master toggle per
module (VocUI > Action Bars: Drawers, Auto Consumables). All other
behavior is baked in at shelf-state values: every known heal joins
the potion order, Healthstones lead, rejuvenation and delight count,
withering, stopcasting, go-back, soulburn, and the injector stay
out, and Well Fed food wins for AutoFood. The `hasTag` predicate now
tests presence instead of `== true`, which the old tag values
(`buff = 1`, `rejuv = 1`) never satisfied — the old buff and
rejuvenation filters had never filtered. Principles #14, #15, and
#24, the module contract, Craft's settings panels, Coding's
descriptor and mechanics, both module pages, and the repo's AGENTS.md
and README move with the work.

## [2026-12-08] fix | ledger re-verified at 71309, canaccessvalue row added

Build currency: the mirror head moved to Forever 1.60.1 (71309) while the
ledger stood at (70840). The inter-build diff touches only generated
API docs, tutorials, professions templates, unit frames, transmog,
mail, LFG, glue, collections, barbershop, world map, quest navigation,
and settings; the one ledger-cited file (TradeSkillUIDocumentation.lua)
gains only an additive function, and every row still resolves. The
drawer cooldown guards needed `canaccessvalue`, which the ledger had
never recorded: new row, documented in FrameScriptDocumentation.lua
at the same build, and the name returns to `.luacheckrc` with it.
Principles #19 (verify on the forever branch), #20 (nothing red ships).

## [2026-12-08] fix | wowlua_ls clean: nine warnings gone, one real bug found

The nine pre-existing warnings in Editor, Flyout, and Parse are gone
and the analyzer reports no issues. Most were its own modeling gaps:
the pcall at Editor 230 returns more than the two values the analyzer
counts, so the cursor result is table-packed and annotated; the
preview button's `drawerAction` field is set by the module and the
analyzer cannot see it through Button, so a targeted disable in the
Settings precedent. Two were real. Flyout passed three template
strings as separate CreateFrame arguments: only the first applied,
"SecureHandlerClickTemplate" landed in the numeric id slot, and the
propagator templates were dropped entirely, so the backdrop's
`_onclick` had no template behind it; all five now ride one
comma-separated template string. Parse kept a GetSpellBookItemInfo
fallback for a name that is not in the Forever flavor at all; the
fallback is removed and its ledger row now reads GONE. SetAllPoints
takes a frame or nothing, never a boolean; both `true` calls are now
bare. Principles #19, #20.

## [2026-12-08] fix | retail flavor cut from Consumables

The module carried two flavors in a Forever-only package: 403 of 762
data entries were retail, plus version detection, retail branches in
Scan and Build, and five empty flavor stubs. All of it is gone. The
lists are flat Forever arrays now with no version plumbing anywhere,
and the dead retail surface went with it: soulburn, tinker, the
withering filter, the delight step, cooldown talents, the monk
elixir doubling, and the TRAIT_CONFIG_UPDATED registration the
Forever client does not document. LEARNED_SPELL_IN_SKILL_LINE stays;
it is documented in SpellBookDocumentation.lua at 71309. Build's zone
maps now read from Data.maps instead of duplicating the IDs. Shipped
lines 4,649 to 4,071; Data.lua 928 to 409. Tests 181, all five gates
green. TSM and Baganator were considered for carrying the data and
cannot: neither knows curated order or buff tags. Principles #7,
#8, #20.

## [2026-12-08] page | xp module revives the VocXP job

The standalone VocXP addon lands as `modules/xp/`: rolling XP/hr
and time to level on a native-art bar (rested reach, banked quest
XP, rested pip), active bonus lines, reputation at max level, rank
points in battlegrounds, ding routing off by default, goal tracking,
migrate-once from a VocXPDB profile. Forever-only: no retail aura,
no flavor detection, no honor trio. No settings rows: the toggle is
the whole interface on a new Leveling page, density/display/goal/
announce/rep on the `/vui xp` line. The retired Modules-XP record is
rewritten to match; the ledger gains the XP rows at 1.60.1 (71346).
Principles #2, #9-#15, #19-#20 in the commit.

## [2026-12-09] fix | settings tree nests modules under sections

The tree reads VocUI, then the area, then the module: sectioned modules get their own page nested under their area's section instead of sharing it, and childless sections keep the empty line while claimed ones drop it. The drawer moves to VocUI > Action Bars > Drawer, and a regression test pins both descriptor shapes to the nested page. Principles #24, Craft, and the drawer page say nested; the headless suite holds at 130.

## [2026-12-09] page | settings craft: spacing, two type levels, quiet controls

Grouping is spacing and type, never boxes: the engine owns uniform rows, one 15px indent step, and its own fonts, so Craft works with it instead of against it. Two type levels in content, addon name and category in chrome only. Labels stay short sentence case with help in the tooltip naming the gate; dependent rows stay visible, dimmed, with the reason. Two mechanical checks hold it (no-all-caps-labels, no-custom-fonts) and the drawer's gated tooltips name their gate. 130 checks green.

## [2026-12-09] ingest | consumables module replaces AutoPotion

Auto Consumables maintains five General Macros (AutoPotion,
AutoManaPotion, AutoFood, AutoDrink, AutoBandage) on the best
available item or spell, rebuilt from the research report, not the
original code. Its page nests under Combat with six sub-pages
(explainer plus one per macro), each with a Show button that lists
the pick in chat; option flips apply live through RowChanged. Two
rewrite bugs died in headless tests: the toc sniff read the wrong
GetBuildInfo return, and battleground and zone potion inserts
wrapped their entries twice so they never passed usability. Ledger
gains sixteen rows at 1.60.1 (71309) with GetSpellBaseCooldown the
lone unknown; Principles #24 and AGENTS now note the sub-page shape.
The suite holds at 205 with MegaMacro, full-slot, and combat-defer
paths pinned. Follow-up: in-game pass on Retail and Forever covering
login, bag change, talent change, combat lockdown, battleground, and
zone-locked items.

## [2026-12-09] fix | option pages lose the paragraphs, tooltips teach

The explainer paragraphs read too large on the page, so they are
gone: no page carries paragraph text anymore, and every checkbox
and button row teaches through its tooltip. A headless check pins
full tooltip coverage on the consumables rows. Principles #24
stays one level and stop.

## [2026-12-09] fix | options go flat: one page per module under VocUI

The standalone window is reverted — it felt wrong in game — and the
nesting goes with it. Each module gets one page straight under
VocUI, named for the module; consumables lays its groups out with
headers on the one flat page. No areas, no sub-pages, no custom
window: Settings pages are native controls again. The section
machinery (SECTIONS, SectionPage, AddSubPage) is deleted from the
core and the suite; Principles #24 and Craft say one level and
stop. The suite holds at 193 with the flat tree pinned. Follow-up:
in-game pass on Retail and Forever, both module pages open.

## [2026-12-09] fix | consumables nests under Action Bars, not Combat

The macros are keybinds, so the module's page moves to the Action
Bars section: VocUI, then Action Bars, then Auto Consumables, then
the macro. Descriptor, tests, README, and the module page say
Action Bars now.

## [2026-12-09] fix | consumables module drops the Auto prefix

The module's display title shortens from Auto Consumables to
Consumables: descriptor, tests, README, and the module pages say
Consumables now. The macro names (AutoPotion, AutoManaPotion,
AutoFood, AutoDrink, AutoBandage) are unchanged.

## [2026-12-09] fix | docs trued to the code

A doc-to-code audit across README, AGENTS.md, and every wiki page,
fixing only what the code disproves. The ledger drops the
GetSpellBaseCooldown row (the go-back timer read went out with the
options bake and nothing reads it now), with its lint allowlist
entries. The toggle tooltip turns generic (it named macros for every
module, including the XP bar). Coding and Principles drop the gear
module as the worked example, the generic `/vui <module> on|off`
grammar, the main-window parenthetical, the re-enable-command line,
and the core services the core never grew; the settings mechanics
note the package page, not the section page, points at the slash.
Craft gains the rest/quest palette rows and the Leveling page.
Home updates the module index and the installed guest versions
(Syndicator 295, Baganator 872, no Auctionator). Toolchain lists all
eleven checks and drops the phantom release.sh dry run. Modules-Chat
notes the ledger row is back via XP ding routing; Modules-Drawer
loses its split em-dashes. README leads with all three modules.

## [2026-12-09] page | Modules-Ammo

New Hunter-only ammo module under the contract: a MERCHANT_SHOW
watch buys the highest-priority curated projectile the open vendor
sells for gold (weapon subtype first, owned stock second), up to
the free quiver or ammo pouch slots, keeping the last gold. General
bags never count. One purchase per visit,
one chat line per purchase; the toggle lives on the new Gear page,
`/vui ammo fill|on|off` on the slash line. The ledger gains the
merchant rows at 1.60.1 (71346); the spending exception is recorded
on the module page. Principles #1, #2, #6, #9-#15, #19-#20 in the
commit.

## [2026-12-10] fix | Fill Ammo button on the vendor window

The automatic refill stayed silent on a vendor it should have
bought from, with no user action to retry it. The module gains a
Blizzard-templated Fill Ammo button top-right on MerchantFrame
(new modules/ammo/Button.lua, Hunter-gated like the module, shown
with the toggle, retried on MERCHANT_SHOW for on-demand UI
loads). The press runs the manual refill, so it always answers in
chat with the bought total or the reason. Headless coverage pins
the build, label, anchor, toggle, tooltip, click-to-buy, and the
late-UI retry; the suite holds at 470. The ledger gains
MerchantFrame and UIPanelButtonTemplate at 1.60.1 (71346).

## [2026-12-10] fix | Ammo survey names the failing gate

A vendor confirmed selling projectiles still surveyed empty, so
`/vui ammo survey` (new, drawer-style) lists every merchant index
with its item id, wanted family, and raw usability fields; unlisted
ids still show, so a stale install names itself. No new Blizzard
names, no ledger change; the suite holds at 479.

## [2026-12-10] fix | Forever projectile ids in the ammo lists

Trak'gen's stock (Eternadex npc 3313, cross-checked against the
Forever projectile tables, several rows citing client 71346)
showed two wrong bullets: 3034 is the deprecated BKP Impact Shot
and 15977 is not Thorium Shells on Forever. The lists now carry
11284 Accurate Slugs and 15997 Thorium Shells in their priority
slots; arrows were already current. No new Blizzard names, no
ledger change; the suite holds at 482.

## [2026-12-10] fix | Survey names which merchant API is missing

A window-open survey still reported no merchant API at all, which
the live 71346 merchant source contradicts (it calls all three
bare). The survey message now names each missing global, so the
next report separates a client gap from a closed window; the suite
holds at 483.

## [2026-12-10] fix | Degraded-client readout for the ammo scan

The window-open survey named GetMerchantItemInfo missing while
its siblings exist, which the live 71346 merchant source
contradicts. The scan now degrades instead of going dark: ids list
without their info, the refill and the survey name the missing
global, and a new helper centralizes the check. The suite holds at
490. Field-confirmed on Trak'gen (37 lines): NumItems and ItemID
read, families map including 11284/11285, info unreadable
throughout, so the single missing global alone blocks pricing and
the refusal to buy blind stands.

## [2026-12-10] fix | Ammo scan reads the namespaced merchant info

The old VocVendor's working Fill Ammo showed the way: Forever's
Mainline merchant frame reads rows through
C_MerchantFrame.GetItemInfo (documented MerchantItemInfo table)
and never the bare form, which the client does not expose -- the
ledger rows had cited the Vanilla variant. The scan now reads the
table first with the bare form as fallback; the ledger gains the
namespaced row and marks the bare one GONE on Forever. The local
UI mirror was also a build behind (70840); it now checks out
71346. The suite holds at 495. Follow-up deepens the paradox:
the vendor window renders and buys manually with zero BugGrabber
errors, yet the global stays missing in the addon environment;
spellings verified byte-identical, mirror still 71346. Awaiting
the client's build number and /dump probes of the merchant
globals to separate sandboxing from a version skew.

## [2026-12-10] fix | Ammo tops up partial stacks in exact units

The first working buy exposed the next layer: the chat claimed
1200 while the client got 6, because BuyMerchantItem takes items,
not stacks, and the free-slot model ignored partial stacks. The
scan now measures free capacity (empties take a full stack,
same-id partials top up), sizes the order in units against the
purse and the shelf, and buys stack by stack with a partial tail,
reporting the ordered units. Verified container reads carry the
new ledger row; the suite holds at 502.

## [2026-12-10] fix | Options text follows the native settings system

The options styles read off because the Craft spec contradicted
itself and the client: four type levels with a gold title per panel
in one paragraph, two white levels in another, while the native
settings tree on the forever branch has no gold and no yellow
anywhere. Verified against Blizzard_SettingControls: section
headers are white and large (GameFontHighlightLarge, 45 tall),
option rows white (GameFontNormal, 280 by 26), child rows white and
small with a 15-pixel indent, disabled rows gray plus desaturated,
red only for the disabled-addon label, and the single SetTextColor
in the whole implementation is the NORMAL/GRAY switch. Tooltips on
settings rows render white on white through Settings.InitTooltip;
the gold-title contract covers only tooltips the addon builds
itself. Craft now states the verified system with its template
names and metrics, core/Settings.lua is confirmed to set no font
and no color (it never did), and a new check holds that boundary.
No code behavior changes; the suite and all gates hold.

## [2026-12-10] fix | Root page stops stacking bare headers; status moves to /vui guests

The VocUI root screenshot showed the failure plainly: six
large-white headers stacked with no rows between them, because the
root notes (dependencies, integrations, guest states, slash hint)
all rendered through the section-header control, the only text the
vertical layout offers. Native never stacks bare headers: a header
always precedes its rows, and status lists do not live on pages at
all. The root carries no notes anymore; guest status moved to a new
`/vui guests` core subcommand (chat owns status lists, next to the
drawer and ammo surveys), the trivia stayed in the README and wiki,
and the compartment hover keeps teaching the slash line. The same
pass caught a broken module leaving its job header behind with no
toggle; the header now renders only once the module state reads.
Craft states the rule (pages hold headers and controls only),
Coding carries the extended slash grammar, and the suite holds at
501 with new pins on the guests report and the single-header page.

## [2026-12-10] fix | Root page becomes a status page on the native row template

Blank was honest but read as broken, so the root is a designed page
again: one Integrations header, one quiet status row per guest, and
the slash hint closing as a row. The rows reuse Blizzard's own
`SettingsListElementTemplate` with name-only data through
`Settings.CreateElementInitializer` (the same factory Blizzard's
header builder uses), so the engine still owns the font, the size,
the hover, and the tooltip with no custom XML and no custom art;
each row hovers with what its state means. Without the factory the
block stays off and `/vui guests` owns the list alone. The ledger
gains the factory row, Craft reframes the rule (headers, controls,
and read-only status rows; nothing stacks bare), and the suite
holds at 509 with pins on the header, the template, the tooltips,
and the hint row.

## [2026-12-10] fix | Status rows get a sized template so they paint

The Integrations header rendered with no rows beneath it because
the status rows reused Blizzard's bare `SettingsListElementTemplate`,
which carries no `<Size>` in `Blizzard_SettingControls.xml`: the
ScrollBox gives those frames a zero extent, so they never paint.
`core/StatusRow.xml` adds `VocUIStatusRowTemplate`, inheriting the
native template unchanged with the control-row size only (280 by
26), and `settings.AddStatus` builds through it; the engine still
owns the font, the color, the hover, and the tooltip with no custom
art. Craft and the ledger row now name the sized template and the
zero-extent cause instead of the bare template. The suite holds at
509 with the template pin renamed.

## [2026-12-10] fix | Status rows name the parent mixin so text paints

The sized template fixed the extent but not the text: the root
rows hovered with no words because a template does not inherit its
parent's top mixin, only the child frames' — the tooltip child kept
its mixin, so hover worked while nothing ever set the text.
`VocUIStatusRowTemplate` now names `SettingsListElementMixin`
explicitly, and a new `checks/status-row-template.sh` pins the
inherit, the mixin, the 280-by-26 size, and the single
`CreateElementInitializer` call site. The suite holds at 509.

## [2026-12-10] fix | Status rows wire OnLoad so Init can set text

Naming the mixin was not enough: the base template carries no
top-level Scripts block, so the mixin's OnLoad never ran,
cbrHandles stayed nil, and Init failed — hover worked, text never
set. The template now wires `<OnLoad method="OnLoad"/>` like every
instantiable template in `Blizzard_SettingControls.xml`, and the
check pins it. The suite holds at 509.

## [2026-12-10] fix | Forever API research pass trues ledger, guard, and index

A five-track research pass (build, code refs, wiki audit, mirror
sources, gates) found the build CURRENT at 1.60.1 (71346),
`tools/check-build.sh` green, with no recent API change touching
this package's patterns. Fixes in the same pass: the ledger's
71346 re-verification note described a diff that matches no build
step, so it now names the real one (6 files, +37/-5, EditMode
Twenty plus version stamps); drawer Scan registers
CONSTANT_EVENTS through the same `validEvent` guard consumables
Scan uses, and the ledger gains the `ACTIVE_TALENT_GROUP_CHANGED`
row (documented in SpecializationInfoDocumentation.lua); the Log
is chronological again with the `feat` vocabulary fixed and the xp
date trued to 2026-12-08; Home indexes Ammo and Journalator and
cites the right Principles section; Craft names the Gear page and
calls the toc icon a placeholder; Principles and AGENTS.md name
the full core and module set; README lists all three section
pages; the Random Favorite Mount cursor heuristic is documented
where it lives. Open follow-ups, not built here: toc-contents and
lint-sync checks, pinned CI tools, a CI build-currency gate, a
stronger profession shape assert, and live-client confirmation of
the talent-group event.

## [2026-12-11] page | Modules-Crafting

Lands the crafting module under the contract: vendor-fillable
recipe counts on the professions list ([+N] rows, shopping lists on
hover), vendor memory learned from gold-price merchant rows and
persisted under VocUIDB.modules.crafting, one Vendor Craft Counts
toggle on a new Crafting page. The merchant row read promotes to
the core inventory service (shared with the ammo buy engine, which
migrates to it with its suite green); reagent ids resolve live from
each recipe schematic, never curated. Ledger gains the
recipe-list rows (schematic and craftable count documented, list
mixin and refresh event used, hooksecurefunc unknown but guarded,
which also covers the drawer editor's older unrowed use). Home
indexes the page. Suite holds at 572 (63 crafting checks,
including the Big Bear Steak scenario: five meat, no spices,
[+5] with five spices to buy). Open follow-ups, not built here:
live-client confirmation of the row hook and tooltip, and the
standing toolchain gaps (toc-contents and lint-sync checks, pinned
CI tools, a CI build-currency gate).

## [2026-12-11] fix | Gate truth: red CI, lint parity, two new checks

CI on main failed on the crafting commit: wowlua-ls flagged
`SetCraftableCount` on `ProfessionsRecipeListRecipeMixin`, which
Blizzard's own recipe list defines
(Blizzard_ProfessionsRecipeList.lua:356) but the analyzer's forever
data lacks. `modules/crafting/Scan.lua` carries the
`---@diagnostic` note the drawer editor already uses, with the
source line cited; the call stays type-checked and pcall-guarded.

Local runs also scanned the `.reference/` mirror (54k luacheck
warnings, 94 wowlua errors, all Blizzard's own files), so both
configs now ignore it and a local gate means the same as CI's. The
allowlists agree again: the `EventRegistry` dupes are gone from both
files and `VocXPDB` moved to read-only on the luacheck side, matching
the code, which only ever reads it.

Two known-gap checks land, first in the Toolchain order:
`checks/toc-contents.sh` (the toc lists every loadable file once,
core first, folders alphabetical, descriptor first) and
`checks/lint-sync.sh` (both allowlists hold the same names, no
dupes). Both are proven against purpose-built fixtures that fail.
The suite holds at 572; checks run 15. Open follow-ups, unchanged:
pinned CI tools, a CI build-currency gate, a stronger profession
shape assert, live-client confirmation of the recipe row hook.

## [2026-12-11] fix | Wiki truth: New-tag mechanism marked unbuilt, analyzer gap footnoted

The audit surfaced two understandings the wiki stated wrong. Craft
paradigm 2 described a "New" tag with 7-day expiry and a core
denylist as current practice; no such code exists and new modules
ship silent, so the paradigm now says so and names the fork: build
the mechanism or strike the note. The `SetCraftableCount` ledger row
gains the analyzer-gap note, so a future tidy-up cannot remove the
cited `---@diagnostic` and red CI. No code changes in this pass.

## [2026-12-12] feat | consumables AutoScroll macro

The sixth Auto macro takes protection scrolls: one best, Stamina
first, then Protection, Strength, Agility, Intellect, Spirit,
strongest usable rank in bags, on a `/use [@player]` line like food
and drink. The six families come from Forever client reads
(SenseOS game-file data, ForeverDB sightings) and ride the existing
bag, level, and combat machinery: no new events, no new Blizzard
names, no options. Nine headless checks pin the order, the rank
fallthrough, the level gate, the macro text, and the refresh wiring;
the suite holds at 581. Live-client confirmation is the remaining
proof: the macro should point at the strongest scroll in bags.


## [2026-12-12] feat | Conceal module

Conceal fades default UI out of combat with no target and brings it
back on combat, target, or hover, per element: combat frames, swing
timers, Cooldown Manager viewers, action bars 1-8 on Forever's
MainActionBar and MultiBar names, and the extra row (pet and stance
bars, micro menu, bags, experience bar, minimap, objective tracker,
social button). It is the one earned exception to the one-toggle
rule (Principles #25 step 3 extended in the same change): its
descriptor declares rows the core toggle builder appends through
BuildPage, so per-element checkboxes, hide-in-combat children,
opacity and fade sliders, and action target mode stay one builder.
The cast bar checkbox turns the player cast bar off outright; the
minimap hides outright at 0% (combat or a target resurrect it; a
hidden frame cannot be hovered). The decision
core is pure Logic.decide plus stepAlpha; Scan resolves frames by
name, presence-gated, fades on a self-removing OnUpdate driver,
and restores alpha 1 plus anything it hid when toggled off. Edit
Mode shows everything and is never moved. Ledger rows for
UnitExists, the regen/target/flyout events, and every frame name
land here; frame globals resolve through _G by name, so only
UnitExists joins the allowlists. Suite at 657. Live-client
confirmation remains: hover on real bars, Edit Mode interplay,
and the minimap and cast bar hides in game.

## [2026-12-12] fix | Conceal adopt pass

Bar remap: bars 2-5 now follow the `MultiBar1-4_IsVisible()`
order in `Blizzard_ActionBar/Shared/MultiActionBars.lua`
(BottomLeft, BottomRight, Right, Left), which is Edit Mode's
numbering, so `elBar2` through `elBar5` fade different physical
bars than the first mapping did. A 0.25-second presence-gated
`C_Timer` ticker now polls `IsMouseOver()` (plus the flyout for
action bars) and the combat/target/flyout context, re-applying
only on change, so missed hover leaves and Blizzard-side
re-shows self-heal; the `HookScript` hooks stay as the fast
path. The cast bar re-hides on `UNIT_SPELLCAST_START` and
`UNIT_SPELLCAST_CHANNEL_START` filtered to `player` (ledger
rows added; events are strings, no new globals, and `C_Timer`
was already rowed). The opacity slider snaps instantly through
an instant flag on the apply path. The minimap at 0% fades to
0 over fade-out and hides only when the fade lands, with a
mid-fade show cancelling the pending hide. The stance bar is
now kind `actionbar`, so the flyout rule keeps it shown.
Suite at 685. Live-client confirmation remains: polled hover
on real bars, the cast re-hide in game, and the minimap
fade-then-hide.

## [2026-12-12] page | CurseForge live, Discord post matches siblings

CurseForge project 1870357 created (slug vocui), listing in the
built-for-myself frame, avatar is the forged V. VocUI is
CurseForge-only by decision; no Wago mirror. Discord changelog post
replaced the gold embed with the VocVendor/VocXP pattern: plain
content, New/Fixed from commit subjects, thread ID on the webhook
secret. Toolchain targets and changelog sections updated to match.

## [2026-12-12] page | XP pinned panel

Clicking the XP bar pins its hover readout into its own panel above the bar, with an x to close; clicking again also closes, mouse-leave does not, and the 1-second refresh repaints it live. Session-only, closes on hide, dormant, or module off. Modules-XP records the shape. Suite at 698.

## [2026-12-12] fix | XP pinned panel movable, native tooltip chrome

The pinned XP panel now drags free of the bar (refresh never re-anchors a moved panel, place is session-only) and wears native tooltip chrome: TooltipBackdropTemplate NineSlice, TOOLTIP strata, GameTooltipHeaderText title and GameTooltipText lines, verified on the forever mirror with a ledger row. Suite at 701.

## [2026-12-12] fix | XP pinned panel snapped back mid-drag

The 1-second refresh re-anchored the pinned panel even while it was being dragged, so a drag lasting past a tick (an edge-bound drag) snapped back to the old anchor. Refresh now leaves the panel alone mid-drag and repaints on drag stop. Suite at 702.

## [2026-12-13] fix | Ammo buys level-appropriate tiers only

The buy engine now gates on the hunter's level (UnitLevel, already ledgered). Data.REQ_LEVEL records the shared 1/10/25/40/52 ladder for both projectile families from Forever client data (build 71346), and Data.NON_VENDOR marks the thorium tiers as crafted or exchanged so they never set the floor a vendor must meet. Scan.choose skips tiers above the level and drops a family whose best stocked tier is below the best regular-vendor tier the level can use, so a rough-only vendor buys nothing for a hunter who can use jagged arrows, while jagged and accurate slugs still buy at level 52+. A manual fill names the gate. Suite at 722.

## [2026-12-13] fix | options audit against Craft, before the builder rebuild

Build currency CURRENT at 1.60.1 (71346) before the pass. Audited
`core/Settings.lua` (the page builder every module page inherits),
all six descriptors, `core/StatusRow.xml`, and the slash toggles
against [Craft](Craft). References studied, guests not
dependencies: Blizzard's own `Blizzard_SettingControls.lua` on the
forever mirror (the native pattern source; `Settings.InitTooltip`
at line 61, checkbox wiring at 629, the NORMAL/GRAY disabled switch
at 310), and the Plumber paradigms already distilled in Craft. No
Plumber or EllesmereUI code or art consulted or copied, and no
custom panel framework: the native tree stays.

Conforming, kept as-is: the builder sets no font and no color (the
`no-settings-fonts` check holds it, and the settings tree correctly
uses no gold); two type levels only (job headers through the native
section-header control, rows through native controls); one master
toggle per module with behavior baked in, Conceal the one earned
per-element exception through the same builder; unavailable modules
add no toggle; live apply with no reload; engine-owned spacing
(280 by 26 rows, 45-tall headers, 15-pixel indent) with
`VocUIStatusRowTemplate` pinning the row size; settings-row hover
rendered by the client through `Settings.InitTooltip`, and the one
custom control in reach of the pages (Fill Ammo) checks
`IsMouseButtonDown()` before its tooltip; page toggles sound
through the native checkbutton itself, so the builder must not
play in its value-changed callback (that callback also fires on
programmatic sets and would double the click).

Breaks found, all fixed at the builder level in the next entry:

- Tooltips (master toggles): one generic line for every module,
  "Turn <label> off; everything stays, the module just stops". It
  repeats the label and teaches nothing module-specific. Craft:
  the tooltip says what turning off means and never repeats the
  label. Fix: an optional descriptor `off` line teaches the
  consequence per module; the builder falls back to a label-free
  generic only when a descriptor forgets it.
- Hierarchy (Conceal children): every row parents to the master
  toggle, so a "Hide X in combat" child stays enabled when its own
  element checkbox is off and never indents under it. Craft: child
  rows arrive small and indented through the parent initializer.
  Fix: rows may declare `parent` (a sibling row key); the builder
  chains the parent initializer to that row, master otherwise.
- Tooltips (headers): `BuildPage` header rows dropped
  `row.tooltip`, so a header could never teach. Fix: pass it to
  `AddNote`, which already accepts one.
- Robustness: `BuildPage` called `Settings.RegisterAddOnSetting`
  unguarded; with the Settings API absent the builder errored
  instead of building nothing. Craft and the file's own contract:
  a missing API is never the package breaking. Fix: guard and skip.
- Type (fallback label): `toggleLabel` lowercased the whole title
  ("Enable xp bar"). Fix: lowercase only a sentence-case first
  letter; acronym-led titles keep their capitals.
- Sounds (slash): `/vui ammo on|off` flipped the module silently.
  XP's slash toggle already plays the checkbox pair; ammo now does
  too. Craft: slash toggles sound like the checkbox they are.
- Noted, not changed: the root page leads with Integrations
  (supporting context) and closes with the slash hint as a status
  row. The root's job is status, Craft allows headers, controls,
  and status rows there, and context-then-action matches the
  information order; no answer line exists to lead with, so the
  page stays. Dropdown choices without a tooltip still default to
  an empty string; no section page uses a dropdown today, so the
  vocabulary keeps the default and the headless tests pin it.


## [2026-12-13] fix | options builder rebuilt to the craft bar

The audit's breaks, fixed in `core/Settings.lua` so every module
page inherits them. Taste calls, each decided from Craft with the
reasoning logged here per the goal:

- Master tooltips teach. Descriptors gain an `off` line (what
  turning off means, in the module's words); the builder reads it
  and never repeats the label. Craft is explicit that the tooltip
  teaches and never repeats the label; a builder-composed sentence
  from `job` was rejected because the six job lines mix noun and
  verb grammar, so composed text reads broken on half the pages.
  One field per descriptor is the fewer-moving-parts option that
  still teaches. The builder fallback stays label-free for a
  descriptor that forgets.
- Children chain to their own control. Rows may name `parent` (a
  sibling key); `BuildPage` chains the parent initializer there and
  falls back to the master toggle. Verified on the forever mirror
  (`Blizzard_SettingControls.lua`: a parent in layout renders the
  child `GameFontNormalSmall` with the 15-pixel indent), so
  Conceal's hide-in-combat rows now sit small under their element
  instead of full-size under the master. No new Blizzard names: the
  builder still uses only the already-ledgered
  `SettingsElementHierarchyMixin.SetParentInitializer`.
- Header rows keep their tooltip (`AddNote` already accepted one;
  `BuildPage` dropped it), `BuildPage` guards
  `Settings.RegisterAddOnSetting` like every other factory (a
  missing API builds nothing), and the fallback toggle label
  lowercases sentence case only, so "XP Bar" stays capitalised.
- `/vui ammo on|off` plays the checkbox pair through `ns.play`,
  matching XP's slash toggle. The builder deliberately does not
  play in its value-changed callback: the native checkbutton sounds
  itself, and the callback also fires on programmatic sets.

Mechanical proof: two new checks (`settings-teach.sh`,
`slash-toggle-sounds.sh`, proven against a purpose-built fixture
that fails), seven new headless checks (parent chaining, header
tooltip, missing-API silence, teaching tooltip, label-free
fallback, acronym label). Suite at 729, checks at 17, `luacheck`
and `stylua` green locally; `wowlua_ls` is not installed on this
machine, so that gate awaits CI. Craft and Coding record the `off`
field and the `parent` row key in the same pass.

## [2026-12-13] page | Integrations: full guest audit and the top two shipped

New page [Integrations](Integrations): every addon in the Forever
client's AddOns folder (27 folders, VocUI and stock excluded,
`%SystemDrive%` noted as a stray), audited on public surface only
by seven batch subagents, ranked by value over effort under the
guest rules. Top five called out with a paragraph each; duplicates
named as guest candidates.

Shipped in the same pass, both extending existing modules with no
new toggle and no new state: Conceal's objective row now prefers
!KalielsTracker's `KTF` frame (opacity only, never its show/hide
APIs, Blizzard frame fallback), fixing a silent no-op; and
Auctionator's documented v1 prices now line Crafting's buy hover
and Drawer's item tooltips through one shared `PriceLine` in
`core/Inventory.lua`. `KNOWN` gains both guests with their readers.
Taste calls from Craft: the price is secondary context, so it sits
below the line it prices in muted tooltip colour, with no sound,
chat, or settings row. No new Blizzard names, so no ledger row;
the in-game probes still owed (KTF context hiding, Auctionator v1
on Forever) are recorded on the page. Suite at 754.

## [2026-12-13] page | Spelunker: Master Spelunker checks in the group finder

New page [Modules-Spelunker](Modules-Spelunker) and the module
behind it: completed Master Spelunker dungeons carry the Legacy
Challenges check (`worldquest-tracker-checkmark`, the atlas its
own cards use) beside their name in the Looking For Group list,
through a read-only hook on `LFGDungeonListButton_SetDungeon`.
Completion is read live from achievement 62033 on
`CRITERIA_UPDATE` and `ACHIEVEMENT_EARNED` and repainted through
`LFDQueueFrame_Update`, so a fresh finish marks on the next open
with no reload. New ledger rows for the criteria getters, both
events, the row setter, and the atlas, in the same pass.

Taste calls, from Craft: the mark reuses the Legacy check atlas
instead of inventing a glyph, so the two windows read as one
system; and Stratholme's single LFG row earns its check only
when both Live and Dead criteria are done, because the
`(Main Gate)` / `(Service Gate)` spellings exist in neither
Forever table. The name bridge (10 exact, 7 bridged, every other
row deliberately unmapped with its reason) is pinned by the
suite. Still owed in-client: `/dump GetAchievementInfo(62033)`,
since the id and criteria strings are client database data and
a duplicate 64018 carries identical criteria in DB2. Suite
grows by the spelunker block.

## [2026-12-13] fix | Spelunker hooked the wrong window and keyed DB2 names

Live report with screenshots: no marks in the Looking For
Group window after /reload. Two faults, both mine. The hook
sat on the dungeon queue list (`LFGDungeonListButton_SetDungeon`),
but the window the player opens is the Vanilla-style listing
view (`LFGListingFrame.ActivityView`), which that setter never
paints. And the name keys came from DB2 extracts, which call
the wings `Stratholme` and `Dire Maul - North`; the live
client shows activity shortNames — `Stratholme (Main Gate)`,
`Stratholme (Service Gate)`, `Dire Maul (North)` — exactly as
the original request stated. The running client is the
database (API-Verification), and the DB2 shortcut broke that
rule.

Fix: hooks on `LFGListingActivityView_InitActivityButton`
(paint) and `LFGListingActivityView_InitActivityGroupButton`
(hide-only, shared pooled template), the queue hook kept for
the other list, repaint through
`LFGListingActivityView_UpdateActivities`, and both spellings
keyed wherever the two lists differ. In the listing window
each Stratholme wing credits its own criteria; the queue
list's single row still waits for both. Ledger rows for the
three Vanilla listing names added; [Modules-Spelunker](Modules-Spelunker)
corrected. Still owed in-client: confirming marks paint on the
live list, and the 62033 probe.
