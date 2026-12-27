# Vesperfall · The Choir of Ash

[**Download Vesperfall for Windows x64**](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/releases/latest/download/VesperfallSetup.exe)  ·  [Release notes and checksum](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/releases/latest)

![The Vesperfall title screen](images/Title.png)

Choose one of nine classes and travel alone or bring up to four AI companions. Switch who you control at any time. Finish ten acts to unlock seven independently ranked dungeons.

## Install the playtest

1. Download **VesperfallSetup.exe** from the [latest release](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/releases/latest). GitHub's automatically generated source archives contain this page and screenshots.
2. Close Vesperfall, run the installer and select **Install** or **Update**. It includes Microsoft Visual C++ x64 and installs or repairs it automatically when needed. Windows may ask for administrator approval for that step.
3. Choose **Play Vesperfall**. If setup asks for a restart, restart Windows first. You can launch from Start or the optional desktop shortcut. The game installs under `%LOCALAPPDATA%\Programs\Vesperfall`.
4. Choose **Begin journey**, pick a class and select **Play solo**, or use **AI on/off** to choose companions.

The installer is unsigned. Windows may display an unknown publisher warning. The release includes a SHA-256 checksum. To compare it, run `Get-FileHash .\VesperfallSetup.exe -Algorithm SHA256` in PowerShell from your download folder.

Setup works offline on standard 64-bit Windows 10 (22H2) or Windows 11. Allow 4 GB free for the download and installation. You need a DirectX 12 graphics card with Shader Model 6 and current graphics drivers. No Unreal Editor, Visual Studio or Epic account is required.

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
| 6–0 | Take control of a hero |
| 1–5, Q, R, T, Z, X, V, middle mouse | Use class abilities |
| F5 | Drink a potion when playing without a healer |
| G, F | Interrupt with one ally, or regroup the party |
| Ctrl + 6–0 | Lock a healing target while controlling the healer |
| I, N, H | Inspect gear, spend talents and cycle combat meters |
| M, Escape | Open the map or pause |

Choose **Keybindings** on the title screen or in the pause menu. Pick an action, press a key or mouse button, resolve any conflict, then select **Save & close**.

## Updating and feedback

Close the game before running setup again to update or repair it. Remove Vesperfall through **Windows Settings → Apps**. Saved games and custom controls are kept separately under `%LOCALAPPDATA%\DungeonCrawlerHeroes\Saved`.

[Report a playtest issue](https://github.com/MalanCobus/DungeonCrawlerHeroes-Release/issues) with the version, act or dungeon, your party, what you did and what happened. Please leave personal information out of public reports.
