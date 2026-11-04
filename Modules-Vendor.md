# Vendor module

The Forever build of the VocVendor job, rebuilt under the module
contract: the merchant visit, automated. One module, one job, one
settings page under VocUI, `/vui vendor` subcommands.

## Forever-only subset

Poor-quality junk sells the moment the merchant window opens, and
gear repairs right after, each announced with one chat line. What
stayed behind in VocVendor:

- Selling old gear, disenchanting, and expansion handling: the
  module sells junk and repairs, nothing else.
- The Sell Junk button hook: there is no button; the module is the
  automation, and audit mode is its manual form.

Defaults carry the charter's one settled exception to
confirm-the-irreversible: junk sells automatically because the
total is announced every time and audit mode (report instead of
selling) exists for the asking. Repairs draw guild funds first
when allowed, personal funds otherwise. State only under
`VocUIDB.modules.vendor`.

## Guests (presence-gated, never required)

- **Syndicator** (Baganator's backend): bag contents come through
  the core's shared inventory service (`core/Inventory.lua`,
  verified against installed Syndicator 289, see
  [API-Ledger](API-Ledger)); absent or unsettled Syndicator falls
  back to Blizzard's own container walk.
- **Auctionator**: audit mode names the auction value beside the
  vendor price, and the tooltip's Vendor line is deduped against
  Auctionator's price lines and the client's own Sell Price line,
  so an item never shows two prices for the same thing.

## Decisions kept

- Only poor quality ever sells, at any setting. The sell decision
  never depends on a guest being installed.
- Nothing acts without a merchant window open, and nothing acts in
  combat; a failed sale or repair is a quiet chat line, not an
  error.
