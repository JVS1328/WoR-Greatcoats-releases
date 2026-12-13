# WoR-Greatcoats-releases

Public release files for **Greatcoats**, a War of Rights mod that puts every Union and Confederate soldier in the
winter greatcoat, read by the [WoR Mod Manager](https://github.com/JVS1328/WoR-ModManager-releases). The mod's source
lives in the private `WoR-Greatcoats` repo; this repo only holds what players download.

Greatcoats is a client-side DLL (`Greatcoats.dll`) that installs into `War of Rights\bin\win_x64\mods`, loaded by the WoR Mod Loader (`winmm.dll`, which the Mod Manager installs). It works alongside any uniform mod. It is cosmetic: only the player who installs it sees the
greatcoats.

## What the manager reads

| File | Where | What it's for |
|---|---|---|
| `thumbnail.png` | this repo | Picture on the mod's card (16:9). |
| `description.txt` | this repo | Card text. |
| `manifest.txt` | this repo | The current version: `Greatcoats.dll` with its checksum and the release that holds it. Written by `release.ps1`. |
| Releases | Releases tab | Tag = version (`v1.0.0`). Each holds `Greatcoats.dll` + `changelog.txt` + `gamebuild.txt`. |

## Releasing a new version

1. Build `Greatcoats.dll` in `..\WoR-Greatcoats` (`.\build.bat`).
2. Write this version's notes in `changelog.txt`.
3. `.\release.ps1 1.0.1 -DryRun` to check, then `.\release.ps1 1.0.1` to publish.

`gamebuild.txt` records the Steam build Greatcoats was last checked against; the manager warns players whose game is a
different build. Greatcoats finds the game code it hooks by pattern at startup, so it usually keeps working after an
update; on a build where the pattern no longer matches it does nothing until updated.
