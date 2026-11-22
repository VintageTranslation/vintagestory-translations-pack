# Polish Translations Pack for Vintage Story

Community-maintained Polish translations of Vintage Story mods, packed as one mod.

The translations are made in **Rusty Scriptorium**, the translation workshop of the team. Its Git synchronization pushes them into this
repository; this repository only adds the build tool and the `TranslationReloader` mod. Weblate is no longer used.

## Layout

| Path | Written by | Content |
| --- | --- | --- |
| `pack.json` | workshop | The projects of the pack: `slug`, `name`, `kind`, `modId`, `version` (the working version) and `directory` (its numbered directory). Which projects are in the pack is set in the workshop (*Administration → Git*, switch *In the pack*), not here. |
| `<slug>/<N>/assets/<domain>/lang/` | workshop | `en.json` of the mod version and the exported `pl.json`. |
| `<slug>/<N>/contributors.json` | workshop | The people who translated that version (display names). |
| `projects.json`, `glossary.json`, `CONTRIBUTORS.md`, other `<slug>/` directories | workshop | The rest of the synchronization (see the workshop documentation, `docs/git.md`). |
| `scripts/mods.cs` | this repository | The build tool. |
| `TranslationReloader/` | this repository | The code mod that makes the translations of the pack win over the ones shipped by the mods. |
| `modicon.png`, `translators.txt` | this repository | The icon of the pack and extra names for the authors list. |
| `dist/build-history.json`, `dist/changelog_<version>.txt` | build tool | The released versions and their changelogs; committed, so every clone compares a new release with the last one. |

The workshop never changes the paths of this repository (they are not its own paths) and writes `README.md` only when it is missing.
**Never use *Replace the remote branch* in the workshop for this repository:** it makes a commit without history and drops every file
that is not the workshop's own (this README, the tool, the history of releases).

## Requirements

- .NET 10 SDK (the tool is a file-based app: `dotnet scripts/mods.cs`; the game runs on .NET 10 since 1.22).
- `VINTAGE_STORY`: the directory of a game installation with `VintagestoryAPI.dll`, to build `TranslationReloader`.

```powershell
$env:VINTAGE_STORY = "C:\Program Files\Vintagestory"
```

## Building

```powershell
git pull                                   # the newest push of the workshop
# test build, not saved to the history
dotnet scripts/mods.cs build test-$(Get-Date -Format "yyyyMMdd-HHmmss") --no-history
# release
dotnet scripts/mods.cs build 1.7.0
```

`build <version> [--no-history] [--language pl]` reads `pack.json`, takes every project of the pack whose working version has a directory, and
packs only the mods translated **completely** (every key of `en.json` has a non-empty translation); incomplete ones are listed with their
counts. It writes `dist/PolishTranslationsPack_v<version>.zip` with `modinfo.json` (authors: the names of `contributors.json` of the packed
directories, then `translators.txt`), the `pl.json` files under `assets/<domain>/lang/`, `changelog.txt`, `modicon.png` and
`TranslationReloader.dll`. A release (without `--no-history`) is added to `dist/build-history.json`, and the changelog compares it with the
previous release: added mods, mods with a new version and translation fixes (the same version, a changed hash of `pl.json`). Commit `dist/build-history.json` and the
changelog after a release.

## How it works in the game

`TranslationReloader.dll` runs last (`ExecuteOrder() = double.MaxValue`), moves the origin of the pack to the end of the asset origins and
reloads the translations, so the files of the pack override the older translations shipped by the mods.

## Testing in the game

Copy the zip into `%APPDATA%\VintagestoryData\Mods` (or the `Mods` directory of a VS Launcher instance) next to the translated mods, start the
game with the Polish language and check a few strings of a packed mod; the log (`client-main.txt`) has `[Polish Translations Pack] ✓ Translations reloaded!`.
