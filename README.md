# TRaCK Arcade
Firmware for Ocean Battle Game
<p align="center">
  <img src="Media/track_arcade_logo.png" alt="TRaCK Arcade" width="520">
</p>

<p align="center">
  <b>A two-player tabletop arcade with lit 12×12 button grids, a central Brain, and a growing library of games.</b><br>
  Built by <a href="https://track.industries">TRaCK Industries</a>.
</p>

<p align="center">
  <img src="Media/Screenshots/Grid.png" alt="TRaCK Arcade: two player consoles connected to the Brain" width="800">
</p>

---

## What is TRaCK Arcade?

**TRaCK Arcade** started life as **Ocean Battle**, a one-of-a-kind electronic Battleship(R) style game I built as a gift for some dear friends of ours. It grew into a platform of games instead of just one. It’s two identical **Player Consoles** plug into a central **Brain** that runs every game, keeps score and referees play.

Each console has:

- a **12×12 grid of light-up buttons** (6 NeoTrellis connected in 3x3 grid) you tap to play
- a **3.5" colour screen** (portrait) for menus, scores and clocks
- a **rotary dial** for choosing options and confirming moves

That BTW is how this ALL started; I had a 4x4 Adafruit NeoTrellis and thought “what can I do with this?”. Ocean Battle was born.

The **Brain** holds all the game logic, decides every outcome, plays the sound, and pushes firmware updates to both consoles. New games arrive via over the air (OTA) updates. Did this because the friends I built this for live in a different state. I wanted them to be able to get updates because I know me, and I know I’m going to keep developing on it as new ideas/games come in to mind.

<p align="center">
  <img src="Media/Screenshots/system-hero.jpeg" alt="TRaCK Arcade: two player consoles connected to the Brain" width="800">
</p>
---

## Games

| Game | Players | What it is |
|---|---|---|
| **Ocean Battle** | 1-2 | 6x6, 8x8, 10x10 or 12x12 grid size with increasing number of ships to keep same ratio as originally 10x10 grade. Hide your fleet, hunt theirs. Board sizes, salvo mode and practice mode. This is the only game I spent time programming a ‘computer’ player so you could play 1 player. |
| **Connect X** | 2 | Drop chips to connect a line. Choose columns, rows and how many in a row. **Zero G** mode lets chips float where you tap. |
| **Reversi** | 2 | Flip your opponent's discs. 8×8, 10×10 or 12×12, hints, auto pass, **Anti** (fewest discs wins) and chess-clock timing. |
| **Pixel Sketch** | 2 | One player draws a secret word on the grid while the other guesses against a 60-second clock. Built-in word lists plus your own. |
| **Reaction Race** | 1–2 | Four reflex modes: Classic, Rule Rush, Tile Bash and Mind Trick. 1 player plays agains themself not the computer so no extra work here. |
| **Marvin Says** | 1–2 | Watch the colour sequence, tap it back. Solo, Race and Build modes. 1 player plays agains themself not the computer so no extra work here.  |
| **Checkers** | 2 | *New in v7.0.* 8×8 to 12×12 grid size, options to force jumps, flying kings, timed play. |

Every game has a **HOW TO PLAY** option on its setup screen with a QR code that opens its manual.

<p align="center">
<img src="Media/Screenshots/Games-menu.png" alt="Game Menu" width="240">
<img src="Media/Screenshots/how_to_play.png" alt="How TO Play" width="240">
<img src="Media/Screenshots/Reaction_Race.png" alt="ReactionRace" width="440">

</p>

---

## Manuals

| | |
|---|---|
| System Guide (setup, power, updates) | [docs/TRaCK-Arcade-System-Guide.html](docs/TRaCK-Arcade-System-Guide.html) |
| Ocean Battle | [track.industries/oceanbattle](https://track.industries/oceanbattle) |
| Connect X | [track.industries/connectx](https://track.industries/connectx) |
| Reversi | [track.industries/reversi](https://track.industries/reversi) |
| Pixel Sketch | [track.industries/pixelsketch](https://track.industries/pixelsketch) |
| Reaction Race | [track.industries/reactionrace](https://track.industries/reactionrace) |
| Marvin Says | [track.industries/marvinsays](https://track.industries/marvinsays) |
| Checkers | [track.industries/checkers](https://track.industries/checkers) |

---

## Updating your system

TRaCK Arcade updates itself. The Brain downloads the latest release listed in [`firmware/latest.json`](firmware/latest.json), installs it on both consoles over the link cables, then updates itself and restarts.

1. Put the Brain into **Update Mode**. Its screen shows a Wi-Fi network name (`TRaCKArcade-XXXX`) and an address.
2. Join that network from your phone (leave mobile data on), open the address, and press **Update**.
3. Wait for the consoles, then the Brain, to finish. Leave everything plugged in until it's done.

The Brain and both consoles must run the same firmware version or games won't start. Full steps are in the System Guide.

---

## Build your own

Everything needed to build a system will be in this repo soon.

| What | Where |
|---|---|
| Bill of materials | [hardware/bom/TRaCK-Arcade-BOM.xlsx](hardware/bom/TRaCK-Arcade-BOM.xlsx) |
| 3D print files (faceplates, bezels, Brain case insert, speaker grille) | [hardware/3d-print/](hardware/3d-print/) |
| OpenSCAD source (parametric) | [hardware/3d-print/scad/](hardware/3d-print/scad/) |
| PCB files (Brain and Console, rev C) | [hardware/pcb/](hardware/pcb/) |
| Wiring diagrams and build sheet | [hardware/wiring/](hardware/wiring/) |
| Build Manual | [docs/TRaCK-Arcade-Build-Manual.html](docs/TRaCK-Arcade-Build-Manual.html) |

<p align="center">
  <img src="Media/Screenshots/IMG_8489.jpeg" alt="Marvin Says" width="420">
  <img src="Media/Screenshots/IMG_0893.jpeg" alt="Brain face plate with link ports" width="420">
</p>

### Main parts

- **Brain:** ESP32-S3, colour TFT, two 10-pin link ports (Port A and Port B), power switch, game-reset button, speaker with DFPlayer Mini sound
- **Player Console (×2):** ESP32-S3 N16R8, 12×12 NeoTrellis grid, 3.5" ST7796 TFT on a lift-up hinge, EC11 rotary encoder
- **Link:** 10-way ribbon cables, Brain to each console

See the BOM for exact parts and quantities.

---

## Building the firmware

Firmware is written in Arduino C++ for the ESP32-S3.

| Sketch | Folder |
|---|---|
| Brain | `TRaCK_Arcade_Brain/TRaCK_Arcade_Brain.ino` |
| Console | `TRaCK_Arcade_Console/TRaCK_Arcade_Console.ino` |

**Arduino IDE settings** (Brain and both consoles):

| Setting | Value |
|---|---|
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 8M with spiffs (3MB APP/1.5MB SPIFFS) |
| Port | the `usbmodem` (native USB) port, not `usbserial` |

- **Consoles need TFT_eSPI set up**: `User_Setup_Select.h` loads `User_Setups/Setup202_OceanBattle.h`, and that file must contain `#define SMOOTH_FONT`.
- **`protocol.h` must be identical** in both sketch folders.
- **Versions:** `FW_VERSION` is major×100 + minor (v6.0 = `600`). A new game bumps the major number; everything else bumps the minor.
- **Release binaries:** updated files located in the release notes artifacts section. Current release files in **Latest** release.

---

## Release history

| Version | Highlights |
|---|---|
| v7.0 | Checkers|
| v6.0 | Marvin Says; two-page Games menu |
| v5.0 | Reaction Race; HOW TO PLAY on every game |
| v4.01 | Smooth fonts across every screen |
| v4.0 | Pixel Sketch |
| v3.0 | Reversi |
| v2.01 | Connect X Zero G |
| v2.0 | Games menu and Connect X |
| v1.8 | First over-the-air release (Ocean Battle) |

Full notes are on the [Releases](../../releases) page.

---

## License

<!-- TODO: choose a license (for example MIT for firmware, CC BY-NC for hardware files) and add a LICENSE file. -->
To be added.

---

<p align="center"><sub>TRaCK Arcade · © TRaCK Industries</sub></p>
