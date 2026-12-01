# PocketRecorder Taiwan API 13 maintenance

## Lineage

- Upstream is `kanyeishere/PocketRecorder`, branch `master`. Base `1ab8a5ca08a9c3daff841c6f68d0c63ee8c51f02` is tagged `v1.0.5.25` and dated 2026-10-30.
- The first upstream manifest at `a0b2261` already declares API 15. The first-parent history retains that API level through the base. The base uses `Microsoft.NET.Sdk` with explicit host references, targets `net10.0-windows`, and has no DalamudPackager reference. Its vendored Dalamud assembly is `15.0.2.2`. The initial assumption of an API 14 base was corrected before branching.
- Compared `cycleapple/PocketRecorder` branch `api13-zh-tw` at `bd73438c9498af2a006090bcb31a13d20d63aaab`. It reports `AssemblyVersion` 1.0.5.23 and shares base `9aeb806a9fed579a758c0736760753c1cb0f2d0e` (upstream tag `v1.0.5.20`).

## Changes

- Localize command-list help for /pocketrecorder and /pktr using Cmd.CommandHelp in the four native locale files. Refresh the registered help when the plugin language changes or Auto follows a change to Dalamud’s language.
- `060e9a3`, `PocketRecorder.csproj` and `PocketRecorder.json`. Target .NET 9, declare API 13, and add DalamudPackager 13.1.0. Exclude the vendored API 15 DLLs from MSBuild's candidate files so the explicit host reference paths win. Remove the nonfunctional extra NuGet source. The plugin version remains 1.0.5.25.
- `1e09f48`, `Plugin.cs` and `Recording/AutoDutyRecordingService.cs`. Match API 13's `DutyWiped` and `TerritoryChanged` delegate signatures. Read countdown values through the Taiwan ClientStructs fields. Reflection confirmed `TimeRemaining` at `0x28` and `Active` at `0x38`, the same offsets used by upstream. Read the current content-finder condition and territory using the same game state and current-client Lumina rows as upstream.
- `937ee44`, `Plugin.cs` and `Windows/FloatingRecordWindow.cs`. Resolve the same floating-button textures through Dalamud's injected texture provider.
- `34768e9`, `Plugin.cs` and `Recording/RecordingService.cs`. Preserve the NVENC error toast, colored chat error and audible `/e ...<se.1>` message through the injected Dalamud services and the Taiwan ClientStructs chat entry point. Keep the framework-thread dispatch and throttle.
- `6e94ade`, `Plugin.cs`, `PocketRecorder.csproj`, `PocketRecorder.sln`, `.gitmodules` and `OmenTools`. Remove the dependency and its eager startup after replacing PocketRecorder's uses. The exact upstream pin was `fcdd18f586cb38819b392cb1ef2fbe23a7ddeff2`. The historical OmenTools `API13` tip `4b2af073b7450af17808fbb1a7813d3319aa2c07` successfully compiled against Taiwan Dalamud 13.0.0.16, but its scan found one missing packet opcode pattern among 72 declarations. Its service APIs also predate the ones PocketRecorder uses, including instance textures and the current helper namespaces. There are no remaining submodules.
- Traditional Chinese for Taiwan, `Localization/Loc.cs` and `Localization/locales/zh-TW.json`. Upstream's own locale mechanism is kept; no catalog is added. `Auto` now also maps Dalamud's `UiLanguage` `tw` to `zh-TW` (it matched only `zh-tw`, so the Taiwan client fell back to English). 47 upstream `zh-TW` values are corrected to Taiwan usage, the glossary rendering of overlay (覆蓋層), Dalamud instead of 衛月, or a literal rendering of the English; every key was already present. `docs/zh-TW-inventory.tsv` records the inventory. The manifest stays upstream's Simplified Chinese text (see below).

### Reference changes omitted

- Localization and defaults from `dccd79b` and locale validation from `8ffb4dc`. Upstream's manifest text, command help, locale resources and language defaults are retained.
- Reference version bumps, release notes, repository metadata and custom packaging scripts. The source tree retains its upstream host DLLs. The installation ZIP contains the plugin's runtime dependencies and excludes host DLLs.
- CI: `505b6e8` made the GitHub workflows fetch the build-reference DLLs from cycleapple's `dccd79b`; `fffa381` reverted it on 2026-11-29 to keep upstream's workflows. Upstream's `PR Build Check` therefore fails on this branch (its run for `fffa381` failed). Releases do not depend on it: `scripts/publish.py` in the home repo uploads a local build under an `api13-v*` tag, and upstream's release workflow runs only on `v*` tags.
- Fixes already represented upstream, as paired by `git range-diff`: `1422f72` with `caffd31` for the stale VC++ runtime, `3b6442c` with `3db65ba` for the ReShade Present lifecycle, and `0f70c6b` with `cf0ebcf` for post-ImGui overlay capture. The base also contains the adapter LUID and FFmpeg argument fix.
- Reference-only behavior: deferred capture retirement and overlay guidance (`720e097`), restoring the overlay command (`cc5907b`), and live queued swap-chain resolution plus overlay propagation (`47a0023`). The base already contains the overlay command and preference propagation. Reflection confirmed that Taiwan's `UiBuilder` exposes the manager and `RunAfterImGuiRender(Action)` used by the existing upstream scheduler.

## Build and package

From this repository, with `DALAMUD_HOME` set to the Taiwan API 13 injector directory and MSBuild available in a Visual Studio Developer PowerShell:

```powershell
./scripts/Prepare-NativeRecorderDeps.ps1 -UseMinimalFfmpeg true
MSBuild.exe NativeRecorder/NativeRecorder.vcxproj /p:Configuration=Release /p:Platform=x64 /v:minimal
$libPath = "$env:DALAMUD_HOME/"
dotnet restore PocketRecorder.csproj "-p:DalamudLibPath=$libPath" --nologo
dotnet build PocketRecorder.csproj -c Release --no-restore "-p:DalamudLibPath=$libPath" --nologo
```

The native project uses the upstream v143 C++ toolset and links Windows and codec libraries. The native dependency script writes a gitignored props file and selects the same minimal FFmpeg distribution as upstream CI. The managed project has no lockfile. Build the project after preparing the native dependencies.

Last verified on 2026-11-29 at `fffa381e9fa87d2e1538440bf0eccee5eb19cd30`, through `scripts/build_plugins.py` in the home repo. The maintenance docs leave that build's source unchanged.

- Managed Release build completed with zero warnings and zero errors against Dalamud `13.0.0.16`. The native Release DLL built with the upstream dependency setup and existing C++ warnings.
- `bin/Release/PocketRecorder/latest.zip` contains a manifest with `DalamudApiLevel` 13 and `AssemblyVersion` 1.0.5.25, the DLL's version. The published package, `.local/packages/PocketRecorder/latest.zip` in the home repo, carries 1.0.5.2501 in its manifest (Taiwan patch 1; see the home repo's `AGENTS.md`, Registry). SHA-256 `bad2758380fc49a426886caf98fad462eca3fe7a547a252b2ffdc8a6d4839299`.
- Verified the package contains the built native DLL, shared FFmpeg libraries, oneVPL, NAudio and all three star textures. Packager emits the listing icon alongside the ZIP. Host assemblies and private VC++ runtime DLLs are absent from the ZIP.
- The manual commands require the native dependency preparation above and no extra registry build properties.

## Runtime verification

Confirmed in game: none.

The home repository scan against its configured Taiwan executable reported 46 declarations, 45 distinct patterns and 4 missing patterns on the upstream base with its pinned submodule. All four were in OmenTools. `LocalPlayerState` tried to create the in-party delegate at a null address. `UpstreamOpcode` resolved the `UseAction`, `UseActionLocation` and `MJIInteract` opcodes during packet-manager initialization. Both services were reached by the eager `DService.Init` path. After removal, the scan reported 0 declarations and 0 missing. The scan covers declared pattern literals, while host ClientStructs members remain subject to in-game verification.

Pending on the Taiwan client:

- Load and reload the plugin, open its settings, and check the floating button and star textures.
- Record with native GPU encoding and CPU/FFmpeg. Test playback audio, microphone audio, saving and the recording list.
- Start from a real duty countdown, check the duty name in the filename, and test stopping on wipe, territory change and logout.
- Compare overlay-on and overlay-off output with and without ReShade, including repeated start and stop.
- Confirm the NVENC driver warning shows the toast and colored chat error and plays its notification sound.
- With Dalamud's language `tw` and the plugin language on Auto, check that the settings window, floating button, recording list and chat messages show Traditional Chinese; after switching Dalamud to English, check they show English.

- Pending in game: With PocketRecorder on Auto and Dalamud in tw, check both aliases in the command list and run /pktr help. Change the plugin language to English and check both aliases and the chat help again.

## Rebase policy

For a later upstream base, check the actual manifest, framework and host DLL versions. Carry forward the API 13 project and service changes, then rebuild against the Taiwan installation, check the ZIP manifest, scan the Taiwan executable and repeat the in-game checks. Keep the upstream version and locale behavior.
