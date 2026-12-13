# Craft

How VocUI looks, feels, and behaves at the level of the hand: the
style paradigms every module follows when it builds a window, a
settings page, a tooltip, or a sound.

The standard, in one sentence: respect the player's attention.
Nothing loads unneeded, nothing shows broken, nothing is silent when
it should confirm, and nothing requires configuration that a good
default could replace.

## Where this comes from

This page distills the Voc family's craft sources into the copy this
repo works from: the family's visual identity spec and
its craft study of Peterodox's addons (Plumber, Narcissus,
DialogueUI). The paradigms are his and the family's; the code here is
original and built on Blizzard's own textures. Plumber is GPL and
nothing is copied from it: emulate the approach, never the code or
the art.

This page is the wiki's own now. It was distilled once, at setup,
and it evolves here from what ships in this package; nothing outside
the wiki is consulted for craft. Before UI work, this page is what
an agent reads; Principles #16 points here.

## The look

**Blizzard-native is technique, not art.** Windows are built on
Blizzard's 9-slice backdrops and textures, snapped to the pixel grid,
corners crisp at any size. A frame looks like it belongs in the game
when it is constructed the way Blizzard constructs frames. Never draw
a custom border when a Blizzard one exists. Never ship a custom font;
use Blizzard font objects, and keep the 1-pixel text shadow on every
string.

**A tiny palette, used semantically.** Defined once in
`core/Palette.lua`, referenced by name, never written as a hex value
at a call site:

| Token | Value | Role |
| --- | --- | --- |
| gold | `1, 0.82, 0` (`ffd100`) | titles on windows the addon builds, emphasis, the one accent per screen; never in the settings tree |
| text | `1, 1, 1` | body text |
| muted | `0.5, 0.5, 0.5` | secondary text, hints, timestamps |
| red | `0.9, 0.3, 0.25` | warnings and restriction lines only |
| green | `0.25, 0.9, 0.35` | valid state only |
| rest | `0.3, 0.6, 1` | rested reach over the bar fill |
| quest | `1, 0.7, 0.15` | banked quest XP over the bar fill |

Red and green appear only for state. When red appears it means
something, because it almost never appears. Panels are dark and
textured, never flat fills. If a screen has two gold elements
competing, one of them is wrong. Data colors a module owns (item
quality, verdicts) live in the same palette table.

**Type levels depend on the surface.** On windows the addon builds
itself: gold title (one per panel, names the thing), white body (the
working text), gray hint (secondary info). In the settings tree
there are no gold titles at all: section headers are white and large
(`GameFontHighlightLarge`), option rows are white (`GameFontNormal`),
child rows are white and small (`GameFontNormalSmall`), and disabled
rows are gray (`GRAY_FONT_COLOR`) and desaturated. Option text is
never yellow and never gold: nothing in Gameplay, Accessibility, or
System paints it warm. Never skip a level. Size and weight do the
structural work; color does the emphasis, and in options the client
owns every size and every color.

**Information order, on every screen.** The answer first, supporting
context second, actions third, configuration last. Summary first,
detail on hover or click. A screen that shows everything at once has
no hierarchy. In the settings tree this is why module pages lead with
what the module does, not with its options.

**Panel construction.** One padding rhythm, and it is the engine's:
rows 280 by 26, section headers 45 tall, one 15-pixel indent step,
row text at indent plus 37 with the right edge at center minus 85.
Related controls sit closer than unrelated ones. Section headers are
bare large text, never boxes and never plaques. Disabled controls
desaturate; they never just dim.

**One icon.** The package has one medallion identity: a circular gold
emblem on a dark field, one glyph, readable at 32 pixels. Until the
medallion ships, the toc points at a stock game icon as a
placeholder, so the addon list and the compartment read as intended.

## The feel

**Every interaction confirms.** A Blizzard sound on every meaningful
interaction, SOUNDKIT names first and numeric IDs behind them, so a
Blizzard rename never silences the polish:

| Kind | Sound | ID |
| --- | --- | --- |
| toggle on | `IG_MAINMENU_OPTION_CHECKBOX_ON` | 856 |
| toggle off | `IG_MAINMENU_OPTION_CHECKBOX_OFF` | 857 |
| window open | `IG_MAINMENU_OPEN` | 850 |
| window close | `IG_MAINMENU_CLOSE` | 851 |

Toggles use the checkbox pair, windows use open and close, and slash
toggles count: `/vui` flipping a module sounds like the checkbox it
is. Buttons on stock templates play nothing until the addon hooks
their click; hook them. Nothing calls `PlaySound` directly; the core
sound helper is the only route.

**Hover is a contract.** Every toggle and control the addon builds
itself shows a GameTooltip: gold title, one white line saying what
it does, and a red restriction line when it cannot work right now
("does not work in instances"). Settings rows are the exception:
they pass plain strings to the native controls and the client
renders the tooltip itself (white title, white body, through
`Settings.InitTooltip`). Tooltips never fire mid-drag; the hover
handler checks `IsMouseButtonDown()` first. Anything longer than two
lines lives in an inline detail region beside the control, never in
the tooltip.

**Motion is subtle.** Panels fade or scale in; nothing pops.

**Chat voice.** One line per event through the core chat helper:
the addon name as a colored prefix, a lower-case first word, a fact
or a next step, no trailing period. Announces what it did and stays
quiet otherwise.

## The paradigms

Distilled from the Plumber study and the family skill, stated as
rules for this package:

1. **Settings are data, applied live.** One master toggle per
   module, declared on the descriptor, never hand-built frames per
   option. The core store broadcasts a change event per
   key; modules react to the event. Nothing polls, nothing needs a
   reload.
2. **Defaults are the onboarding.** There is no first-run wizard.
   Pick defaults as if the settings page will never be opened.
   (Not yet built, 2026-12-11: the announce line, the "New" tag with
   its 7-day expiry, and the core denylist for modules that must not
   auto-enable. New modules currently ship silent. Build the
   mechanism or strike this note; until then the code is the truth
   here.)
3. **Modules self-register and fail alone.** A module's descriptor
   carries its toggle, and toggling fully enables or disables it:
   its events register and unregister with it. Init runs inside a
   protected call, so one broken module reports and the rest of the
   package never notices.
4. **Unavailable is a designed state.** A module declares its
   validity conditions. What cannot work now is hidden or disabled
   with the reason on the row, never shown broken. If the UI must
   disappear (a countdown, a queue popup), it restores itself
   afterward. The player is never left blind or staring at an error.
5. **Heavy things load on demand.** Login stays light. A module with
   a rare, expensive trigger gates its heavy code behind the event
   that defines the situation, not behind startup.
6. **Retired in public, with reasons.** Removed code stays as a
   comment with its reason attached ("fixed by Blizzard in the
   Forever launch build"). The no decisions are documented where the
   next reader will find them, so a settled bad idea is not re-added.
7. **Read Blizzard's source, not only the docs.** The API docs say
   what a function should do; Blizzard's UI source says what it
   does. When a Forever quirk forces a workaround, the workaround
   lives in one clearly named place, never sprinkled through a
   module's logic.
8. **Zero dependencies.** No libraries folder, nothing vendored
   without its license and attribution in the file. Other addons are
   guests: detected, integrated with softly, degraded silently.

## Settings panels

One anatomy for every section page, so stepping through the tree
never means learning a new layout. Each module's job stated in one
line, its master toggle beneath it, toggles in registration order.
Every toggle carries a tooltip that says what turning it off means.
Two section pages feel like two rooms in the same house: the same
parent, the same order, the same controls.

The toggle is the whole interface. There are no per-module option
rows: behavior ships as opinionated defaults, and the pane holds
only the switches that turn modules off. The one earned exception
is a module whose job is per-element choice (Conceal): its rows
sit beneath its master toggle, built by the same core service,
and its section page holds that module alone. A section page with one
module holds one toggle; Action Bars holds Drawers and Auto
Consumables, Gear holds Auto Ammo, Leveling holds the XP Bar.

Native UI wherever possible. Pages are built from the client
Settings interface's own controls and layout, never hand-drawn
widgets that imitate them.

Every toggle gets the control its value wants: a yes-or-no is a
checkbox. (The core service still owns the full control vocabulary
— `checkbox`, `slider`, `dropdown`, `header`, `button` — rendered
through the native controls, covered by headless tests, ready when
a play-time adjustment earns its place. Today no section page uses
more than the checkbox.)

Behavior is part of the standard. An unavailable module adds no
toggle at all: unavailable is a designed state, hidden rather than
shown broken. Changing a setting applies live, with no reload.

Grouping is spacing and type, never boxes. Sizes and rhythm are
the engine's, not ours: uniform rows, one indent step, the client's
own fonts. The standard works with them, never against them.
Nothing draws a box around a group, ever. Pages hold headers,
controls, and read-only status rows: a header always precedes its
rows, status rows reuse VocUI's sized row template
(`core/StatusRow.xml`, inheriting Blizzard's own
`SettingsListElementTemplate` unchanged with the control-row size
only) with no control attached, and nothing stacks bare. The bare
template carries no size, so its frames get a zero extent and never
paint. The full status list also lives
on the slash line (`/vui guests`), which is the surface that owns
lists.

Two type levels in the content area, never more. Job lines are the
loud voice, rendered through the native section-header control
(white and large); toggle labels are the quiet one, rendered through
the native row control (white). The addon name and
the category live in the chrome (window title, nav tree), never
repeated in content, so the eye parses at most two levels at once.
No custom fonts anywhere: no font files, no hand-set sizes, no warm
text anywhere (rows are never yellow, never gold), and the settings
service sets no font and no color of its own -- a check holds the
boundary. If a play-time adjustment ever earns child rows, they
arrive small and indented through the parent initializer, the
client's own pattern.

The left edge stays scannable. Every toggle label starts on the same
edge. Deeper nesting is a shape the layout cannot draw: it becomes
a new section instead.

Labels are actions. Short, sentence case, high contrast against the
row. No all-caps labels, ever.

Help sits second. The tooltip says what turning off means in a line
or two, never repeating the label, and it never shouts: no bold, no
caps. The row passes plain strings; the client colors the tooltip.
Each module writes that line once, as the descriptor's `off` field;
the builder reads it for the master toggle and falls back to a
label-free generic only when a descriptor forgets (`checks/settings-teach.sh`
holds the field). Child rows name their parent row (`parent` in the
row data): the builder chains the parent initializer to it, so the
child arrives small and indented under its own control (Conceal's
hide-in-combat rows under their element), never hanging off the
master toggle at full size.

Controls stay quiet. Toggles already pull the eye; text never
competes with them.

Two levels and stop: every section page hangs straight under VocUI,
so the tree reads VocUI, then the section, and stops.

## Anti-patterns

These never ship, no matter how modern they look elsewhere:

- Flat web-style panels with no texture.
- Custom fonts, or text without its 1-pixel shadow.
- Rainbow colors; gold is the only warm accent.
- Silent buttons or toggles.
- Config-first screens that bury the answer below the options.
- A hex color written at a call site.
- One-off visual inventions per module or per screen. If it is not
  in this page, it does not go in until this page says it can.

## Applying this page

Read it before any UI, settings, tooltip, sound, or visual-polish
work on any module, and review against it before calling that work
done. Where a rule here can be checked mechanically, a script in
`checks/` checks it; run `bash checks/run-all.sh .` before committing.
