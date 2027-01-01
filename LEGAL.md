# Legal & Asset Policy

z2rs does not include or distribute the original Zelda II: The Adventure of Link (NES) ROM, its bytes, or any assets extracted from it.

## Bring your own ROM

- Obtain Zelda II: The Adventure of Link (USA) from your own cartridge dump.
- Select the `.nes` file in the launcher, pass `--rom /path/to/zelda2.nes`, or set `Z2_ROM=/path/to/zelda2.nes`.
- z2rs verifies the file against the known-good No-Intro USA dump (body CRC32 `BA322865`, body SHA1 `11333adb723a5975e0ecca3aee8f4747aa8d2d26`; a 16-byte iNES header is stripped automatically) and rejects other files.
- Your ROM is only ever read locally in place and is never uploaded.

## Trademarks

Zelda II: The Adventure of Link and Nintendo Entertainment System are trademarks of Nintendo. z2rs is an independent project and is not affiliated with or endorsed by Nintendo.
