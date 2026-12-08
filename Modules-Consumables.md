# Auto Consumables module

Five General Macros that always use the best available item or spell
in the player's bags, under the VocUI module contract. The player
presses the key; the module rewrites the macro text. The five macros:
AutoPotion, AutoManaPotion, AutoFood, AutoDrink, AutoBandage.

The core loop scans on login, reload, leaving combat, talent and
equipment changes, and after bag changes settle. Bag bursts debounce
to one rebuild; every write waits out combat, and a build that would
overflow 255 characters drops the Soulburn line first.

AutoPotion is a castsequence with reset=combat: class and racial
heals first, the equipped Heartseeking Health Injector on Retail,
Healthstones unless lowered behind the potions, the strongest potion
in bags with its fleeting tier ahead of it, then Cavedweller's
Delight as its own step. The go-back toggle adds a timer reset from
the first entry's talented cooldown, spell or Healthstone. Warlocks
on Retail open with Soulburn while a Healthstone is in bags. Zone
items lead in their zone and sit out everywhere else: battleground
draughts and bandages in battlegrounds, the Forever zone sets on
Zephras Isle, Darkspear Islands, the Hinterlands, Duskwood,
Ashenvale, and Feralas. Mana takes the strongest mana potion,
counting rejuvenation-tagged ones only with the toggle on. Food and
drink take conjured first, then buff, then health plus mana, then
plain, strongest first. Bandage takes the best usable bandage for
the version, with battleground and Darkspear inserts ahead. Empty
means a bare showtooltip, never an error; full macro slots and a
MegaMacro without the Global print one chat line each.

The module lives where its options live: its row on the Action Bars
screen carries the enable toggle and a chevron to its own screen —
explainer notes, then one header plus rows per macro. Each section
holds its toggles and a Show button that lists the current order in
chat with icons. No slash commands; the window is the whole interface.

## Deliberately not ported

AutoPotion packs more macros than VocUI takes. The combined
food-plus-drink macro stays out: food and drink are separate macros
here. Weakest-first, discolored potions, and buff-kind filters stay
out: strongest usable wins, always. Channeled, defenseless, and
side-effect potions never count as mana. Tooltip icon previews stay
out: Show buttons print chat lines with icon textures instead.
MacroToolkit support stops at Global macros with these names after
a reload. The First Aid and Rapid Regeneration bandage steps fire
whenever known, with no toggle of their own.

## Contract notes

- State only under `VocUIDB.modules.consumables`. Macros keep their
names; the module only rewrites their bodies, never while in combat.
- The descriptor names its section (`Action Bars`); the window lists
the module's row on that area's screen, and the module hangs one
header per macro on its own screen, so the window reads VocUI,
then Action Bars, then Auto Consumables, then the macro groups.
- Option flips apply live through the core settings service: the
enabled toggle starts or stops the scanner, anything else rebuilds
on the next bag-settle tick.
- Every Blizzard name the module reads has a ledger row; names with
no mirror row (`GetSpellBaseCooldown`, `GetProfessionInfo`) are
presence-gated, pcall-guarded, and degrade to plain resets instead
of erroring.
