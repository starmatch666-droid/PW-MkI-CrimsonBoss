# PW-Mk.I Crimson Boss Edition

A data-only Project Wingman mod that turns the playable PW-Mk.I into a
boss-inspired loadout without replacing aircraft models or other game assets.
Two variants are provided.

## Features

- Railgun fires five projectiles per trigger pull.
- Railgun cooldown: 15 seconds.
- Railgun ammunition stays at the original 30.
- BML-U cooldown: 20 seconds.
- BML-U ammunition stays at the original 32 and keeps its 44-target ceiling.
- Adds EUFB as a fourth fixed weapon and fourth hardpoint definition.
- EUFB cooldown: 35 seconds and ammunition stays at the original 2.
- PW-Mk.I handling improvements:
  - Max speed: 4800
  - Acceleration: 220
  - Roll speed: 350 (original)
  - Turn speed: 220
  - Yaw speed: 25

The normal Railgun and BML-U rows remain unchanged. Their boss versions are
separate rows used only by the PW-Mk.I.

## Variants

### `PW-MkI_CrimsonBoss_P.pak`

Weapon changes plus the handling improvements listed above. Roll speed remains
at the original value of 350.

### `PW-MkI_CrimsonBoss_WeaponsOnly_P.pak`

Same weapon and hardpoint changes, but every PW-Mk.I `BaseStats` value remains
exactly as shipped in the original game. Use this if you want stock airframe
handling.

Install only one of the two packages at a time.

## Installation

1. Download one variant from the latest release or `dist/`.
2. Copy it into:

   `Project Wingman/ProjectWingman/Content/Paks/~mods/`

3. Fully restart the game.
4. Select the PW-Mk.I in the hangar and enter a mission.

## Uninstallation

Remove the installed variant from the `~mods` folder and restart the game.

## Compatibility

- Built for the current Steam release of Project Wingman (UE 4.27, Pak V11).
- This is a data-only DataTable mod and does not contain replacement models.
- The old 2021 `AllPlanes2Seat` mod is not compatible with the current game:
  its bundled SPEAR skeletal mesh causes a serialization-size mismatch.
- Do not leave incompatible `.pak` files in subdirectories under `Paks`;
  Unreal may still discover and mount them.

## Notes

This is a player-controlled approximation of the boss loadout. It does not add
Crimson 1's AI behavior, scripted multi-burst sequencer, or plasma-orb attack.

## SHA-256

Enhanced handling:

`D2C39FBC74BEA99868501F0F3C4F26C2E67FBF8804FDAFE3A1AC7D0003F1D785`

Stock airframe:

`556C12140B828B3EEDEBD99233A5873EF069D59C20DB66D88436A9E47DE8F490`
