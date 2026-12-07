# Vendor module

Retired 2026-12-07: this module left with the scaffold strip (repo
673879a removes bars, chat, gear, map, vendor and xp back to the
eight-file core). The page below keeps the design record; the live
code is gone and its ledger rows are removed.

The Forever half of the VocVendor job, rebuilt under the module
contract: poor-quality items sell the moment the merchant window
opens, consumables worse than the best in bags are asked about,
gear repairs right after, each with one chat line. One
module, one job, one settings page under VocUI, `/vui vendor`
subcommands.

## What did not cross over

VocVendor also upgrades old gear, handles expansions, disenchanting,
and hooks the Sell Junk button. None of that crossed over except one
asked-for piece: food, drink, and potions worse than the best in bags
are asked about first through Blizzard's own confirmation popup, never
sold blind. Junk (quality 0, nothing else, ever) still sells and gear
still repairs exactly as before.

## The settled exception

Selling is the one irreversible action in the package, so three
things hold at once: the scan only ever admits poor quality, the
sale announces its total, and audit mode reports instead of acting
and defaults off. The surplus ask is the settled pattern for
anything saleable that is not junk: a popup names the stacks and the
total, accept sells, decline and audit only report, and a declined
ask stays quiet for the session.

## Decisions kept

- Blizzard's own bulk sale (`C_MerchantFrame.SellAllJunkItems`, the
  Sell Junk button's call) moves the junk; the total comes from the
  money delta around it. The scan still walks every bag first, so
  the sale only fires when poor-quality items were found and audit
  can show them.
- Guild funds first when in a guild and allowed, personal funds
  otherwise, one shortfall line when neither covers the bill.
- Nothing acts in combat; the close event only drops the open flag
  the confirmed sale rechecks before every slot, so a late accept can
  never eat a potion.
- Surplus verdicts come from the core consumables service (the same
  best the bars macros track): a category with no best crowns nothing,
  best stock is never surplus, unusable levels and worthless lines are
  skipped, and only emptied slots count behind the money delta.
- Tooltips: no `TooltipDataProcessor` exists on the Forever branch,
  so the classic setter hooks (`SetBagItem`, `SetInventoryItem`,
  `SetHyperlink` through `hooksecurefunc`) carry the Vendor line,
  and a line already showing (ours, Auctionator's, or the client's
  own Sell Price line) suppresses it.
- Guests annotate, never decide: Syndicator feeds the scan, the
  Auctionator value appears only as audit context, quality 0 alone
  ever sells, and the same verdict coins Baganator's bags through its
  junk plugin (display only, registered through `guests.WhenLoaded`).
