# Vesperfall · The Choir of Ash

[**Download Vesperfall for Windows x64**](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/releases/latest/download/VesperfallSetup.exe)  ·  [Release notes and checksum](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/releases/latest)

![The Vesperfall title screen](images/Title.png)

Lead five heroes through a gothic fantasy campaign. Choose one tank, three damage dealers and a healer from eleven classes. Switch who you control at any time while your other heroes fight alongside you. Finish ten acts to unlock seven independently ranked dungeons.

## Install the playtest

1. Download **VesperfallSetup.exe** from the [latest release](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/releases/latest). GitHub's automatically generated source archives contain this page and screenshots.
2. Run the installer and select **Install**. It installs for the current user under `%LOCALAPPDATA%\Programs\Vesperfall`. The desktop shortcut is optional.
3. Launch **Vesperfall** from the shortcut or open `DungeonCrawlerHeroes.exe` in that folder. No Unreal Editor or Epic account is needed.
4. Choose **Begin journey**, pick your five heroes, then choose **Seal company**.

The installer is unsigned. Windows may display an unknown publisher warning. The release includes a SHA-256 checksum. To compare it, run `Get-FileHash .\VesperfallSetup.exe -Algorithm SHA256` in PowerShell from your download folder.

This playtest targets 64-bit Windows with a DirectX 12 graphics card supporting Shader Model 6 and a mouse and keyboard. Setup uses .NET Framework 4.8. Allow at least 2 GB of free space for installation. If Windows reports a missing Visual C++ runtime, the x64 redistributable is included at `Engine\Extras\Redist\en-us\vc_redist.x64.exe` inside the installed game folder.

## Your first pull

![The party reaches the market on the village road](images/Village.png)

![Two patrols converging on the party at Ash at the Gate](images/Patrol02.png)

At the gate, look to either side of the marked guards. Hover over a scout to see which enemies will join it. **Right-click one enemy** to pull its group from up to 36 metres away. Right-click another pack if you want both at once. Move into weapon range to start landing hits. On patrol objectives, kills from any group in the district count.

Open the live map with **M**. Orange lines mark patrol paths. Gold dots show the way to your objective. You can choose a different available site before engaging. Right-click shrines, bells, wells or reliquaries to walk over and use them.

[View the patrol map](images/Patrol03.png) · [View keybindings](images/Keybindings00.png)

| Default | Action |
| --- | --- |
| WASD, Shift, Space | Move, sprint and dodge |
| Left drag, right drag, wheel | Look around, steer your hero and zoom |
| Right-click | Attack an enemy or interact with an object |
| Left-click, Tab, B | Select a target, cycle targets and toggle auto-attack |
| 1–5 | Take control of a hero |
| Z, X, Q, V, R | Use class abilities |
| G, F | Interrupt with one ally, or regroup the party |
| Ctrl + 1–5 | Lock a healing target while controlling the healer |
| I, T, H | Inspect gear, spend talents and cycle combat meters |
| M, Escape | Open the map or pause |

Choose **Keybindings** on the title screen or in the pause menu. Pick an action, press a key or mouse button, resolve any conflict, then select **Save & close**.

## Updating and feedback

Close the game before running setup again to update or repair it. Remove Vesperfall through **Windows Settings → Apps**. Saved games and custom controls are kept separately under `%LOCALAPPDATA%\DungeonCrawlerHeroes\Saved`.

[Report a playtest issue](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/issues) with the version, act or dungeon, your party, what you did and what happened. Please leave personal information out of public reports.
