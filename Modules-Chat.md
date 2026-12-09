# Chat module

Graduated 2026-11-09: this module now stands alone as VocSpeak
(`D:\Code\vocspeak`), a Forever-only addon with the same engine, the
same dialect tables, and its own settings page, slash (`/vs`), and
saved variables (`VocSpeakDB`). The pages below describe the design
the graduate carries over; the live code is in the VocSpeak repo, and
the `C_ChatInfo.SendChatMessage` ledger row moved with it. (The name
is back in this repo's ledger since, for a different job: the xp
module routes ding copies through it, verified on the Forever
branch in the xp section.)

The Forever half of the Dwarvenizer/Trollizer job, rebuilt under the
module contract: outgoing chat passes through a wrapper on the
documented send call that rewrites it in a dwarven or troll dialect
before it crosses, with a chance slider, say/yell toggles, and the
(( escape hatch. One module, one job, one settings page under VocUI,
`/vui chat` subcommands.

## What did not cross over

The 2007 bare-global hook could not survive the move: the
`SendChatMessage` global exists on Forever only behind Blizzard's
`loadDeprecationFallbacks` shim, while the stock edit box sends
through `C_ChatInfo.SendChatMessage` directly, so hooking the global
would miss every typed line. The wrapper sits on the documented call
instead, which is also why replacement chat frames need no
integration: Chattynator replaces the frame, and every frame still
sends through the same call (recorded 2026-11-04: Chattynator needs
nothing).

Per-character settings stayed behind: state lives once under
`VocUIDB.modules.chat`, so one dialect serves the warband until the
slash switches it, exactly the original's dwarf/troll switch. The
login `math.randomseed` stayed behind too: the client seeds itself,
and the package never disturbs shared randomness.

The `@` suffix never gated anything in the 1.10 source (its
two-byte gate could never match the one-byte marker) and only
stripped, so it is dropped with identical output.

## Decisions kept

- Two dialect tables in the original order, phrase pass then word
  pass, with the same guards: all-caps stays untouched, `^`-anchored
  rules skip after an apostrophe ending, phrases need surrounding
  spaces.
- Flavor replacements thin out below chance 10 at chance times 10;
  unmarked words always apply; chance 0 and an unknown dialect pass
  everything through silently.
- Hyperlinks shelter behind placeholders and come back
  byte-identical, non-greedy so two links and the text between them
  survive.
- Say and yell only: every other type passes through untouched.
  Whispers, guild, party, raid, and numbered channels never change,
  and the removed toggles have no code path left to flip.
- The wrapper fails open: a mangling error sends the untouched line,
  and unhooking restores exactly the call that was there.
- The module never sends, only rewrites, so the blocked-send lesson
  from the removed guild post does not apply: every send stays the
  player's own.

## Voice rebuild

The 2007 word lists were a mix of Scots shape, London slang, and
generic contractions with no consistent voice, plus entries that
mangled innocent words (`offer` through `ffe`, `knows` through
`ows`, `awesome` through `some`) and one that replaced the digit 1.
Deep research (dwarf and troll agents against lore sources, a critic,
engine-executed vectors) rebuilt both tables in the Ironforge
register (Brann, Muradin, Falstad: `cannae`, `dinnae`, `ken`,
`aye`, `lass`/`lad`, `wee`, `tae`) and the Darkspear register
(Vol'jin, Sen'jin, Rokhan: `mon`, `ya`, `dis`/`de`, `be`, `brudda`,
`tank ya`, loa lines), cutting the wrong-family filler and anchoring
the loose words that ate substrings (`boy`, `girl`, `that`,
`thanked`). Ordering hazards found by execution survive as table order:
`^hell`/`^him` before `^he`, `^thanks`/`^thank` before `^tha(%w+)`,
`^brother$` before `other`.
Twenty-seven voice vectors pin the rebuild in the headless suite.
