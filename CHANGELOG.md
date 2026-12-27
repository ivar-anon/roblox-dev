# Changelog

All notable changes to this project will be documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [SemVer](https://semver.org/).

## [0.1.5] - 2026-12-27

### Changed

- The READMEs describe how to try the plugin for one session in words, without
  commands that download and run code.

### Removed

- The icon file added in 0.1.4: the Claude directory does not accept a new image
  in an update. The listing icon is set in the developer portal instead.

## [0.1.4] - 2026-12-27

### Added

- Plugin icon.

### Changed

- The READMEs explain how to use the skills in other agents without showing a
  command that downloads and runs code, which the Claude directory flags.
  Skills, commands and the reviewer agent are the same as in 0.1.3.

## [0.1.3] - 2026-12-27

### Changed

- `main` now holds plugin content only (Markdown, JSON). The runnable example
  sources, tests, linter configs and CI moved to the `lab` branch, because the
  Claude directory accepts only documents and images.
- `SafeRemote` ships as a reference inside `roblox-security`, so Claude can
  read it on every surface, including claude.ai.
- The rate limiter in `roblox-security` uses `left` instead of `tokens`; the CI
  template no longer spells out the action's default credential input. Behavior
  is unchanged.
- READMEs state that the project is independent from Roblox and Anthropic.

## [0.1.2] - 2026-12-05

### Added

- Every `SKILL.md` now declares `name`, as the [Agent Skills](https://agentskills.io)
  spec requires, so the skills install in Codex, Cursor, Gemini CLI and other
  agents with `npx skills add ivar-anon/roblox-dev`. README documents it.
- `scripts/validate.mjs` fails when a skill's `name` is missing, does not match
  its folder, or breaks the spec's naming rules.
- Before/after demo at the top of `README.md` and `README.es.md`: an
  exploitable purchase remote next to the `SafeRemote` version, with the
  holes `roblox-security` flags.

### Changed

- `plugin.json` and `marketplace.json` link the author's GitHub profile instead
  of an email address; more discovery keywords.

## [0.1.1] - 2026-12-04

Skills re-checked against the current Roblox documentation.

### Fixed

- `roblox-datastores`: replaced the outdated "one write per key every ~6 s"
  rule with the documented per-server budgets and per-key throughput limits
  (4 MB/min write, 25 MB/min read, 30-slot throttle queue); exact value size
  limit (4,194,304 characters), experience storage quota and 50-character
  name limits; `UpdateAsync` transforms may run several times, so keep them
  free of side effects.
- `roblox-architecture`: cyclic requires hang silently in Roblox instead of
  erroring; modules are cached per Luau environment; documented
  require-by-string (`./`, `../`, `@self`, `@game`); the CollectionService
  snippet now defines `detach`.
- `roblox-security`: client-created instances arrive on the server as `nil`;
  remote tables drop functions and stringify non-string keys; `InvokeClient`
  also throws when the client errors or disconnects; added Server Authority
  mode as the opt-in fix for movement exploits.
- `roblox-performance`: `PreRender` replaces the superseded `RenderStepped`;
  Script Profiler replaces the old Script Performance panel;
  `UnreliableRemoteEvent` drops payloads over 1000 bytes; fixed a garbled
  sentence about Instance-keyed tables.
- `luau-strict-typing`: explains the old vs new type solver and which
  features need the new one; table invariance and the generic fix; corrected
  the forward-declaration shadowing symptom.
- `roblox-testing`: TestEZ is archived (Jest Lua is the maintained option);
  current Studio path for Server & Clients tests.
- `roblox-ui`: removed an unverified claim about particles inside unions.
- `setup`: tool pins updated (Rojo 7.7.1, Selene 0.33.0, StyLua 2.6.0); the
  `Types.luau` template returns a table; no unverified ProfileStore package
  name.
- `Validators.isKeyOf` is generic, so typed catalogs such as
  `{ [string]: { price: number } }` pass `--!strict`.
- `selene examples` now passes: TestEZ globals are declared in `testez.yml`
  (`std = "roblox+testez"`).

## [0.1.0] - 2026-09-10

### Added

- Seven auto-activating skills: `roblox-security`, `roblox-datastores`,
  `roblox-performance`, `luau-strict-typing`, `roblox-architecture`,
  `roblox-ui`, `roblox-testing`.
- Three commands: `/roblox-dev:setup`, `/roblox-dev:new-system`,
  `/roblox-dev:review`.
- `roblox-reviewer` read-only audit agent.
- `SafeRemote` example module with TestEZ spec.
- Structural validation script and CI (plugin structure + Selene + StyLua on
  examples).
- Bilingual documentation (English/Spanish).
