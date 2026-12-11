# Crafting module

Vendor-fillable recipe counts under the VocUI module contract. When
the professions recipe list paints a learned recipe, the module
rechecks its schematic: reagents missing from the bags but
remembered from a merchant visit (gold-price rows only, learned on
MERCHANT_SHOW and kept in the saved variables) lift the count, and
the row reads [+N] with nothing craftable, or [base+gain] beside
Blizzard's own count. Hovering the row lists the shopping list, one
"Buy Nx name" line per missing reagent. Recipes with no gain,
unlearned recipes, and all-vendor recipes keep Blizzard's text
exactly.

The watch starts and stops with the Vendor Craft Counts toggle on
the Crafting page under VocUI. There is no slash surface: the
toggle is the whole interface, and the indication lives where the
player already looks. Off unregisters the merchant watch and
repaints Blizzard's own counts through the list's own refresh
event.

## The settled reading

The "Have materials" filter hides what the bags cannot finish, but
a vendor trip finishes most of it: flour, spices, thread, and vials
are a purchase, not a farm. The module never touches the filter and
never buys; it only marks what the filter hides, with the list to
prove it. Unbounded recipes (every reagent vendor-bought) stay
unmarked: a count with no ceiling is noise, not information.

## Contract notes

- State only under `VocUIDB.modules.crafting`: the toggle plus the
  vendor id set. The merchant watch registers on MERCHANT_SHOW with
  the toggle and unregisters with it; the recipe hooks attach when
  Blizzard_Professions loads and cost nothing before that.
- The toggle hangs on a new Crafting page under VocUI, so the tree
  reads VocUI, then Crafting, and stops.
- The toggle applies live through the core settings service, and the
  repaint goes through Blizzard's own
  ProfessionsRecipeListMixin.Event.RefreshCraftableCount, so the
  module owns no frames and paints no colors: the count keeps the
  row's label color.
- Every Blizzard name the module reads has a verified ledger row;
  the `hooksecurefunc` row also covers the drawer macro editor's
  older, previously unrowed use.
- The merchant row read lives in the core inventory service, shared
  with the ammo buy engine (Principles #11): the second module with
  the need promoted it instead of copying it. Reagent ids are never
  curated here; they resolve live from each recipe's schematic, and
  the suite pins the shapes with stub ids.
- Known limits, by design: vendor memory starts empty and learns
  from visits, so a reagent reads vendor-known only after some
  merchant, anywhere, has sold it once; the filter itself is never
  cleared, so a hidden row stays hidden until the player opens the
  list.
