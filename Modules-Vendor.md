# Vendor module

The Forever half of the VocVendor job, rebuilt under the module
contract: poor-quality items sell the moment the merchant window
opens, gear repairs right after, each with one chat line. One
module, one job, one settings page under VocUI, `/vui vendor`
subcommands.

## What did not cross over

VocVendor also upgrades old gear, handles expansions, disenchanting,
and hooks the Sell Junk button. None of that is this module's job:
junk (quality 0, nothing else, ever) sells and gear repairs.

## The settled exception

Selling is the one irreversible action in the package, so three
things hold at once: the scan only ever admits poor quality, the
sale announces its total, and audit mode reports instead of acting
and defaults off.

## Decisions kept

- Blizzard's own bulk sale (`C_MerchantFrame.SellAllJunkItems`, the
  Sell Junk button's call) moves the junk; the total comes from the
  money delta around it. The scan still walks every bag first, so
  the sale only fires when poor-quality items were found and audit
  can show them.
- Guild funds first when in a guild and allowed, personal funds
  otherwise, one shortfall line when neither covers the bill.
- Nothing acts in combat; nothing listens past the show event.
- Tooltips: no `TooltipDataProcessor` exists on the Forever branch,
  so the classic setter hooks (`SetBagItem`, `SetInventoryItem`,
  `SetHyperlink` through `hooksecurefunc`) carry the Vendor line,
  and a line already showing (ours, Auctionator's, or the client's
  own Sell Price line) suppresses it.
- Guests annotate, never decide: Syndicator feeds the scan, the
  Auctionator value appears only as audit context, quality 0 alone
  ever sells, and the same verdict coins Baganator's bags through its
  junk plugin (display only, registered through `guests.WhenLoaded`).
