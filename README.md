# Waypoint Trainer

By Phillip Oiwoh

A Windows trainer for offline, single-player games. Waypoint brings my games together across launchers and gives me a set of controls for each supported edition.

**Private preview · v0.166.0**

This repository is a showcase. The trainer and its source code are private. There’s no public download.

[Read the case study](https://phillipoiwoh.com/projects/waypoint) · [Browse the screenshots](https://phillipoiwoh.com/projects/waypoint#screens) · [Playtesting Final Fantasy Tactics](https://phillipoiwoh.com/projects/waypoint#playtesting)

## How I built Waypoint

I chose which parts of each game I wanted to change and designed the controls around how I played. I used Codex to research how the games stored their data, write most of the code and run checks.

### Objective

I wanted to learn how to read and change the data behind games I already owned. In *Final Fantasy Tactics: The Ivalice Chronicles*, could I defeat an enemy in one hit without weakening every other enemy on the field?

### Investigation

I started with Steam’s installation records to find the game folder and check the edition against its Waypoint profile. Two units can have the same health, so identifying the right one meant matching its level, health and magic points in game memory to the numbers on screen.

### Implementation

I built a Windows app that reads and changes live game data. In *Tactics*, one control weakens every enemy. Another changes the damage only when an attack lands. I can toggle either one mid-battle with a click or a keyboard shortcut, without restarting the game or installing a mod.

### Verification

I tested Waypoint by playing the games. I could see the results on screen and compare them with what I expected each control to do. Playing through several battles also helped me catch changes that worked at first and then stopped.

## Inside Waypoint

I can search across launchers with **Ctrl+F**, mark games as favourites and check which edition a profile supports before connecting.

![Waypoint’s library showing installed games from multiple launchers](https://phillipoiwoh.com/projects/waypoint/library.png)

![Final Fantasy Tactics profile with controls and shortcut assignments](https://phillipoiwoh.com/projects/waypoint/profile.png)

## Playtesting Final Fantasy Tactics

### What changed as I played?

**One hit, one target**

At first, every enemy was down to one HP before I’d even picked a target. Once I added **One-Hit Kills**, I could defeat an enemy at full health in a single hit while the others kept their health.

**Who gets healed?**

I wanted **Restore HP** to heal injured allies who were still standing. In a separate check, one injured ally returned to full health. Everyone else’s health stayed the same.

**Another move in the same turn**

Sometimes I wanted to move again after attacking. I gave movement and actions separate switches so I could choose which limit to change. With both on, I could move and act again before choosing **Wait**.

## What other games taught me

### Between battles

In *Final Fantasy IV*, the experience multiplier worked for one battle, then Waypoint disconnected. The logs showed it had lost track of the player data. I changed Waypoint to remember my setting and show **Waiting for data** until it could confirm the player data again.

### One player, several characters

When I connected to a solo game of *Divinity: Original Sin 2*, Waypoint thought I was playing multiplayer. It was counting party assignments, so my companions could trigger the warning. Once I changed the check to count connected players, I could play alone with a full party.

### One library across launchers

My games were spread across drives. Waypoint follows the folder paths recorded by Steam and Epic Games and checks Windows installation records for Ubisoft Connect and the EA app.

Different spellings of *Assassin’s Creed II* gave me two entries for the same game. The 2013 and 2026 PC editions of *Final Fantasy VII* share a title but store party data differently. Waypoint now groups known variations of a title while keeping separate profiles for those editions.

![Compatibility view showing the supported game edition and build](https://phillipoiwoh.com/projects/waypoint/compatibility.png)

## Controls and preferences

I can assign **F1** through **F12** or choose **None** to clear a shortcut. Waypoint checks for conflicts within each game, so I can reuse a key in another game. It saves shortcuts and layout preferences locally.

![Assigning a shortcut in Waypoint](https://phillipoiwoh.com/projects/waypoint/shortcuts.png)

![Waypoint preferences, including compact rows for longer control lists](https://phillipoiwoh.com/projects/waypoint/settings.png)

## A private preview

Version 0.166 includes **36 library entries and 46 profiles**. Some games need more than one profile. *Baldur’s Gate 3*, for example, has separate ones for DirectX 11 and Vulkan.

The preview passed 26 catalogue checks and 23 desktop checks, including a check for conflicting shortcuts. I’m still testing individual controls in different games and editions.

The screenshots use a sample library. My installed games, artwork cache and play history stay on my PC. There’s no public download yet.

Waypoint uses C# and Windows Forms on .NET Framework 4.8. Direct RimWorld support also requires the x64 .NET 10 runtime. Changes to items or progress can carry over into a save, so I keep a separate save slot for testing.
