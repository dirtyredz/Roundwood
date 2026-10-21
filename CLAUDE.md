# CLAUDE.md - working on Roundwood

Standalone mod repo inside the `minecraft-mods` workspace (see `../../CLAUDE.md`). Orientation:
[README.md](README.md), [STRUCTURE.md](STRUCTURE.md), [docs/](docs/).

- **Commit identity:** `dirtyredz <7119499+dirtyredz@users.noreply.github.com>`.
- **Headless only.** Never run `runClient`. Verification is `node tools/generate-textures.mjs`, `runData`, `test build`,
  `runGameTestServer`, `git diff --check`, and `..\..\tools\sync-mod-files.ps1 -Check` from the
  workspace. The owner checks visuals and client behaviour in game.
- **Generated resources are source.** Change a provider, run `./gradlew runData`, commit the
  regenerated `src/generated/resources/` with the code. Never hand-edit generated JSON.
- **One catalogue.** Add or change finishes and frame materials only in `variant/FinishCatalog`;
  update the independent lists in the `data/` tests (`GeneratedResourcesTest`, `ModelExpectations`,
  `GeneratedTexturesTest`) to match. The texture generator's palettes (`tools/textures/palettes.mjs`)
  are artwork keyed by those ids, not a second catalogue: a new id needs a palette entry and a
  regenerated texture (`node tools/generate-textures.mjs`), and the texture test fails until it has one.
- **Layout:** every source and resource directory is declared in STRUCTURE.md `## Layout`. GameTests
  stay in `src/gameTest/`, unit tests in `src/test/`, generators in `tools/`.
- **Version** lives only in `gradle.properties` (`mod_version`).
- Shared files (wrapper, `.gitattributes`, `.gitignore`) come from `../../tools/mod-template/`;
  never edit them here.
- **Showcase rule:** every new block or feature adds or updates its section in `showcase/`
  (`ShowcaseSections` is the registry; `/roundwood showcase` builds them all), plus the matching
  check in `ShowcaseGameTests`.
