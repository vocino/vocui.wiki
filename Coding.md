# Coding

How Lua is written in this package. The standard is boring Lua: a
maintainer understands the whole feature in one pass. Optimize for
that, not for the fewest lines or the cleverest architecture. When in
doubt, write the dumber version.

## Shape of the code

- `local` by default. Every helper is a `local function`; every file
  opens `local name, ns = ...`; state lives on `ns`, never on `_G`.
  The only globals are the prefixed entry points Blizzard requires
  (`VocUIDB`, `SLASH_VOCUI1/2`, the compartment functions), and
  `.luacheckrc` holds that boundary while `wowlua_ls` holds the types.
- Explicit initialization. File top level defines; it does not act.
  SavedVariables rebind on `ADDON_LOADED`, defaults fill before use,
  the settings tree builds once, and a module's job runs from its
  descriptor's init, called by the core loader inside a `pcall`,
  never as a side effect of loading.
- Event-driven updates. Register only the events a module needs;
  unregister what a disable turns off. A setting change calls the
  code it affects through the core store's change events. Nothing
  polls, and nothing ticks on `OnUpdate` to re-read state.
- Almost no framework. Straight-line code and small helpers: no OOP
  emulation, no metatable magic, no generic event bus, no vendored
  libraries. A second small function beats an abstraction, but the
  second module with the same need extracts a core service instead
  ([Principles](Principles) #11): the page builder already lives in
  core once, and the next shared read joins it there instead of being
  copied.
- Testable seams. Behavior lives behind `ns.*` functions (and module
  functions) that stubbed WoW APIs can drive from `tests/`; the
  Blizzard entry points are thin wrappers around them.
- Template order inside a file, so every file reads the same way:
  the file's descriptor or locals first, then its state, then its
  helpers, then the job, then its settings rows, then its events
  last. Core files follow the scaffold's shape (palette, chat,
  sounds, config, modules, settings, slash, main).

## Naming

- The package is `VocUI`. Every global carries the name: the
  SavedVariable is `VocUIDB`, named frames are `VocUISomething`,
  static popups are `VOCUI_SOMETHING`. Never introduce an unprefixed
  global.
- Modules are named for their job in lower case (`modules/gear/`),
  and the folder name is the module's id everywhere: descriptor,
  saved-variables section, settings page.
- Validity predicates are named `IsAvailable()` on the module, with a
  comment giving the reason for each condition they check.

## The module descriptor

The core loads modules from descriptors and from nothing else. A
module's first file defines:

- `name`: the module id (its folder name).
- `title`: the display name for the addon list.
- `toggle`: the display label for the master toggle on the module's
  section page ("Auto Consumables").
- `job`: one sentence saying what the module does; it becomes the
  job line above the toggle.
- `off`: one line saying what turning the module off means; it
  becomes the master toggle's tooltip. Every descriptor with a
  `toggle` carries one (`checks/settings-teach.sh` holds it); the
  builder's label-free fallback covers only a forgotten line.
- `default`: whether the module starts on or off for a fresh install.
- `IsAvailable()`: the validity predicate. False means the module is
  never initialized and never listed ([Principles](Principles) #12).
- `init()`: wires the module up; runs inside the core's `pcall`. A
  module's toggle fully enables or disables it: its events register
  and unregister with the toggle.
- `section`: the themed settings page the toggle lives on
  ("Action Bars"); a module with no section gets its own page.
- `opts()` / `defaults` / `RowChanged(key)`: the toggle's live
  state, its single source of truth, and its change callback, wired
  on the descriptor so the core reads them straight off the
  registry.
- `BuildPanel(page)`: retired with the per-module pages. The core
  builds the toggle straight off the descriptor; modules keep no panel code.

## Slash grammar

One slash pair serves the whole package; modules add subcommands,
never their own slash commands.

```
/vui              open the settings tree
/vui guests       list what VocUI sees beside itself
/vui config       open Settings > AddOns > VocUI
/vui help         list every subcommand
/vui <module> ... module subcommands, lower-case, case-insensitive input
```

Anything unrecognized prints help; it never performs an action, so a
typo can never toggle, sell, or equip. Toggling from the slash line
is a module convention, not a core one: the core routes /vui <module> ...
to the module, and modules that flip on words (the xp module's on
and off) parse them themselves. A module without that convention
prints its usage instead. `guests` (the integrations report),
`config`, and `help` always
exist. Help is an `ns.HELP` table, one subcommand per line, the
command padded so descriptions line up, `config` second to last and
`help` last, naming the long form: "(/vocui works too)".

## Chat voice

Chat lines go through the core chat helper (`ns.say`), which prints
the package name as a colored prefix followed by the message:

```lua
ns.PREFIX_COLOR = "ff66ccff"   -- the family color
function ns.say(msg)
  print("|c" .. ns.PREFIX_COLOR .. name .. "|r: " .. tostring(msg))
end
```

One line per event. Announce-once per session for advice that would
otherwise repeat. Lower-case first word after the prefix ("drawers rebuilt", "xp module on"). No trailing period: a chat line is a log
entry, not a sentence. Every line is a fact or a next step, never a
greeting.

## Sounds

Every toggle and every window confirms with a Blizzard sound, through
the core helper only; nothing calls `PlaySound` directly. SOUNDKIT
names first and the numeric IDs behind them, so a Blizzard rename
never silences the polish and a missing sound API never errors:

```lua
ns.SOUNDS = {
  on = { "IG_MAINMENU_OPTION_CHECKBOX_ON", 856 },
  off = { "IG_MAINMENU_OPTION_CHECKBOX_OFF", 857 },
  open = { "IG_MAINMENU_OPEN", 850 },
  close = { "IG_MAINMENU_CLOSE", 851 },
}
function ns.play(kind)
  local s = ns.SOUNDS[kind]
  if not s or type(PlaySound) ~= "function" then return end
  local id = type(SOUNDKIT) == "table" and SOUNDKIT[s[1]] or nil
  pcall(PlaySound, type(id) == "number" and id or s[2])
end
```

Toggles use `on`/`off`, windows and readouts `open`/`close`, and
slash toggles count: `/vui xp off` sounds like the checkbox it is.
A module with a sound of its own adds a key to the same table. The
four SOUNDKIT values are verified in [API-Ledger](API-Ledger).

## Settings mechanics

- One account-wide SavedVariable, `VocUIDB`: the core's options at
  the top level, each module's state under `VocUIDB.modules.<id>` and
  nowhere else.
- A `defaults` table per owner (core, each module) is the single
  source of truth. On load, missing keys are filled, and any key
  holding the wrong type is reset to its
  default. Unknown keys are left alone for forward compatibility.
- One master toggle per module, built by the core settings service
  from the descriptor and drawn by the inner `settings.BuildPage`
  through the native controls. The descriptor names the `toggle`
  label, the `job` line, and the `section` page, and wires `opts`,
  `defaults`, and `RowChanged` for the toggle.
  instead of building controls by hand.
  Registration is
  retried at `PLAYER_LOGIN` when the Settings
  API was not up at `ADDON_LOADED`, and every setting carries a
  value-changed callback so the change applies at once, with no
  reload (`checks/no-reloadui.sh` holds this).
- Row kinds pick the native control the value wants ([Craft](Craft),
  "Settings panels"): `checkbox` for a yes-or-no, `slider` with
  `min`/`max`/`step` for a number in a range, `dropdown` for one
  choice among named choices, `header` for a plain section label,
  `button` for an explicit action.
  Dropdown rows carry an `options` function or declare `choices`
  data (`{ value, label, tooltip }`); the core builds the container,
  so the control vocabulary lives in `core/` exactly once. Button rows
  carry `label`, `button`, `tooltip`, and `action`: Blizzard's own
  button control for what no value row can express, reporting the press
  through the same change callback with the action and storing nothing. A new
  module toggle uses this service from the day it lands.
- A module whose validity predicate fails adds no toggle: the core
  settings init skips it the way the loader skips initializing it,
  so an unavailable module stays hidden, never shown broken.
- One toggle per module, nothing beneath it: the state
  of the toggle is the whole interface.
  Play-time adjustments live on the slash line. The one earned
  exception is a module whose job is per-element choice
  (Conceal): its descriptor declares `rows()` and the core
  toggle builder appends them after the enabled checkbox,
  through the same BuildPage service, gated on the toggle. A row
  may name a sibling `parent` key (Conceal's hide-in-combat rows
  name their element's key): the builder chains that row's parent
  initializer to the named row, so the child renders small and
  indented under its own control; unnamed rows chain to the
  master toggle. Header rows may carry a `tooltip`, passed to the
  section-header initializer.
- Free-text options (names, keys) live on the slash line, and the
  compartment hover teaches it (`/vui help` lists the rest).
- No search or sort UI: a section holds a handful of toggles.

## Addon compartment

The package registers with Blizzard's addon compartment through the
`.toc` (`AddonCompartmentFunc`, `...OnEnter`, `...OnLeave`), so the
player finds it even without the slash command. The click opens the
settings tree (or the main window, when one exists). Hover follows
the tooltip contract in [Craft](Craft): gold title, one white line saying
what the package does, one muted line teaching the slash command.
Toggling a module applies at once through its RowChanged handler;
confirmation is the module's own chat line, if it keeps one.

## Tests and lint

- Tests are plain Lua with stubbed WoW APIs, written for Lua 5.1 (the
  client's dialect) and passing on 5.4 as well. `lua tests/run.lua`
  from the repo root exits non-zero on failure.
- `luacheck .` passes with the repo's `.luacheckrc`.
- `wowlua_ls check . --severity warning` passes. The repo's
  `.wowluarc.json` pins the `forever` flavor, so retail-only API use
  fails the check.
- `stylua --check core modules tests` passes (`.stylua.toml`: two-space
  indents, CRLF, matching the checked-in tree).
- `bash checks/run-all.sh .` passes (see `checks/`).
- No release ships red, and no commit lands with any of the five
  failing.
