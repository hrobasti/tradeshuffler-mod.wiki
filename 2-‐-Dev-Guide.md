# Developer Guide

This guide targets contributors who build, extend, or review TradeShuffler.

## 1. Repository layout

```text
tradeshuffler-mod/
├─ common/      # loader-neutral logic: client/server config models and stores, facades, i18n, update service (no Minecraft classes)
├─ shared/      # Minecraft-dependent runtime for both sides (server services, client screen logic, payloads, mixins, textures), bundled into both loader jars
├─ fabric/      # Fabric entrypoints (common + client) and loader glue
├─ neoforge/    # NeoForge entrypoints (common + client) and loader glue
├─ config/      # matrix-targets.json (versions SSOT), mod.properties (mod id/name/group)
├─ gradle/      # wrapper + shared build scripts (matrix defaults, Java conventions, mod info, TurtleLib dependency)
├─ settings.gradle, build.gradle, gradlew   # standalone build + repo-level tasks
├─ version.properties                       # mod version + required TurtleLib version
├─ update-sources.properties
└─ README.md
```

Base package: `net.kroet.tradeshuffler`. Mod id: `tradeshuffler`.

TradeShuffler depends on [TurtleLib](https://github.com/hrobasti/turtle-lib-mod). It compiles against the TurtleLib core jar attached to the TurtleLib GitHub release, whose version is `turtlelib_dependency_version` in `version.properties`. The same value is the minimum TurtleLib version in the mod metadata. Players install TurtleLib as its own mod; TradeShuffler jars do not bundle it.

## 2. Tooling requirements

- A JDK 17+ to start Gradle. The compile toolchain (the `java` value of the selected matrix target, currently Java 25) is detected automatically or downloaded.
- Source of truth for versions: `config/matrix-targets.json`. Builds without parameters use the first target.
- Use this repository's own wrapper: `./gradlew`. It is a standalone build.

## 3. Build and test

Use **test tasks** for normal validation/debugging:

- `./gradlew testTradeShuffler`

Other tasks:

- `./gradlew build` builds both loader jars into `dist/`.
- `./gradlew verifyMatrixTargets` validates the build matrix.
- `./gradlew releaseTradeShuffler` runs the clean release build for all matrix targets.

Code formatting:

- Java formatting is enforced with Spotless (Eclipse JDT formatter, settings in `config/spotless-eclipse-formatter.properties`). `spotlessCheck` runs with `build`, `testTradeShuffler` and `releaseTradeShuffler` and fails on unformatted code; `./gradlew spotlessApply` fixes it.
- All text files use LF line endings, only `*.bat` uses CRLF (`.gitattributes`, `.editorconfig`).

To develop TradeShuffler and TurtleLib together, clone TurtleLib next to this repository (`../turtle-lib-mod`) and add `-PuseLocalTurtleLib=true`. The build then uses the local TurtleLib sources instead of the release jar. Inside the hrobasti-mods workspace this is the default.

### Development runs

- Fabric: `./gradlew :tradeshuffler-fabric:runClient` / `runServer` (run directory `fabric/run`).
- NeoForge: `./gradlew :tradeshuffler-neoforge:runClient` / `runServer` (run directory `neoforge/run`).
- TurtleLib is a separate mod at runtime: put the matching TurtleLib loader jar into `fabric/run/mods` or `neoforge/run/mods`.
- For a dedicated dev server, add `eula=true` to `run/eula.txt`. The `run/` directories are not versioned.

## 4. Architecture rules (important)

### 4.1 Client and server

TradeShuffler is a **client and server mod**: the server validates requests and generates trades; the client only requests and renders. Anything that decides about trades runs on the server.

- `shared` contains code for both sides. Client-only code (screens, rendering) must only be reached from client entrypoints or client mixins.
- The Fabric metadata uses `"environment": "*"` with a `main` and a `client` entrypoint; NeoForge uses one `@Mod` class for both sides and one with `dist = Dist.CLIENT`.
- Loader modules declare `evaluationDependsOn(':tradeshuffler-common')` / `(':tradeshuffler-shared')`, because their jars bundle the outputs of these modules.

### 4.2 TurtleLib facades

Direct TurtleLib usage is restricted to facades in `common`:

- `LocaleFacade`
- `MessageFacade`
- `UpdateFacade`
- `VersionFacade`

Feature/UI/entrypoint code must not import TurtleLib helpers directly.

### 4.3 Minecraft API access

Private Minecraft members are reached through compile-checked accessor/invoker mixins in `shared`, never through reflection by name.

## 5. Config model notes

- **Client config** (`TradeShufflerClientConfig`, file `config/tradeshuffler.json`): shuffle button visibility and offset, preview settings, update controls (`updateCheckEnabled`, `UpdateChannel`). Loaded by the client entrypoints via `ClientConfigHolder`.
- **Server config** (`TradeShufflerServerConfig`, file `config/tradeshuffler-server.json`): `shuffleEnabled`, `previewEnabled`, `requireJobSite`, `shuffleCooldownTicks`. Loaded on server start (dedicated and integrated) via `ServerConfigHolder`.
- Both stores normalize values on load and write the file back, so a missing file is created with defaults.
- New config fields are additive: missing values in an existing file fall back to their defaults, so no `configVersion` bump is needed.

## 6. Assets and licensing

TradeShuffler is licensed under MIT. All bundled assets (textures, locale files) must be original work of this project or MIT-compatible with a matching entry in `THIRD_PARTY_NOTICES.md`.

- Button textures live in `shared/src/main/resources/assets/tradeshuffler/textures/gui/sprites/` (`shuffle.png`, `shuffle_disabled.png`, 18×18 with the symbol centered for a 20×20 button).

## 7. Update source metadata pipeline

Update provider metadata is maintained in `update-sources.properties` (flat key/value). Empty project ids disable the update check.

During `common:processResources`, it is copied into resources as:

- `tradeshuffler-update-sources.properties`

`TradeShufflerUpdateService` loads this bundled resource via `java.util.Properties`.

## 8. Release/documentation workflow

Before publishing to GitHub/Modrinth/CurseForge:

1. run all relevant `test` tasks
2. build loader artifacts (clean-first):
    - `./gradlew releaseTradeShuffler`
3. verify generated jars in `dist`
4. confirm `common` and `shared` classes and resources are bundled in both loader jars
5. confirm README and wiki reflect current behavior
6. GitHub releases are immutable: create the release as a draft, attach all assets, then publish

## 9. Contribution checklist

- keep code changes loader-safe and minimal
- run `./gradlew spotlessApply` before committing
- add/update tests for behavior changes
- keep user-facing text in docs and locale keys aligned
- update the User Guide whenever player-visible behavior or configuration changes

## 10. Locale key naming convention (i18n)

Locale keys must be grouped by feature/setting and use dot-separated segments.

### 10.1 Base pattern

- **Labels / fixed texts**: `tradeshuffler.<area>.<setting>[.<detail>]`
- **Tooltips**: `tradeshuffler.<area>.<setting>.tooltip.<variant>.<kind>`
- **Key bindings**: `key.tradeshuffler.<action>`; key-binds section: `key.category.tradeshuffler.tradeshuffler`

Where:

- `<area>` is typically `screen`, `config` or `update`
- `<setting>` is the exact setting path
- `<variant>` identifies option/state
- `<kind>` is usually `desc` (description) or `label`

### 10.2 Rules for new keys

- Keep all 14 language files structurally identical and in the same order. `LocaleFilesConsistencyTest` enforces this.
- Place keys in thematic blocks: base strings first, then one block per feature/setting.
- The server never sends literal text; all UI text is resolved on the client.

For translation file naming, language-code mapping, and contribution workflow, see:

- the GitHub wiki's Translations page
