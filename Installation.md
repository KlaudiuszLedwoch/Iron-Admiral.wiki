# Installation

**Playing on an Apple Silicon Mac?** Follow the [Mac Setup preview and manual installation guide](Running-Iron-Admiral-on-macOS) for Sikarugir, Windows Steam and D3DMetal.

_Reference: Iron Admiral 1.2.79-beta.16 (DIP_GG_Fixes 1.11.2324) / stable 1.2.78.2, 25 December 2026._

Iron Admiral is a complete package for **Ultimate Admiral: Dreadnoughts** (Steam, Windows): MelonLoader 0.7.3, TweaksAndFixes 3.21.1, the DIP The Great Game 1.3.5 data with all changes and the DIP_GG_Fixes add-on. Close the game before installing. Internet access is needed during installation and on the first launch.

GitHub is the place to download at the moment:

- [GitHub releases](https://github.com/KlaudiuszLedwoch/Iron-Admiral/releases) (stable marked *latest*, betas marked *pre-release*): Iron_Admiral_<version>_INSTALLER.zip with Install.bat (section A) and Iron_Admiral_<version>_MANUAL_Mods_only.zip to install by hand (section C). In releases before 1.2.78.2 they are called _Nexus.zip and _Mods_only.zip.

If you already have the *Nexus Manual* or *Mods Only* file from [Nexus Mods](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/66), follow section C; both hold no installer and no scripts.

**Video guide:** [How to install Iron Admiral (with only a vanilla 1.7 to start with)](https://www.youtube.com/watch?v=BFPT2m2GOTk) - a step-by-step installation starting from a clean game, by the YouTube channel *Ultimate Admiral Dreadnoughts Carriers 1.7*. The written steps below follow the same order.

## A. One-click install (recommended)

1. Download Iron_Admiral_<version>_INSTALLER.zip from [GitHub releases](https://github.com/KlaudiuszLedwoch/Iron-Admiral/releases). This file is not on Nexus.
2. Extract the zip anywhere (not into the game folder). **Install.bat is only in the _INSTALLER.zip** (not in _MANUAL_Mods_only.zip), and after extracting it sits one folder down: Iron_Admiral_<version>_INSTALLER\Install.bat.
3. Close the game.
4. Double-click **Install.bat**. It runs installer\Install.ps1, a plain-text PowerShell script you can read first. No exe. The script:
   - finds the game through Steam (or asks for the folder);
   - moves the current Mods folder (and MelonLoader, if it is not 0.7.3) to <game folder>\Iron_Admiral_backup\<date>\;
   - downloads the official MelonLoader.x64.zip v0.7.3 from the [LavaGang GitHub release](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.3) when 0.7.3 is not already installed (an older MelonLoader, such as 0.6.6, is upgraded), verifies its SHA-256 and aborts on a mismatch;
   - installs MelonLoader and the mod files.

   A black console window shows the progress; wait until it says it is done and press a key. **Do not click inside the window while it works**: a click switches it to text selection, the title then starts with *Select* (in other languages e.g. *Wybierz*, *Auswählen*) and the installer stops and waits. If that happened, click into the window once and press **Esc** (or Enter) - *Select* disappears from the title and the installer goes on. If it asks for the game folder: Steam > right-click the game > *Manage* > *Browse local files*, copy the path from the address bar and paste it. If it stops with an error, send a screenshot of the window on [Discord](https://discord.gg/EgKHjQ5DB).
5. Start the game. The first launch after installing MelonLoader takes a few minutes and needs internet access (MelonLoader generates the game's support files). A console window appears next to the game; this is normal.
6. Start a **new campaign**. Province owners and other starting data apply to new campaigns only; older saves may load but are not supported. To bring an existing save over, use the save-conversion tool in the F10 panel.

## B. One-file setup script (everything in one go)

Install-IronAdmiral.ps1 (repository root and the zip with Install.bat) installs the .NET 6 runtime, the VC++ Redistributable, MelonLoader 0.7.3 and the latest Iron Admiral in one run; the old Mods folder is kept as Mods_backup_<date>.

1. Close the game.
2. Right-click Install-IronAdmiral.ps1 > *Run with PowerShell*, or in a console:
   `powershell -ExecutionPolicy Bypass -File .\Install-IronAdmiral.ps1`
3. Start the game (first launch: a few minutes, internet needed).

## C. Mods-only zip (MelonLoader installed by hand)

Use this when you already have MelonLoader 0.7.3 (0.6.6 also works), or the installer cannot set it up.

1. Close the game.
2. Install the [.NET Desktop Runtime 6.0 (Windows x64)](https://dotnet.microsoft.com/download/dotnet/6.0) (or `winget install Microsoft.DotNet.DesktopRuntime.6`).
3. Install the [Microsoft Visual C++ Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).
4. Download MelonLoader.x64.zip from the official [MelonLoader 0.7.3 release](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.3) (Assets). 0.7.3 is the tested version; 0.6.6 still works.
5. Unzip it straight into the game folder (Steam: right-click the game > *Manage* > *Browse local files*), so that the MelonLoader folder, version.dll and dobby.dll sit next to Ultimate Admiral Dreadnoughts.exe.
6. Start the game once (a few minutes, internet needed), then close it.
7. Unzip Iron_Admiral_<version>_MANUAL_Mods_only.zip into the game folder so that <game folder>\Mods\TweaksAndFixes.dll exists. With the *Nexus Manual* file: unzip it anywhere and copy its Mods folder into the game folder.
   **Copy the contents, not the unpacked folder.** The files belong directly in <game folder>\Mods. A folder such as Mods\Iron_Admiral_<version> or Mods\Mods must not be there: the game may then load the old mod file from it, also after later updates.
8. Start the game.

## D. Updating

- Current versions: stable **1.2.78.2**, beta **1.2.79-beta.16**. When both numbers are the same, there is no separate beta: the beta line has the same version.
- At the start of the game the mod asks GitHub for a new version (F10 155). A red button at the upper left of the main menu and on the campaign map shows it. The button downloads the new version at once; it is active after the next start of the game.
- A window in the main menu, *The Ministry of Logs*, asks whether you want to send logs and your ship designs to the author. It comes at every start until you say yes. Yes also switches on beta versions and the instant update: new versions, betas included, then install themselves when the game starts. If you say no, nothing changes.
- Each of these has its own switch in F10: 158 (logs), 637 (ship designs), 154 (*Beta updates*) and 227 (instant update). In a new installation all four are off, and you get stable versions only.
- By hand: install the new zip the same way; the installer backs up the previous Mods folder.
- The beta is published only on [GitHub releases](https://github.com/KlaudiuszLedwoch/Iron-Admiral/releases) (pre-release) and through the in-game updater, not on Nexus. See [Beta testing](Beta-testing).

## E. Uninstall

1. Run Uninstall.bat from <game folder>\Iron_Admiral_backup\. It restores the previous Mods folder and, if the installer replaced it, the previous MelonLoader (or removes MelonLoader if there was none).
2. Without the backup: delete version.dll, dobby.dll, the MelonLoader folder and the Mods folder from the game folder, then verify the game files in Steam.

## F. Troubleshooting

### The game still shows the old behaviour after an update

The label in the main menu shows the new version, but new functions are missing or a repaired fault is still there. The usual reason is an old copy of Iron Admiral inside the Mods folder, for example `Mods\Iron_Admiral_1.2.77.10\Mods\DIP_GG_Fixes.dll`. It gets there when the unpacked folder itself is copied into Mods instead of its contents. MelonLoader then finds two copies of the mod and can load the old one, even though the update put the new file in place.

1. Close the game.
2. Open <game folder>\Mods (Steam: right-click the game > *Manage* > *Browse local files*) and search it for DIP_GG_Fixes.dll. There must be exactly one, directly in Mods.
3. If there is another one in a subfolder, move that whole subfolder (for example Iron_Admiral_1.2.77.10) out of Mods, to the desktop for example. Leave the files directly in Mods where they are.
4. Start the game. To check it, open <game folder>\MelonLoader\Latest.log: the line *Melon Assembly loaded* must say `.\Mods\DIP_GG_Fixes.dll`, without a folder in between.

### Other problems

- **".NET 6.0 runtime" error at game start:** MelonLoader 0.7.3 (like 0.6.6) runs on .NET 6. Install the [.NET Desktop Runtime 6.0 (Windows x64)](https://dotnet.microsoft.com/download/dotnet/6.0). The installer checks this since version 1.2.14.
- **Mods-only zip extracted as loose files named Mods\...:** some unpackers did this with zips up to 1.2.13; use 1.2.14 or newer, or create the Mods folder yourself.
- **The game starts without the mod:** check that <game folder>\Mods\TweaksAndFixes.dll and DIP_GG_Fixes.dll exist and that version.dll sits next to the game exe. The version label in the lower right corner of the main menu shows the installed Iron Admiral version.
- **Log lines:** under MelonLoader 0.7.3 the mod's lines in Latest.log start with [DIP GG Fixes] instead of [DIP_GG_Fixes]; this is normal. attach <game folder>\MelonLoader\Latest.log saved right after the problem, on the [Nexus Posts tab](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/66?tab=posts) or in [GitHub Issues](https://github.com/KlaudiuszLedwoch/Iron-Admiral/issues).
- Iron Admiral is a modification; do not report issues with the modded game to Game-Labs.

The full README is in the package and in the repository: [README_EN.txt](https://github.com/KlaudiuszLedwoch/Iron-Admiral/blob/main/README_EN.txt) · [README_PL.txt](https://github.com/KlaudiuszLedwoch/Iron-Admiral/blob/main/README_PL.txt) (Polish).

**Language.** The mod's own texts (windows, reports, tooltips) are in English. The game itself can stay in your language.

