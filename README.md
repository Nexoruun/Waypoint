# Waypoint Trainer

By Phillip Oiwoh

Waypoint is a Windows trainer for offline, single-player games. It brings games from different launchers into one library and shows the controls and keyboard shortcuts available for each supported edition.

**Private preview · v0.166.0**

This repository is a showcase. The trainer and its source code are private. There’s no public download.

[Read the case study](https://phillip.oiwoh.com/projects/waypoint) · [Browse the screenshots](https://phillip.oiwoh.com/projects/waypoint#screens)

## Why I built Waypoint

I started Waypoint while playing *Final Fantasy Tactics: The Ivalice Chronicles*. I wanted to learn how changing data in game memory affects what happens on screen. One of my first questions was whether I could move twice in a turn and still attack only once. We made movement and actions separate controls, so I could choose which limit to change.

I chose the behaviours I wanted, tested them while playing and reported where the results surprised me. I used Codex to research how the games stored their data, write most of the code and run checks.

## From my library to a battle

**Finding games.** Waypoint follows the folder paths recorded by Steam and Epic Games. For Ubisoft Connect and the EA app, it checks Windows installation records. I can search across drives with **Ctrl+F** and mark games as favourites.

![Waypoint’s library showing installed games from multiple launchers](https://phillip.oiwoh.com/projects/waypoint/library.png)

**Matching a profile.** A game can appear in the library before it has compatible controls. Each profile describes the edition Waypoint expects and the controls it offers. For *Tactics*, Waypoint checks the Steam installation folder for the expected game program.

![Final Fantasy Tactics profile with controls and shortcut assignments](https://phillip.oiwoh.com/projects/waypoint/profile.png)

**Reading the battle.** Once I connect during a battle, Waypoint can tell which side each unit is on and compare its current health with its maximum. **Restore HP** heals injured allies who are still standing. It leaves enemies and fallen allies alone.

## What changed as I played

- **Final Fantasy Tactics** — Setting every enemy to one HP changed the battle before I picked a target. I kept **Enemies at 1 HP** and **One-Hit Kills** separate. With only the second control on, I took down an enemy in one hit even though it had more health than my attack would normally take away.
- **Final Fantasy IV** — The experience multiplier worked for one battle, then Waypoint disconnected. It now remembers my setting and shows **Waiting for data** until it can confirm the player data again.
- **Divinity: Original Sin 2** — My companions made a solo session look like multiplayer. We changed Waypoint to count connected players instead of party assignments.
- **Final Fantasy VII** — The 2013 and 2026 PC editions share a name but store party data differently. Each has its own profile.

![Compatibility view showing the supported game edition and build](https://phillip.oiwoh.com/projects/waypoint/compatibility.png)

## Controls and preferences

I can assign **F1** through **F12** or choose **None** to clear a shortcut. Waypoint checks for conflicts within each game, so I can reuse a key in another game. It saves shortcuts and layout preferences locally.

![Assigning a shortcut in Waypoint](https://phillip.oiwoh.com/projects/waypoint/shortcuts.png)

![Waypoint preferences, including compact rows for longer control lists](https://phillip.oiwoh.com/projects/waypoint/settings.png)

## Preview status

The Windows x64 preview includes **36 library entries and 46 profiles**. Some games have more than one launch option. *Baldur’s Gate 3*, for example, has separate profiles for DirectX 11 and Vulkan.

We ran 26 catalogue checks and 23 desktop checks, including a check for conflicting shortcuts. Individual controls still need testing in the matching game editions. The screenshots show a sample library.

Waypoint uses C# and Windows Forms on .NET Framework 4.8. Direct RimWorld support also requires the x64 .NET 10 runtime. Changes to items or progress can carry over into a save, so I keep a separate save slot for testing.
