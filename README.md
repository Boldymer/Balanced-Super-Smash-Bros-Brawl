# Balanced-Super-Smash-Bros-Brawl
# SSBB Balance & Moveset Overhaul

A custom gameplay and balance pack for *Super Smash Bros. Brawl* built with **PSA Compressor** and tested in **Dolphin Emulator**, designed to be distributed cleanly on GitHub as modified files and documentation rather than a full game ISO.

## Overview & Key Changes
Almost the entire roster has been heavily reworked and rebalanced, combining moveset/article adjustments with global slip/tripping tweaks:

* **Broad Roster Rebalance:** Nearly every character has extensive moveset, hitbox/windbox, and gameplay adjustments.
* **Meta Knight:** Adjustments to special move logic and subroutines (such as *Dimensional Cape* behavior) alongside broader balance updates.
* **Mario:** Tweaks to *F.L.U.D.D.* water blast behavior (Article 3, `Special Offensive Collision` with `Damage=0`, size/knockback/windbox settings).
* **Falco:** Modifications to *Blaster* laser projectiles and their associated article/collision parameters.
* **Tripping / Slip Actions:** Adjustments to slip-related actions (`Slip`, `SlipDash`, `SlipTurn`) in `Fighter.pac` to address random tripping behavior.

## Roster Status
* **Nearly All Other Fighters:** Heavily modified and rebalanced.
* **Unchanged Fighters:** **Lucario**, **Olimar**, **Diddy Kong**, **Pikachu**, **Pit** **Mr. Game & Watch**, and **R.O.B.** are left untouched.

## Installation (Dolphin Disc Extraction Method)
Because this repository only shares modified mod files and guides (and **no game ISO or full original game files**), apply the pack onto your own copy of *Super Smash Bros. Brawl* as follows:

1. **Extract the disc contents in Dolphin:** Right-click your *Super Smash Bros. Brawl* game entry in **Dolphin Emulator** and select **Extract Files** to dump the disc's internal filesystem (system and data folders) into a working folder on your PC.
2. **Navigate to the `fighter` folder:** Inside the extracted disc structure, open **`DATA > files > fighter`** (where `Fighter.pac` and each character's subfolder live).
3. **Download and copy the modified files:** Download the release archive from **Releases**, extract it, and copy the modified `.pac` files (such as `Fighter.pac` and edited `Fit[Character].pac` files) into their matching paths inside `DATA > files > fighter`, overwriting when prompted.
4. **Test and keep backups:** Always keep a clean backup of your original ISO/disc files and untouched `.pac` files before applying changes, then launch/test in Dolphin to verify your modifications.

## Disclaimer
This project contains only modified `.pac` / mod files and documentation. You must supply your own legal copy of *Super Smash Bros. Brawl* to use it.
