# Ammo module

Hunter-only projectile refill under the VocUI module contract. When
a vendor window opens, the module buys the highest-priority
projectile that vendor sells for gold: arrows for bows and
crossbows, bullets for guns, up to the free slots in quivers and
ammo pouches, keeping the last gold untouched. General bags never
count, so they never fill with ammo. One purchase per visit, one
chat line per purchase.

The watch starts and stops with the Auto Ammo toggle on the Gear
page under VocUI. `/vui ammo fill` forces one attempt at the open
vendor, `/vui ammo on` and `/vui ammo off` flip the module, and
anything else prints the usage. A Fill Ammo button on the vendor
window (top-right, Blizzard's own button template) runs the same
attempt by hand: a press always answers in chat with the bought
total or the reason, which also names why an automatic visit bought
nothing. `/vui ammo survey` lists every merchant index with its
item id and usability fields, so a miss names its gate. The order
fills the free quiver or pouch capacity: empty slots take full
stacks and partial stacks of the bought id top up, so a half-full
quiver orders the exact remainder. A vendor without projectiles, a
full pack, a purse at the gold floor, and any non-Hunter stay
silent on the automatic path; the manual fill names the reason
instead.

## The settled exception

Buying spends gold, which Principle 6 otherwise reserves for an
explicit ask. Three things hold at once, mirroring the retired
vendor module's sale rule: the scan only ever admits curated
projectile IDs, the purchase announces its total, and the toggle is
the ask. Enabling it is consent, and flipping it off stops every
buy. No other currency is ever spent: extended-cost and alt-currency
lines are skipped outright.

## Contract notes

- State only under `VocUIDB.modules.ammo`. The merchant watch
registers on MERCHANT_SHOW with the toggle and unregisters with it.
- The toggle hangs on a new Gear page under VocUI, so the tree
reads VocUI, then Gear, and stops.
- The toggle applies live through the core settings service: on
starts the watch, off stops it.
- Every Blizzard name the module reads has a verified ledger row.
Projectile IDs are data, confirmed against the client's merchants
with /dump before a new tier is trusted.
- Family choice is weapon first (the ranged slot's subtype), owned
stock second, arrows when nothing decides.
