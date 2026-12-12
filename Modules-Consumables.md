# Consumables module

Six General Macros that always use the best available item or spell
in the player's bags, under the VocUI module contract. The player
presses the key; the module rewrites the macro text. The six macros:
AutoPotion, AutoManaPotion, AutoFood, AutoDrink, AutoBandage,
AutoScroll.

The core loop scans on login, reload, leaving combat, level,
equipment, zone, and skill changes, and after bag changes settle.
Bag bursts debounce to one rebuild; every write waits out combat.

AutoPotion is a castsequence with reset=combat: every known heal
first, Healthstones next, then the strongest potion in bags with
its fleeting tier ahead of it. Zone
items lead in their zone and sit out everywhere else: battleground
draughts and bandages in battlegrounds, the Forever zone sets on
Zephras Isle, Darkspear Islands, the Hinterlands, Duskwood,
Ashenvale, and Feralas. Mana takes the strongest mana potion,
rejuvenation-tagged always counted. Food takes Well Fed first,
then conjured, then plain, strongest first; buff drinks never
count. Bandage takes the best usable bandage, with battleground
and Darkspear inserts ahead. Scrolls take one best, Stamina first,
then Protection, Strength, Agility, Intellect, Spirit, strongest rank
in bags. Empty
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
- Every Blizzard name the module reads has a verified ledger row;
  unknown calls stay out of the module entirely.
