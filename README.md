# Burnout Revenge — Startup Movie Skip v3

**Created by Jack and Vee**

A PCSX2 cheat that lets you manually skip Burnout Revenge's three startup movies, without skipping the animated menu backgrounds.

## Compatibility

- Platform: PlayStation 2 (PCSX2)
- Region: NTSC-U
- Game serial: SLUS-21242
- ELF CRC: D224D348

## Installation

1. Extract `D224D348.pnach` into your PCSX2 cheats folder.
2. Remove or disable any previous versions of this startup movie skip cheat.
3. Enable cheats and enable **Startup Movie Skip - Sol v3** in the game's cheat settings, if your PCSX2 version displays individual cheats.
4. Fully shut down the game and boot it normally. Do not resume a save state made with an older version of the cheat.

## Usage

After the initial memory card check, briefly hold **START** on controller port 1 during each startup movie. Release START between movies.

The EA, Criterion and ATTR intro clips are targeted. Animated main menu backgrounds and other movies are excluded.

## How it works

The patch uses PCSX2 conditional codes to check the active movie, playback state and controller input. It sets the existing decoder's stop-request byte, allowing the game to complete its normal movie shutdown. No injected executable code or code caves are required.

## Notes

- v3 was confirmed working by Jack on PCSX2.
- Other game revisions and emulator configurations have not been verified.
- Includes only the cheat; no game files or copyrighted movie assets are included.
