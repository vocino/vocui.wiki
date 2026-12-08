# Consumables module

Five General Macros that always use the best available item or spell
in the player's bags, under the VocUI module contract. The player
presses the key; the module rewrites the macro text. The five macros:
AutoPotion, AutoManaPotion, AutoFood, AutoDrink, AutoBandage.

The core loop scans on login, reload, leaving combat, talent and
equipment changes, and after bag changes settle. Bag bursts debounce
to one rebuild; every write waits out combat, and a build that would
overflow 255 characters drops the Soulburn line first.

AutoPotion is a castsequence with reset=combat: every known class
and racial heal first, Healthstones first, the strongest potion
in bags with its fleeting tier ahead of it, then Cavedweller's
Delight as its own step. Withering potions, the Retail injector,
and the warlock Soulburn opener never count. Zone
items lead in their zone and sit out everywhere else: battleground
draughts and bandages in battlegrounds, the Forever zone sets on
Zephras Isle, Darkspear Islands, the Hinterlands, Duskwood,
Ashenvale, and Feralas. Mana takes the strongest mana potion,
rejuvenation-tagged always counted. Food takes Well Fed first,
then conjured, then plain, strongest first; buff drinks never
count. Bandage takes the best usable bandage for
the version, with battleground and Darkspear inserts ahead. Empty
means a bare showtooltip, never an error; full macro slots and a
MegaMacro without the Global print one chat line each.

The module lives where its toggle lives: the Auto Consumables
switch on the Action Bars page under VocUI. No per-macro toggles,
no Show buttons, no slash commands; the toggle is the whole
interface.

## Deliberately not ported

AutoPotion packs more macros than VocUI takes. The combined
food-plus-drink macro stays out: food and drink are separate macros
here. Weakest-first, discolored potions, and buff-kind filters stay
out: strongest usable wins, always. Channeled, defenseless, and
side-effect potions never count as mana. Tooltip icon previews stay
out, and the old Show buttons are gone with the per-macro rows: the
toggle is the whole interface.
MacroToolkit support stops at Global macros with these names after
a reload. The First Aid and Rapid Regeneration bandage steps fire
whenever known, with no toggle of their own.

## Contract notes

- State only under `VocUIDB.modules.consumables`. Macros keep their
names; the module only rewrites their bodies, never while in combat.
- The module's toggle hangs on the Action Bars page under VocUI,
so the tree reads VocUI, then Action Bars, and stops.
- The toggle applies live through the core settings service: on
starts the scanner, off stops it.
- Every Blizzard name the module reads has a ledger row; names with
no mirror row (`GetSpellBaseCooldown`, `GetProfessionInfo`) are
presence-gated, pcall-guarded, and degrade to plain resets instead
of erroring.
