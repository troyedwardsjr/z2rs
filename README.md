# z2rs

z2rs is a native port of Zelda II: The Adventure of Link (NES) for Windows, macOS, Linux, and Android. This repository hosts official binary releases.

You bring your own ROM. Nothing from the original game is distributed here. See [LEGAL.md](LEGAL.md) for the ROM policy and trademark notice.

On top of the original game, z2rs adds optional features:

- widescreen, with real scenery in the margins instead of a stretched picture
- HD graphics packs, with tiles at 2x to 8x, whole-character animation for Link, enemies and townspeople, and animated scenery
- two-player co-op with a second Link, on one machine or online
- save states, fast-forward, movie playback and gamepad support
- a randomizer that builds a new game from your ROM, with shuffled or generated overworlds, palaces, items, enemies and spells
- optional gameplay and display changes, many inspired by HoverBat's ZALiA remake, with an in-game options menu
- optional new areas: Parapa Annex, challenge rooms, hidden caves, two minigames, and Dark Isle with Grimhollow and an eighth palace
- camera zoom that follows Link while keeping the status bar at its normal size

Release announcement: [Moddable Zelda 2 PC / Web port with Online Multiplayer Co-op and Widescreen Released](https://x.com/troygentic/status/2101572848506573135). Chat and bug reports are on [Discord](https://discord.gg/buZrPenm6K) or in this repository's [Issues](https://github.com/troyedwardsjr/z2rs/issues).

## Play it

1. Download the archive for your system from the [releases page](https://github.com/troyedwardsjr/z2rs/releases). There are builds for Linux, macOS (Intel and Apple Silicon) and Windows. Unpack it.
2. Start the launcher: `z2rs-launcher.exe` on Windows, `z2rs.app` on macOS, `z2rs-launcher` on Linux.
3. Pick your Zelda II (USA) ROM and press Play.

The launcher also sets the window size, fullscreen, widescreen (16:10, 16:9 or 21:9 ultrawide), an HD pack folder, and local or online co-op. Its Enhancements tab turns on optional gameplay and display changes, and its ROM randomizer tab sets up a randomized game. Online co-op uses a public signalling server by default, so two players only need to agree on a room name.

The game remembers the last ROM it loaded, so after the first run you can start `z2rs` directly and it boots straight into the game. Dragging a ROM onto the game window still works. `HOW-TO-PLAY.txt` in each desktop archive lists the controls and where settings and saves are kept.

While Discord is running, the desktop build shows where you are in the game (area, levels, lives) on your Discord profile. `--no-discord`, or `"discord_presence": false` in the config file, turns that off.

For Android 8.0 and newer, the releases page also has `z2rs-<version>-android.apk`. Install it, pick your ROM in the app and press Play. It has an on-screen gamepad, works with Bluetooth and USB controllers, and can import an HD pack. Online co-op, the randomizer and the enhancements are not available on Android yet.

Only one dump passes the check, identified by the hash of the ROM body with the 16-byte iNES header stripped: CRC32 `BA322865`, SHA1 `11333adb723a5975e0ecca3aee8f4747aa8d2d26` (No-Intro USA). The file is only ever read in place.

Nothing in the archive is code signed. On macOS, right-click `z2rs.app` and choose Open the first time, or use Open Anyway in System Settings > Privacy & Security on newer versions. Windows SmartScreen wants More info and Run anyway, and on Linux the files may need `chmod +x`.

From a terminal you can skip the launcher:

```sh
./z2rs --rom /path/to/zelda2.nes --scale 3
./z2rs --fullscreen
```

`z2-signal`, the third binary in the archive, is the signalling server for online co-op. You only need it to host your own instead of using the public one.

## Controls

| Action | Player 1 | Player 2 (co-op) |
|---|---|---|
| A | `Z` | `G` |
| B | `X` | `F` |
| Start | `Enter` | `T` |
| Select | `Shift` (either one) | `R` |
| D-pad | arrow keys | `W` `A` `S` `D` |

`O` opens the in-game options menu. `Tab` fast-forward, `F5` save state, `F7` load state, `F6` next save slot, `P` pause, `.` single-step while paused, `F11` or `Alt+Enter` fullscreen, `Esc` leave fullscreen or quit. Gamepads work too.

## License

z2rs is proprietary software (All Rights Reserved). See [LICENSE](LICENSE) for terms. The license does not cover the original game, which you must supply yourself.
