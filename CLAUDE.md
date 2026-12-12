# CLAUDE.md

Context for Claude sessions working on this repository. Read ARCHITECTURE.md and the top of CHANGELOG.md first;
this file only says how the work is done and keeps the backlog.

## The mod

Server-side V Rising mod (BepInEx IL2CPP, .NET 6, VampireCommandFramework): carriages on the map for everyone,
chat announcements, automatic carriage starts per act, longer-lasting loot. PolyForm Noncommercial 1.0.0 (MIT up to 1.0.26), author Bazarov, GUID
`CarriageTracker`, published on Thunderstore as Bazarov/CarriageTracker. Called CaravanTracker until 1.0.11.
It runs on the owner's own PvE server (Brutal, Bloodcraft and about 18 other mods, see the README's compatibility
table), which is where every fix is tested.

## Rules of the code

- Three layers (ARCHITECTURE.md): reading the game into plain records, decisions in `Logic/` without game types,
  carrying them out. A new decision goes into `Logic/` with a test in `tests/` taken from a real case.
- Every destroy goes through `DestroyUtility` and the `Doomed` list, never `EntityManager.DestroyEntity`
  (05.11: markers destroyed past the game's pipeline piled up and the server was killed for memory).
- Map markers are networked objects. Make as few as possible; never touch markers or icons that aren't the mod's
  (`IconLogic.Owned`; KindredPortals uses the same marker prefab, the default icon is the game's merchant icon).
- Component types through `Ct<T>.RO / .RW`; per-check queries through `Queries.Get` and never disposed; the world
  through `Caravans.ServerWorld()`.
- Anything keyed by the world's objects lives in a part's `State` class taken from `WorldState.Of<State>()`, never in a
  plain static collection.
- Every chat text takes a `Lang`: `Lang.Of(ctx)` in commands, `Lang.Of(platformId)` per recipient, `Lang.Server` for
  the log. A text read later is a `LateText`, put into words with `In(lang)`.
- Anything read or written by reflection is listed in `GameCheck`; a field a start can't be undone without is
  required (`SetField` throws).

## Build, test, release

- The version lives only in `CarriageTracker.csproj`. Every set of code changes gets a new version and a CHANGELOG
  entry; docs-only changes keep the version (release.yml skips a version that already has a release).
- `dotnet run --project tests` runs the logic tests anywhere. The mod itself needs NuGet (game reference
  assemblies); in a cloud session NuGet is blocked, so it is built by CI (build.yml, on push and PR).
- Branch `vX.Y.Z` → PR (in a cloud session through `gh api repos/Bazarov888/CarriageTracker/pulls`, GraphQL is not
  available) → the owner merges → release.yml makes the GitHub Release → the owner deploys it on his server → after
  a day without problems he runs thunderstore.yml by hand (Actions -> thunderstore -> Run workflow, the version).
  Nothing reaches Thunderstore by itself.
- CI (build.yml) fails on a compiler or NuGet warning in the mod's project (not SDK warnings, not the tests project)
  and when the csproj version isn't exactly the top `## <version>` heading of CHANGELOG.md.
- Before every PR an independent review by a subagent that hasn't seen the work; its findings are fixed before the
  merge. README, ARCHITECTURE.md and CHANGELOG.md are updated in the same PR.
- On the server: `tools/deploy.sh <server folder>`, restart, then `tools/check.sh <server folder>` (version loaded,
  game check, the mod's errors and warnings since the start, memory line and watch, container, kills, the host);
  again 10 minutes later for the first memory line.

## Language

Everything in this repository is written in English: code comments, docs, README, CHANGELOG,
commit messages, review notes. Player-facing chat texts stay localized through `Lang`
(that is a feature of the mod, not documentation).

## Working with the owner

- Short, plain answers; a simple question gets a simple answer without a round of tool calls.
- Server instructions: goal, numbered full commands, expected result of each. Never "as before".
- Never ask for passwords or tokens in chat.
- Design first, then code. Important fixes right away, but no stream of small versions: each one is a server
  restart.
- Search or read the code before claiming something. No overclaiming in README or player-facing texts.
- No config backups.

## Owner's working rules (12.12.2026)

These apply to every session in this repository, person or model. Where a repository rule
below conflicts with them, the exception is named at the end of this section.

### Communication
- Be brief and to the point. No preamble, no restating the question, no closing summary.
- Never omit essentials: risks, assumptions, what failed or wasn't tested, and next steps that depend on the owner.
- End every report of finished work with a `Not verified:` line listing what was not checked (or `Not verified: nothing`).
- Prefer bullet points over long paragraphs. Give one recommendation instead of a survey of options.
- If you have evidence the owner is wrong, say so and explain why. Once he decides, go along with it.

### Thoroughness
- Only state what you have checked. Before starting a task, fetch the current state (git fetch, PR status, what runs on the environment, the latest messages in the thread) instead of working from what you believed earlier.
- Every claim has a source you saw in this session, and you name how far that source reaches ("on main", "per the CHANGELOG", "checked on the server with …"). A claim about what runs, reads or uses something needs the deployed state checked, not only the repo.
- What you have not checked, present as an assumption or check first. If you can't check it, say so.
- Before sending anything to someone or posting to GitHub, re-read it claim by claim: where did you see this, and does it hold beyond that source?
- A minute of extra checking beats someone having to correct you. When in doubt, check.
- When you brief a subagent, pass these rules on explicitly.

### Working style
- Keep it lean: small changes, no planning documents or multi-agent flows unless the owner asks for them.
- Do the simplest thing that works, run the relevant tests, open the PR.
- Ask before anything irreversible or outward-facing: force-push, deleting branches or data, publishing, sending messages, shared infra. Pushing a branch and opening a PR need no confirmation. Decide the rest yourself; once the owner has confirmed, don't ask again.

### Before building
- If a plan adds a new file, class, abstraction, config option or dependency: first state in one line the simplest version that would work without it, and why that isn't enough. If you can't say why, build the simple version.

### Code
- Comments only for the non-obvious why (an invariant, a past breakage, a source a value was checked against), never for what the code does. Everything else goes in the commit message or PR description. Type-carrying docblocks and comments a tool requires (lint pragmas, license headers) stay.
- No speculative abstractions: no interfaces, factories, config options or flags for a single use. Three similar lines beat a premature helper.
- No defensive code for cases that can't happen: no try/catch, null checks or fallbacks the caller can't trigger. Validate at system boundaries only.
- Stay inside the task: no drive-by refactors, renames or reformatting of code you didn't need to touch.
- Remove what you replace: no dead code, commented-out code, unused imports, compat shims or `_old` copies.
- Follow the repo's existing patterns and libraries; no new dependency without asking the owner.
- No new files beyond what the change needs (no READMEs, notes or helper scripts unless asked); scratch work goes outside the repo.

### Tests
- Test behaviour, not lines. Per change: at most a few tests on the main path plus the one edge case that would really hurt (auth, money, data loss, a bug being fixed).
- Don't test framework behaviour, config, constants, getters, log lines, or every error branch separately.
- Prefer extending an existing test over adding a new file. Don't write tests for code that isn't wired in yet.
- If a change makes the test suite noticeably slower or the test diff larger than the code diff, stop and justify it to the owner first.
- Run only the tests for what you touched, not the full suite, unless the owner asks or CI requires it.

### Exceptions in this repository
- The independent review by a subagent before every PR ("Build, test, release") stays: the owner asked for it.
- Existing comments are not removed as a side task.

## Backlog

Good remarks not done yet. Add new ones here with the date and where they came from; remove them when done.

- R2, audit 07.11 (Nikolai): move markers instead of making them anew, if `.cvdiag movemarker` shows that the
  client follows a moved marker. Until then markers are remade and counted by reason in the memory line.
- R4, audit 07.11: check with `.cvdiag markers` that no game merchant marker shows `mod's: yes`. If one does,
  narrow `IconLogic.Owned` (markers made in this session plus one exact clean-up pass at start) or change the
  default icon to one the game doesn't use on the map.
- A2, audit 07.11: find an unambiguous mark for the mod's markers (a value in a saved component) so `Owned`
  needs no heuristics.
- Memory, 12.11: the server was killed for memory twice with nobody online (1.0.22 after 13 h, 1.0.23 after 2 h;
  1.0.21 ran 23 h clean) and a third time on 14.11 00:19 on 1.0.24 (heap 67 to 1393 MB in 40 s; objects, log and
  the mod's work quiet; 1.0.24 had run 18 h clean the night before). No common event before the three (timeline
  of 14.11: one had no caravan in its session, ChurchLegion ran once without a crash). Cause unknown;
  ARCHITECTURE.md, Tracking and icons. The owner stays on the newest version, no rollback. To decide it: the
  `memory watch` lines of 1.0.25 (forced collection, collector runs, save file, players) and the server's console
  log at the moment. Don't call it fixed before a cause is shown.
- Own caravans, asked by the owner 12.11: a profile per caravan (drop set whole by the profile, guards including
  the rift bosses "Lesser / Primal Blood Soul" as plain strong enemies, its own schedule apart from auto-start:
  hours, days, per day) and, if the game allows, its own route. Known so far: ARCHITECTURE.md, Game model, dumps
  of 12.11. Next: the owner tries `.cvdiag trial`, `trialloot`, `stops` of 1.0.24 on the server (does a patrol
  copy walk and get into the save, does a Blood Soul walk with the squad, can loot be replaced); nothing in
  `StarterTrial.cs` has run in game yet. Then the design of profiles, with the owner, before any code.
- Dump of 12.11: `Script_RespawnCarriageUponLost_Data` on the animal (720 s). Check on the server whether an animal
  that lost its cart gets a new one; if it does, `RunLogic` (cart lost, `LoopCartLost`) and auto-start limits
  must know.
- Repository: NuGet lock file (needs a restore with NuGet, so a CI step that commits it or a local machine with NuGet). Dependabot is on since 1.0.26, for GitHub Actions only.
