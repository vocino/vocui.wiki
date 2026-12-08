# Principles

The charter: every decision in VocUI resolves to whether it serves
how this player plays. Principles are numbered and never renumbered.
They live here now (moved from `README.md` 2026-11-03 so the whole
charter sits in one place with no duplication); the repo `README.md`
keeps the player's profile and the package status, and points here.

## Product principles

1. **Audience of one.** Every decision resolves to one question: does
   this serve how this player plays? "Other players might want" is
   never a reason to build, keep, or complicate anything.
2. **Forever only.** Design against Forever's actual systems: its
   classes, camping, the Legacy system, dual specialization at 40, its
   professions and its economy. Never import a retail assumption.
   Retail features that do not exist here stay absent, and Forever
   features with no retail analogue get designs of their own.
3. **Follow the current game.** The roadmap is whatever the player is
   doing this season. When his goals move from leveling to endgame, the
   modules follow. Nothing is built ahead of the habit it serves.
4. **Answers first, attention last.** Screens and readouts order
   information the family way: the answer first, supporting context
   second, actions third, configuration last. Nothing acts in combat,
   nothing spams at login, nothing pops up uninvited.
5. **Beside the second screen, not instead of it.** Planning lives on
   wow.vocino.com. VocUI handles the decisions that happen at the
   keyboard, in the moment, and stays out of the planning surface's
   way. The two never duplicate each other.
6. **Automate the reversible, confirm the irreversible.** Equipping,
   sorting, and reporting may run on their own and announce themselves.
   Destroying, selling, mailing, or spending always asks first.
7. **Guests, not dependencies.** The player's other addons (guide,
   bags, waypoint, and the four Voc family addons) are welcome and
   integrated with softly when present. VocUI requires none of them and
   degrades silently when any of them is absent or broken.
8. **Modules earn their place in play.** A module that stops being
   used gets removed, and the removal is recorded here with its reason.
   Scope discipline applies to the whole package, not only to code.

## Architecture principles

9. **A small core, many modules.** The core does five things only:
   load modules, hold settings, provide the shared palette and sounds,
   route the slash command, and print chat. Everything a player would
   recognize as a feature is a module.
10. **Modules are self-contained.** A module is a folder with a small
    descriptor (name, job in one sentence, toggle, validity check), its
    own files, and its own section of the settings store. It registers
    itself; the core never reaches inside it.
11. **Modules meet only at the core.** No module calls another module.
    Shared needs become core services or stay duplicated in the small.
    Deleting a module means deleting its folder and its descriptor
    line; nothing else references it.
12. **One broken module never breaks the package.** Modules initialize
    inside protected calls. A module that cannot work in the current
    situation is never initialized and never listed: unavailable is a
    designed state, hidden rather than shown broken. Each validity
    check is a named predicate with a comment giving its reason.
13. **Boring Lua.** Local by default, state on the namespace, never on
    globals the prefix does not own. File top levels define; they do
    not act. Updates are event-driven; nothing polls and nothing ticks
    to re-read state. The cleanest module is the one a maintainer can
    understand in one pass.
14. **Settings are data, applied live.** Options are declarative
    tables. A central store broadcasts changes; modules subscribe.
    Changing a setting takes effect immediately, with no reload. The
    settings live in one tree (principle 24): a single parent category
    for the package, one page per module under it.
15. **Defaults are the product.** Because there is one player, defaults
    carry the design. A module ships already set up the way he plays;
    settings exist mainly to turn modules off, not to configure them
    into usefulness. If a module needs explaining, simplify the module.

## Craft principles

16. **The family look and feel.** VocUI inherits the Voc family's craft
    whole: the palette defined once and referenced by name, Blizzard
    panels and font objects, a sound confirming every meaningful
    interaction, the family chat voice (one line, a fact or a next
    step, no trailing period). The paradigms live in this wiki, in
    [Craft](Craft), and they are this wiki's own: they were distilled from
    the Voc family's craft at the start, and they evolve here, in
    this page, from what ships in this package.
17. **Stock first.** Default chrome is Blizzard's own, so the package
    looks native beside the game's windows. Custom visuals are spent
    only where the game's own cannot say the thing.
18. **Designed for the next developer.** Modules are documented at the
    descriptor, public functions say what they do, and the layout below
    stays accurate. The next developer is usually the same player and
    an agent with this README open; both should be able to extend a
    module without reading anyone's mind.

## Engineering principles

19. **Verify the API on the Forever branch.** Code targets the build
    in the Forever client's `## Interface:`. Every API fact is checked
    against Blizzard's own documentation and UI source for that build
    (the `forever` branch of the UI source mirror), in the order
    [API-Verification](API-Verification) prescribes, and the verdict is recorded in
    [API-Ledger](API-Ledger). Wikis and memory are leads to confirm,
    never sources. Every global the code reads is listed in the lint
    allowlist, added only after verification. And the check runs
    before coding starts, not after something breaks: the build this
    repo targets is confirmed current against the mirror at the start
    of every coding session (`tools/check-build.sh`), and a moved
    build triggers the re-verification pass before any feature code.
20. **Headless tests, always green.** Module logic lives behind
    functions that stubbed WoW APIs can drive. No release ships with a
    failing test, a lint error, or a type error.
21. **Debug with the community's tools.** !BugGrabber captures errors
    and BugSack shows them in game; the development loop reads the
    saved error file directly after a reproduction and a `/reload`.
22. **Releases are tags.** Versioning is semantic and tag-driven, and
    commit subjects are the changelog: `feat:`, `fix:`, `docs:`,
    `chore:`, written so the player can read what changed and why.

## Cohesion principles

23. **One package, one system.** The modules are not separate addons
    sharing a folder. They are one product: one install, one update,
    one entry point, one settings home, one visual and sound language.
    The test is feel: using two modules back to back, the player
    cannot tell where one ends and the other begins. Integration is
    the reason this package exists; the family is where independence
    lives.
24. **The settings tree is the map of the package.** The core
    registers one parent category, VocUI, in the game's addon
    settings. Every module owns one page under it, a subcategory named
    for its job, holding only that module's options, in the tree the
    player expands to browse what the package does. A module never
    registers a top-level category of its own, and a module with
    nothing to configure still gets a page: its toggle, and one line
    saying what it does.
    Blank future areas frame the native subgroups (Interface, Action
    Bars, Combat, Social, Nameplates): each holds its purpose line plus
    the empty line while it has no modules, and a module building
    on an area nests its own page under that area's section, so the tree reads VocUI, then the area, then the module. A module with several option groups hangs one sub-page per group beneath its own page (Auto Consumables sets the shape: explainer plus one page per macro), so the tree keeps reading down, never sideways.
25. **Adding a module is a procedure, not an improvisation.** The
    steps live in AGENTS.md and are followed exactly, in order, every
    time: folder, descriptor, toc lines, settings page, tests, status
    line. When a module needs a shape the procedure does not cover,
    the procedure grows in the same commit, so the second module of
    that kind is never improvised either.

## The module contract

Every module takes the same shape, so the system stays one system as
it grows:

- **Folder:** `modules/<job>/`, named for the job in lower case. The
  descriptor file loads first; the rest of the module follows it.
- **Descriptor:** a small table naming the module: its id (the folder
  name), its title, its job in one sentence, whether it defaults on
  or off, its validity predicate, and its init function. The core
  loads modules from their descriptors and from nothing else.
- **State:** a module reads and writes only its own section of the
  saved variables, `VocUIDB.modules.<id>`. It touches no other
  module's state and keeps no state anywhere else.
- **Settings:** the module asks the core for its page in the settings
  tree (principle 24) and fills it with declarative option rows. The
  core owns the parent category and the store; the module owns its
  rows. New pages conform to the settings standard ([Craft](Craft),
  "Settings panels") from the day the module lands.
- **Load order:** core files first in `VocUI.toc`, then modules in
  alphabetical order by folder. A module's init runs inside a
  protected call from the core loader (principle 12).
- **Neighbors:** a module may react to core broadcasts (a setting
  changed, the player entered the world) and may call core services.
  It never calls another module (principle 11). Two modules that need
  the same fact get it from the core or compute it in the small, each
  for itself. The second module with a need the first met for itself
  moves that need to a core service and migrates the first to it; a
  new module surveys core/ before writing logic, so shared systems
  stay shared instead of rebuilt.

The worked example to hold in mind: the gear system from VocGear,
auto-equipping upgrades, now lives here as the gear module,
same job, rebuilt under this contract so it sits in
the tree beside everything else. Only its Forever behavior came
across: item level decides (Pawn has no Forever build), and its
Retail-only parts (the Pawn scales and margin, the Great Vault
helper) stayed behind in VocGear.

## Deliberate breaks from the Voc family

VocUI is a sibling of the four family addons, not a fifth member, and
it breaks two family rules on purpose:

- **One job per addon** becomes one job per module. The family stays
  tiny and independent; this package is where integration is allowed
  to live, and the modularity principles above are what keep that from
  becoming a tangle.
- **Every version of the game** becomes Forever only (principle 2).
  The family keeps shipping dual clients; VocUI spends all of its
  effort on the one client its player is playing.

Everything else the family holds (naming, slash grammar, chat voice,
sounds, palette, settings mechanics) was brought into this repo when
it was set up, so the wiki stands on its own: [Craft](Craft) carries the
look and feel, [Coding](Coding) carries the mechanics, [API-Verification](API-Verification)
and [API-Ledger](API-Ledger) carry the API discipline, and the repo `checks/`
carries the enforcement. Nothing outside this wiki is consulted on
how to build it (Blizzard's own sources remain the API authority).
The family and this package evolve separately from here;
where they later disagree, each is right in its own house.

The graduation path runs the other way: when a module proves useful
enough to stand alone for other players, it graduates into a family
addon of its own, with its own repo, and leaves VocUI behind.

The absorption path runs this way: when the player wants a family
addon's job inside the one system, the job is re-implemented as a
module under the contract above. The family original stays
independent and unchanged; the module is a sibling implementation
for one player's package, not a replacement.

## Repository layout

```
VocUI/
  VocUI.toc           Forever client metadata (Interface 16001)
  core/               loader, settings store and page builder, shared reads
                      (combat, guest presence, bag walk), guest services
                      (Syndicator inventory, Auctionator prices), palette,
                      sounds, chat, slash
  modules/            one folder per module, descriptor first
  tests/              headless tests for core and modules
  README.md           the constitution (charter kept in this wiki)
  wiki/               this wiki (Principles, Craft, Coding, API pages;
                      a separate clone of vocui.wiki, ignored by the repo)
  checks/             the mechanical checks (bash checks/run-all.sh .)
  tools/              check-build.sh, the build-currency gate
  AGENTS.md           contributor map for agents
  LICENSE             MIT
```

Naming follows the family: the package is `VocUI`, its saved variables
are `VocUIDB`, its slash commands are `/vui` and `/vocui`, and every
global it owns carries the `VocUI` prefix. Module folders are named for
their job in lower case.

## How this document evolves

Principles are numbered and never renumbered. A principle changes by
editing this page in the same wiki commit as the work that motivates the
change, with the reason in the commit. A retired principle is marked
retired, with the date and the lesson, not deleted: the paper trail is
part of the design. When a principle and the code disagree, the code is
wrong until this page says otherwise.