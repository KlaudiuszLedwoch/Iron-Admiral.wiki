# Running Iron Admiral on macOS with Apple Silicon

_Reference: Iron Admiral 1.2.78-beta.1016 (DIP_GG_Fixes 1.11.2289). Mac launch tested on stable 1.2.77.10, 16 December 2026._

This guide covers the Windows Steam edition of **Ultimate Admiral: Dreadnoughts (UAD)** with **Iron Admiral**. Sikarugir packages Wine, Windows Steam and the game in a Mac app. Apple's D3DMetal translates the game's Direct3D 11 graphics calls to Metal.

**Tested result** — The game reached the main menu on macOS Tahoe 26.6.2. The game process loaded D3DMetal 4.0 beta 4, and MelonLoader reported Iron Admiral 1.2.77.10. Large battles and long campaigns have not been tested.

## Tested versions

| Component | Version or setting |
| --- | --- |
| Mac | Apple Silicon, macOS 26.6.2 |
| Wine engine | Sikarugir Wine 11.0 |
| Graphics | Apple GPTK 4.0 beta 4, D3DMetal enabled, DXVK disabled |
| Windows runtimes | .NET Desktop Runtime 6.0.36 x64 and Visual C++ Redistributable x64 |
| Mod loader | MelonLoader 0.6.6 x64 |
| Mod | Iron Admiral 1.2.77.10, DIP_GG_Fixes 1.11.8654, TweaksAndFixes 3.21.1 |

**Use MelonLoader 0.6.6 for this setup.** The Mac launch test did not cover MelonLoader 0.7.3 or the beta build of Iron Admiral. Microsoft has [ended support for .NET 6](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core). This setup uses it for MelonLoader 0.6.6.

## 1. Set up Windows Steam

**Already playing UAD in Sikarugir?** Keep your existing wrapper and Steam session. Skip to step 2. If you only want to update Iron Admiral on a working installation, skip to step 5.

1. Install [Sikarugir Creator](https://github.com/Sikarugir-App/Creator/releases) and create a wrapper with the Wine 11.0 engine. This guide calls it `Iron Admiral.app`.
2. Enable **D3DMetal** and disable **DXVK** in the wrapper settings.
3. Run the [Windows Steam installer](https://cdn.akamai.steamstatic.com/client/installer/SteamSetup.exe) inside the wrapper. Sign in and install [Ultimate Admiral: Dreadnoughts](https://store.steampowered.com/app/1069660/).
4. Launch the unmodded game once. Exit the game and use **Steam → Exit** in Windows Steam.

The tested setup uses Windows Steam inside Wine. You can keep the macOS Steam client installed. Running the game through macOS Steam alone has not been verified.

## 2. Update the wrapper's graphics libraries

Quit the wrapper before changing files. Back up the wrapper and your saves first. Keep backups outside the app.

1. Download [Game Porting Toolkit from Apple](https://developer.apple.com/games/game-porting-toolkit/) and mount **Evaluation environment for Windows games 4.0 beta 4**. Check the included Read Me for your release.
2. In Finder, right-click the wrapper and choose **Show Package Contents**. Open `Contents/SharedSupport/renderer/d3dmetal/`. If that directory is missing, stop and check the wrapper version.
3. Copy the original `external` and `wine` directories to a backup folder. Keep the originals in place for the merge.
4. Merge the contents of the mounted image's `redist/lib/` into the wrapper's `d3dmetal/` directory. Replace matching files and preserve unrelated files. Avoid creating an extra `lib` directory.

For the exact app name and location used here, run this in Terminal **after making the backup**. Change the first line if your app lives elsewhere.

```bash
app="$HOME/Applications/Iron Admiral.app"
src="/Volumes/Evaluation environment for Windows games 4.0 beta 4/redist/lib"
dst="$app/Contents/SharedSupport/renderer/d3dmetal"
if [ -d "$src/external/D3DMetal.framework" ] && [ -d "$src/wine" ] &&
   [ -d "$dst/external" ] && [ -d "$dst/wine" ]; then
  ditto "$src" "$dst" &&
  plutil -extract CFBundleShortVersionString raw "$dst/external/D3DMetal.framework/Resources/Info.plist"
else
  echo "Check the mounted image and wrapper paths. No files copied."
fi
```

The expected result is `4.0b4`. This checks the installed framework version. SIP and Gatekeeper stayed enabled throughout testing.

## 3. Install the Windows dependencies

Run both Windows installers **inside the same wrapper as UAD**. Skip any components already installed there.

- [.NET Desktop Runtime 6.0.36](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) — choose Windows x64 under Desktop Runtime.
- [Microsoft Visual C++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)

## 4. Load MelonLoader

1. In Windows Steam, right-click UAD and select **Manage → Browse local files**. From Finder, the default path inside the wrapper is `Contents/SharedSupport/prefix/drive_c/Program Files (x86)/Steam/steamapps/common/Ultimate Admiral Dreadnoughts/`. The game folder contains `Ultimate Admiral Dreadnoughts.exe`. Quit Windows Steam before editing files.
2. Download `MelonLoader.x64.zip` from [MelonLoader 0.6.6](https://github.com/LavaGang/MelonLoader/releases/tag/v0.6.6). Extract its contents directly into the game folder. Both `version.dll` and the `MelonLoader` folder should sit beside the game executable.
3. Add the following line to **CLI Custom Commands** in Sikarugir. If you already set `WINEDLLOVERRIDES`, append `version=n,b` to the existing value, separated by a semicolon.

```bash
export WINEDLLOVERRIDES="version=n,b"
```

Start UAD with internet access. Allow several minutes for MelonLoader to generate support files. Once the main menu appears, quit the game.

## 5. Install or update Iron Admiral

1. Back up your campaign saves. Move the current `Mods` folder, if present, outside the game directory.
2. Download the **Mods Only** archive from the [tested release](https://github.com/KlaudiuszLedwoch/Iron-Admiral/releases/tag/v1.2.77.10). For newer builds, check the [current installation notes](https://github.com/KlaudiuszLedwoch/Iron-Admiral/wiki/Installation).
3. Place the extracted `Mods` folder beside the game executable. Check the layout below. A nested `Mods/Mods/` directory prevents correct loading.

```text
Ultimate Admiral Dreadnoughts/
├── Ultimate Admiral Dreadnoughts.exe
├── version.dll
├── MelonLoader/
└── Mods/
    ├── DIP_GG_Fixes.dll
    ├── TweaksAndFixes.dll
    └── IRON_ADMIRAL_VERSION.txt
```

## 6. Launch and verify

To launch UAD by double-clicking the wrapper, use these Sikarugir settings for a default Steam installation.

| Field | Value |
| --- | --- |
| Program Name and Path | `/Program Files (x86)/Steam/Steam.exe` |
| Program Flags | `-applaunch 1069660` |

Double-click the app in Finder. Steam starts inside Wine and launches UAD. Open `MelonLoader/Latest.log` in the game folder and check the timestamp. Look for `MelonLoader v0.6.6`, `TAF-3.21.1` and the `DIP_GG_Fixes` update line. For the tested release, the installed and loaded DIP_GG_Fixes versions should both read `1.11.8654`.

## Troubleshooting and rollback

- **Steam runs without a window.** Quit the wrapper completely and double-click it in Finder. This worked on the test Mac. Disabling the Steam browser sandbox did not help.
- **No new MelonLoader log.** Check the location of `version.dll`, the Wine override and the Windows x64 Desktop Runtime in the same wrapper.
- **MelonLoader starts without Iron Admiral.** Check that both mod DLLs are directly inside `Mods`.
- **Problems after updating.** Quit the game and wrapper. Move the new folders aside and restore the original folders from backup. Restore saves only if needed. Keep a copy of newer saves before replacing them.
