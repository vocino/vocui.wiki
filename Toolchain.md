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
   wowluarc config).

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

## Lua 5.1 notes

The client runs Lua 5.1: `local` by default, no `goto`, no integer
division, `table.concat` over allocation in hot paths, `pcall`
around every risky call. Event-driven over `OnUpdate` polling;
gate protected calls on `InCombatLockdown` and defer to
`PLAYER_REGEN_ENABLED`. Details live in [Coding](Coding);
the sandbox rules in [API-Verification](API-Verification).
