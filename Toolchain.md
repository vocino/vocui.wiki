# Toolchain

The gates that keep the repo green, and the order they run. No release
ships red, and no commit lands with any of the five failing.

## The five gates

1. `lua tests/run.lua` — headless tests with stubbed WoW APIs,
   written for Lua 5.1 (the client's dialect), passing on 5.4 as well.
   Exits non-zero on failure.
2. `luacheck .` — lint with the repo `.luacheckrc` (Lua 5.1, strict
   WoW-global allowlist; a name enters only after Forever verification).
3. `wowlua_ls check . --severity warning` — type check. The repo
   `.wowluarc.json` pins the `forever` flavor, so retail-only API use
   fails the check.
4. `stylua --check core modules tests` — formatting (`.stylua.toml`:
   two-space indents, CRLF, matching the checked-in tree).
5. `bash checks/run-all.sh .` — mechanical checks (help table, colors,
   sounds, deprecated globals, reload, trailing periods, compartment,
   wowluarc config, label case, custom fonts, stale doc pointers).

## Around the gates

- `bash tools/check-build.sh` runs before any code work, every
  session: it compares the targeted Forever build (toc interface,
  ledger build) with the live Forever build on Blizzard's UI source
  mirror. On CURRENT, proceed. On STALE, do the bump pass in
  [API-Verification](API-Verification) first. Unreachable mirror
  counts as stale for API-touching work.
- `.github/workflows/test.yml` runs the same gates in CI on every
  push and pull request: headless tests under Lua 5.1, luacheck,
  StyLua (installed via cargo), wowlua_ls, and the checks script.
- Known gaps (2026-12-10 research, not yet built): no check that the
  toc lists every core/modules Lua/XML file (a forgotten toc line is
  dead code with green CI); no check that `.luacheckrc` and
  `.wowluarc.json` allow the same names; CI floats its StyLua and
  lua-check installs while only wowlua_ls is pinned; nothing runs
  `check-build.sh` in CI and the ledger lives in the ignored wiki
  clone, so CI cannot catch a stale build. Build these before the
  next gate expansion, in that order.

## Releases

Releases are tags (Principles #22): an annotated `vMAJOR.MINOR.PATCH`
tag ships the addon through
[.github/workflows/release.yml](https://github.com/vocino/vocui/blob/main/.github/workflows/release.yml),
which re-runs the five gates and then the
[BigWigsMods packager](https://github.com/BigWigsMods/packager). The
tag name is the version verbatim: it replaces `@project-version@` in
[VocUI.toc](https://github.com/vocino/vocui/blob/main/VocUI.toc), names
the zip (`VocUI-v1.2.3.zip`), and titles the GitHub release. The
release notes are the player-facing commit subjects since the previous
tag, formatted by `tools/changelog.sh`: `feat:` commits under New,
`fix:` commits under Fixed, anything else never listed, so subjects
are written for the player. Only `v[0-9]*` tags trigger the workflow;
anything else is ignored. Cutting a tag that ships to CurseForge or
Wago names the tag explicitly first: publishing there cannot be
recalled.

Changelog posts: after the packager publishes the release, the
workflow replaces its notes with the formatter output and posts the
same text as one Discord embed (gold `ffd100`, title `VocUI vX.Y.Z`
linking the release, username VocUI). Each bullet is the commit
subject minus its prefix, first letter capitalized, no trailing
period, module-led in bold when the commit names one; over-long
posts truncate to whole bullets with a `+N more in the full
release` line, and a release with no player-facing commits posts
nothing. The webhook URL lives in the repo secret
`DISCORD_CHANGELOG_WEBHOOK` (Discord channel settings,
Integrations, Webhooks, copy URL; repo Settings, Secrets and
variables, Actions, New repository secret): empty secret skips with
a warning, a failed post warns, and neither ever fails the release.
No bot, no service, no schedule, no posting anywhere else.

Targets today: GitHub releases only. The workflow passes both the
current and the legacy token names (`CF_API_TOKEN` plus `CF_API_KEY`,
`GH_API_TOKEN` plus `GITHUB_OAUTH`) because the pinned v2 action
still reads the legacy ones — verified in its own `release.sh`
after a green-but-empty first release run. The packager skips
CurseForge while that secret is empty, so the first tags ship
GitHub-only and stay green. The
CurseForge one-time setup, when wanted: create the project on
CurseForge, store its API token as the repo secret `CF_API_TOKEN`, and
add its numeric id as `## X-Curse-Project-ID:` in the toc. No other
file changes; the next tag uploads to both.

Cutting a release, in order: all five gates green on `main`, the build
currency check current, then `git tag -a vX.Y.Z -m "vX.Y.Z"` and `git
push origin vX.Y.Z`. A red gate fails the release job before anything
ships (Principles #20).

Local dry run before the first real tag: run the five gates on
`main` plus the build check — that is everything the release job
runs before the packager step, so a green tree here means a green
release run. There is no local packager script; the zip is only
built in CI. `.release/` (ignored) is scratch space if one is ever
added. `checks/` and `tools/` are in
[.pkgmeta](https://github.com/vocino/vocui/blob/main/.pkgmeta)'s
ignore list, so dev tooling never ships to players.

Line endings are load-bearing: `.gitattributes` pins `*.lua` to CRLF
so Linux checkouts match `.stylua.toml` (`line_endings = "Windows"`)
and the format gate agrees everywhere. Shell scripts are deliberately
unpinned — GNU bash on the CI runners wants the LF it gets there.

## Lua 5.1 notes

The client runs Lua 5.1: `local` by default, no `goto`, no integer
division, `table.concat` over allocation in hot paths, `pcall`
around every risky call. Event-driven over `OnUpdate` polling;
gate protected calls on `InCombatLockdown` and defer to
`PLAYER_REGEN_ENABLED`. Details live in [Coding](Coding);
the sandbox rules in [API-Verification](API-Verification).
