# VisionSoftReset-AutoSplitter

A [LiveSplit](https://livesplit.org/) Auto Splitting Runtime (ASR) autosplitter for **Vision Soft Reset**, written in [SplitScript](https://github.com/LiveSplit/SplitScript).

## Features

- **Auto Start**: Automatically starts the timer when in-game time (`Vars.playTime`) begins advancing outside of `title_scene`.
- **Auto Reset**: Automatically resets the timer when returning to the title screen (`title_scene`).
- **Game Time**: Syncs LiveSplit's Game Time directly with the game's internal `Vars.playTime`.
- **Boss Splits**: Optional split when a boss's health bar drops below `0`.
- **Ability (Decryptor) Splits**: Individually toggleable splits for all 40 Decryptors/abilities in `Vars.decryptors`.
- **Orb Splits**: Individually toggleable splits for `Orb 0` – `Orb 3` in `Vars.currentNodeData.orbs`.
- **Duplicate Split Protection**: Optional setting to ensure each ability or orb only triggers a split once per run (useful when rewinding time, using Soft Reset, or reloading).

## Settings

After loading the autosplitter in LiveSplit, open **Auto Splitter Settings** to configure:

- **Auto Start** *(default: `true`)* — Automatically starts the timer when in-game time (`Vars.playTime`) begins advancing outside of `title_scene`.
- **Auto Reset on Title Screen** *(default: `true`)* — Automatically resets the timer when returning to `title_scene`.
- **Split on Boss Defeat** *(default: `true`)* — Splits when `HUD.instance.bossHealthBar.health` drops from `>= 0` to `< 0`.
- **Only Split Each Item Once Per Run** *(default: `true`)* — Prevents re-splitting if an ability or orb is lost and re-acquired during the same run.
- **Orbs** *(default: `false`)* — Toggle splits for `Orb 0`, `Orb 1`, `Orb 2`, and `Orb 3`.
- **Abilities (Decryptors)** *(default: `false`)* — Toggle splits for any specific Decryptor/ability:
  - Charge Shot, Charge Magnet, Altered Shot, Soft Reset (Room Restart), Charge Grip, Wall Run, Spin Dodge, Spin Double, Twister Jump (Spin Dodge Jump), Chamber Focus, Heat Resist, Mental Recovery, Energy Claw, Strip Suit, Shell Escape (No Objections), Reveal Decryptors, Speed Boost, Engine Tune (Speed Boost Earlier), Vile Claw (Claw Breaks Charge Shot), Piercing Speed (Speed Boost Breaks Claw), Golden View (Show Important), Virus, Virus Wipe, Double Shot, Split Shot, Native Vision, Intermediate Flashback, Intuition, Multi Grenade, Glide, Energy Grenade Growth, Concentration, Piercing Shot, Burst Charge Shot, Resistance, Focus Energy, Harmful Aura, Defense, Deadly DPS, Grenade Flashback.

## Installation & Usage

1. Download the compiled `.wasm` file from the **Releases** page (or build the `.split` source file yourself using the **SplitScript** VS Code extension).
2. Open **LiveSplit** and right-click → **Edit Layout...**.
3. Click **+** → **Control** → **Auto Splitter**.
4. Double-click **Auto Splitter**, browse for the `.wasm` file, and enable **Settings** for the bosses, orbs, and abilities you want to split on.
5. Make sure your LiveSplit timer is set to compare against **Game Time** if you want to display `Vars.playTime`.