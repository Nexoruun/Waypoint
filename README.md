# Waypoint Trainer

By Phillip Oiwoh

Waypoint is a Windows desktop application for offline, single-player games. It brings game profiles, configurable controls and keyboard shortcuts together in one library. You can find an installed game, check which edition Waypoint recognises and choose the controls you want to use while playing.

**Preview only.** I’m still developing Waypoint. The source and executable are private, and there’s no public download.

[Portfolio case study](https://phillip.oiwoh.com/projects/waypoint) · [Project updates](https://github.com/Nexoruun/Waypoint)

## What I learned about game memory

I started building Waypoint to learn how to read and manipulate game memory. One of my first lessons came from *Final Fantasy Tactics: The Ivalice Chronicles*. At full health, a character’s current and maximum HP were identical. Watching which value dropped when they took damage told me more than looking at either number on its own.

Changing the current HP in memory let me heal a character. Keeping them alive was trickier. Even if Waypoint restored their health after every hit, a single blow could still take them down to zero. I had to account for when the game checked for a knockout and when Waypoint applied the change.

Timing also changed how a fight played out. To defeat an enemy in one hit, I first set every enemy’s HP to one. It worked, but I’d changed the whole battle before I’d even picked a target. Changing the damage as the hit landed let me leave the other enemies alone. I kept both options in Waypoint.

## From one game to a library

As I added more games, I wanted to keep the things I did every time in one place. I built the library in C# with Windows Forms. It looks for local installations from Steam, Epic Games, Ubisoft Connect and the EA app. I can press **Ctrl+F** to find a game or keep it in my favourites.

![Waypoint game library](https://phillip.oiwoh.com/projects/waypoint/library.png)

Finding a game is only the first step. The 2013 and 2026 PC editions of *Final Fantasy VII* store the party’s information differently. Each needs its own profile. Even within a single release, *Baldur’s Gate 3* has separate profiles for DirectX 11 and Vulkan.

Waypoint checks the running game against the selected profile before enabling its controls. If a game update changes the build, I may need to revise that profile.

![Game profile and available controls](https://phillip.oiwoh.com/projects/waypoint/profile.png)

![Supported edition and compatibility information](https://phillip.oiwoh.com/projects/waypoint/compatibility.png)

## Shortcuts I can change

I can assign a function key from **F1** through **F12** or choose **None** to clear a shortcut. Waypoint checks for conflicts within that game and remembers my choices locally. That lets me reuse a key in another game without changing my setup for Tactics.

![Configuring a game shortcut in Waypoint](https://phillip.oiwoh.com/projects/waypoint/shortcuts.png)

I added a compact layout for games with a long list of controls. After saving that preference I can close Waypoint, reopen it and pick up where I left off.

![General settings in Waypoint](https://phillip.oiwoh.com/projects/waypoint/settings.png)

## Current support

The Windows x64 preview (v0.166.0) includes **36 library entries and 46 profiles**. Some entries cover several editions or launch options. A scan can also find games that have no profile yet.

The app uses .NET Framework 4.8. Direct RimWorld support also requires the x64 .NET 10 runtime.

I’m still checking individual controls in gameplay and reviewing compatibility as games change. Experimental controls may behave differently between builds. Changes to items or progress can carry over into a save, so I keep a separate save slot when trying them.
