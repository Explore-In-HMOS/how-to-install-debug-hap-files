# How to Install Debug HAP Files

HarmonyOS smart watch codelab that is itself an interactive checklist for getting a debug HAP onto a physical Huawei Watch. A home screen lists three chapters (Environment, Developer mode, HDC and HAP) with per-chapter progress; each chapter walks through 36 steps in total, one card per step, with the HDC command to run on the computer (`hdc -v`, `hdc tconn <ip:port>`, `hdc list targets`, `hdc install <hap>`, `hdc hilog` ...), a hint about which part of the command to replace, Back/Next navigation and a "Mark completed" toggle. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single `@Entry` page; MVVM (model, services, view model, views) |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`); `modelVersion` 6.1.0 |
| Kits | ArkUI only in app code (Ability Kit, Core File Kit, Performance Analysis Kit come from the template abilities) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Bundle name | `com.hmosdemos.wearable.how_to_install_debug_hap_files` |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Single page; switches between the home (chapter list) and step views, mirrors view model state into `@State` fields through `syncFromViewModel()` |
| `viewmodel/GuideViewModel.ets` | Current chapter and step, navigation (`nextInChapter`, `previousInChapter`), check toggling, progress |
| `services/GuideRepository.ets` | All guide content: 3 `ChapterInfo` entries (step ranges 0-13, 14-21, 22-35) and 36 `GuideStep` entries with commands and notes |
| `services/GuideRules.ets` | Pure helpers: percentages, chapter labels, command hints, button labels |
| `services/GuideStorage.ets` | Checked state per step, in memory only (lost when the app restarts) |
| `model/GuideModels.ets` | `GuideStep` and `ChapterInfo` classes |
| `view/WatchHeader.ets`, `ChapterCard.ets`, `StepCard.ets`, `CommandCard.ets` | Reusable UI pieces; `CommandCard` shows the command under "ON YOUR COMPUTER" |
| `entry/src/main/resources/base/element/string.json` | UI strings (`guide_title`, `command_warning`, ...) |

## How the guide content works

- Chapter boundaries are hard-coded twice: the `firstStep`/`lastStep` values in `GuideRepository` and `GuideRules.isValidChapter` (`0..2`), plus `currentChapter < 2` in `GuideViewModel.nextInChapter`. Adding a chapter means changing all three.
- `GuideRules.commandHint` keys on the literal placeholders `xx.xx.xx.xx:xx` and `path/to/` in command strings; keep those markers if you edit commands.
- The commands are shown, not executed: the app has no HDC access and needs no permissions.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (SDK API 23).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs; mention SportWatch only as "SportWatch (Lite Wearable)" (step 0 already does).
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
