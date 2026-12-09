# Capcom CPS-3 for Analogue Pocket

**Proof of Concept v0.1.0 · Pocket port by EmDav**

Three games on Capcom’s CPS-3 arcade hardware have been played on a physical Analogue Pocket. Each has its own Arcade entry, assets folder and wolf card. New Generation and Red Earth share one FPGA build. The larger 3rd Strike image uses a separate memory implementation.

| Street Fighter III: New Generation | Red Earth | Street Fighter III: 3rd Strike |
| --- | --- | --- |
| ![New Generation wolf card](docs/images/cps3sf1.png) | ![Red Earth wolf card](docs/images/cps3re.png) | ![3rd Strike wolf card](docs/images/cps3sf3.png) |

## Pocket screenshots

### Street Fighter III: 3rd Strike — Fight for the Future

| Title screen | Alex vs. Dudley | Gameplay |
| --- | --- | --- |
| ![3rd Strike title screen](docs/screenshots/20261209_073628.png) | ![Alex and Dudley on the versus screen](docs/screenshots/20261209_073326.png) | ![Alex and Dudley fighting](docs/screenshots/20261209_073349.png) |

### Red Earth

| Title screen | Character select | Gameplay |
| --- | --- | --- |
| ![Red Earth title screen](docs/screenshots/20261209_073805.png) | ![Leo on the character selection screen](docs/screenshots/20261209_073818.png) | ![Leo fighting Hauzer](docs/screenshots/20261209_073839.png) |

## Install

1. Download **EmDav-CPS3-Pocket-v0.1.0.zip** from [Releases](https://github.com/emdavfpga-code/openFPGA-CPS3/releases). Extract it on your computer.
2. Merge the extracted **Cores**, **Platforms** and **Assets** folders into the root of your Pocket microSD. Keep **Tools/CPS3** on your computer for packing images. These launchers require Pocket OS 1.1 or later.
3. Build the game images from your own game and no-CD BIOS dumps using the included packer. Copy each image into its own folder below. The release contains no game ROMs, BIOS dumps or prepacked game images.
4. Safely eject the card. For the first 3rd Strike test, fully power off the Pocket and turn it back on. Open **openFPGA → Arcade**, choose the game, and select its `.rom` file. Press **Select** to insert a credit, then **Start**.

## Games and ROM filenames

| Pocket game | Matching MAME parent / no-CD set | No-CD BIOS filename | Packed image on the card |
| --- | --- | --- | --- |
| Street Fighter III: New Generation (1997) | `sfiii.zip` / `sfiiin.zip` | `sfiii_asia_nocd.29f400.u2` | `Assets/cps3sf1/common/sfiii.rom` |
| Red Earth (1996) | `redearth.zip` / `redearthn.zip` | `redearth_asia_nocd.29f400.u2` | `Assets/cps3re/common/redearth.rom` |
| Street Fighter III: 3rd Strike – Fight for the Future (1999) | `sfiii3.zip` / `sfiii3n.zip` | `sfiii3_japan_nocd.29f400.u2` | `Assets/cps3sf3/common/sfiii3.rom` |

The tested 3rd Strike set is the June 8, 1999 Japanese no-CD revision. Archive layouts vary across MAME collections. The packer identifies the required chips by SHA-1 and prints missing filenames and hashes before it writes an image. The full per-chip filenames, lengths and SHA-1 values are in `Tools/CPS3/cps3_sets.json`.

## Pack a game on Windows

Open PowerShell in the extracted release folder. Substitute the paths to your archives. For example, to pack 3rd Strike:

```powershell
$archives = @('C:\Roms\sfiii3n.zip', 'C:\Roms\sfiii3.zip')
& .\Tools\CPS3\Pack-Cps3.ps1 -Game sfiii3 -Source $archives -OutputFile .\sfiii3.rom
```

For New Generation use `-Game sfiii`; for Red Earth use `-Game redearth`. Change both the archive paths and output filename accordingly. Completed New Generation and Red Earth images are **46,661,664 bytes** each. 3rd Strike is **84,410,400 bytes**. If you already use a verified development build, you can copy its matching packed game file to the corresponding new folder.

## Controls

| Pocket control | Arcade function |
| --- | --- |
| D-pad | Move / select |
| A / B / X | Light / medium / heavy punch |
| Y / L / R | Light / medium / heavy kick |
| Select / Start | Insert credit / start |

## Hardware and test coverage

All three games were individually reported playable on Pocket. The 3rd Strike image also passed 41 chip-hash checks. A software reference reached a fight, and an RTL simulation booted the Japanese BIOS and executed the game program. These checks cover different parts of the port. Full-game completion, every matchup, long-session stability and operation across multiple Pocket units have not been certified. Timing closure remains open.

3rd Strike stores the program and lower 30 MiB of graphics in SDRAM, another 32 MiB of graphics in the Pocket’s two CellularRAM devices, and reads the final 2 MiB through a two-page SD cache. The same game image must remain available on the card while playing. The two smaller games use the shared SDRAM build.

## Troubleshooting

- **Missing required chips.** Supply the matching parent set and the no-CD BIOS set listed above. Compare the individual filenames and hashes against `cps3_sets.json`.
- **The image does not appear.** Check the game’s assets folder, file extension and exact file size. Open the launcher for that specific game.
- **A previous development build also appears.** The New Generation and Red Earth public entries use different platform IDs from the older shared CPS-3 launcher. Existing packed images can be copied into the new folders.
- **Reporting a problem.** Include the Pocket OS version, game and region, release version, and where the problem happens. A title-screen, character-select or in-game screenshot helps identify the failing stage.

## Source and credits

The [release downloads](https://github.com/emdavfpga-code/openFPGA-CPS3/releases) include **EmDav-CPS3-Source-v0.1.0.zip**, containing both Quartus projects, shared HDL, build scripts and notices, and **SHA256SUMS.txt** for the two downloads. [Quartus build guide](docs/BUILD.md)

Pocket port and hardware testing by **EmDav**. The source derives from [javi-ivaj’s CPS-3 FPGA project](https://github.com/javi-ivaj/cps3-fpga/tree/923d1ba3a60dbc17c196581a81f377588e194a7b), with JTFRAME by José Tejada (Jotego) and SH7604 work by Sergiy Dvodnenko (srg320). The source archive includes the applicable third-party notices. The arcade games and their artwork belong to their respective rights holders.

