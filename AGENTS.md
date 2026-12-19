# KLHThreatMeter

Vanilla WoW **1.12.1** (`## Interface: 11200`, Lua 5.0 VM) threat meter addon.
Fork of `laytya/KLHThreatMeter` under the `Rothiss` account. This is one of the
Octo WoW addons — see the root `AGENTS.md` for shared conventions (1.12 idioms,
no build/lint/CI, fork auto-sync). Do **not** modernize Lua 5.0 constructs.

## Loading / module framework

- `KLHThreatMeter.toc` is the load manifest and defines the exact load order.
  A new `Code/*.lua` file is **not loaded unless it is added to the `.toc`**.
- `Code/KTM_Core.lua` loads first and defines the `klhtm` master table.
- Every module file registers itself as `klhtm.<key>` (e.g. `mod.net`,
  `mod.out`, `mod.table`, `mod.twt`). `Core.lua` calls each module's optional
  `onload` / `onloadcomplete` / `onevent` / `onupdate` and `myevents` list.
- Reserved module keys are documented in the header comment of `KTM_Core.lua`;
  pick a new key for a new module.
- Module disabled state is checked as `isenabled ~= "false"` (string compare) —
  a boolean `false` does **not** actually disable a module.

## Version bump (3 places, keep in sync)

- `KLHThreatMeter.toc` → `## Version:`
- `Code/KTM_Core.lua` → `me.release`, `me.revision`, `me.build`
- `README.md` changelog

## Localisation

- Multi-layered tables keyed by `GetLocale()` (e.g. `enUS`, `ruRU`, `deDE`).
  New user-facing strings must be added to every `Code/Localisation/KTM_<locale>.lua`
  under `me.data[<locale>]`, not just `enUS`.

## Turtle WoW threat API

- `Code/KTM_TWT.lua` is a TWoW-specific module that reads threat via addon
  messages; it activates only when `GetBuildInfo()` build > 6000.

## Useful facts

- Slash commands: `/ktm`, `/klhtm`, `/klhthreatmeter` (`KTM_Console.lua`).
- `SavedVariablesPerCharacter: KLHTM_SavedVariables`.
- `Bindings.xml` defines the `/ktm`-related keybindings.
- No tests: verify in-game via `/reload`. `luac -p` is unreliable on 1.12 code.

## Git policy

Personal-use fork — no upstream pull requests. Never run `git commit`, `git push`,
`git pull`, `git merge`, or `git rebase`; only read-only commands (`git diff`,
`git status`, `git log`, `git show`). Upstream sync is handled by the CI
`rothiss-sync.yml` (rebase + Discord alert on conflict); leave committing/pushing
to the maintainer.

