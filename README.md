# Capcom CPS-3 for Analogue Pocket

**v0.3.0 · Pocket port by EmDav**

All six games on Capcom's CPS-3 arcade hardware, played on a physical Analogue Pocket. Each game has its own entry under **Arcade**, and all six are also available from one launcher under **Arcade Multi → Capcom CPS 3**.

| Street Fighter III: New Generation | Street Fighter III: 2nd Impact | Street Fighter III: 3rd Strike |
| --- | --- | --- |
| ![New Generation](docs/images/cps3sf1.png) | ![2nd Impact](docs/images/cps3sf2.png) | ![3rd Strike](docs/images/cps3sf3.png) |

| Red Earth | JoJo's Venture | JoJo: Heritage for the Future |
| --- | --- | --- |
| ![Red Earth](docs/images/cps3re.png) | ![JoJo's Venture](docs/images/cps3jojo.png) | ![Heritage for the Future](docs/images/cps3jojoba.png) |

## What's new in v0.3.0

- **Better timing on the 96 MHz game clock** in 3rd Strike, 2nd Impact, JoJo's Venture and Heritage for the Future. Compared with v0.2.0, the total worst-case timing miss is down by about 63% and the worst single path improved from 2.08 ns to 1.65 ns. This gives more margin on slower or hotter units. It does not add features or change gameplay.
- **New Generation and Red Earth** use the same FPGA build as v0.2.0.

## What was new in v0.2.0

- **Three more games:** Street Fighter III: 2nd Impact, JoJo's Venture and JoJo's Bizarre Adventure: Heritage for the Future.
- **3rd Strike car bonus stage fixed.** The background and car no longer flicker while you hit the car.
- **Faster loading.** On the test Pocket, 3rd Strike loads in about 1 minute 43 seconds (previously about 2:04) and the JoJo games in about 1 minute 20 seconds.
- **Cleaner loading screen and menus**, plus Test and Service cabinet buttons in Core Settings.
- **Six-game launcher** under Arcade Multi.
- **Timing cleanup.** Clock-domain crossing warnings were resolved. One timing miss remains; see Known issues.

## Pocket screenshots

| Street Fighter III: 2nd Impact | JoJo's Venture | JoJo: Heritage for the Future |
| --- | --- | --- |
| ![2nd Impact title](docs/screenshots/20261211_084251.png) | ![JoJo's Venture title](docs/screenshots/20261211_083027.png) | ![Heritage for the Future title](docs/screenshots/20261211_084006.png) |
| ![2nd Impact fight](docs/screenshots/20261211_084306.png) | ![JoJo's Venture fight](docs/screenshots/20261211_083045.png) | ![Heritage for the Future fight](docs/screenshots/20261211_084017.png) |

| Street Fighter III: 3rd Strike | 3rd Strike versus screen | 3rd Strike fight |
| --- | --- | --- |
| ![3rd Strike title](docs/screenshots/20261209_073628.png) | ![Alex and Dudley versus screen](docs/screenshots/20261209_073326.png) | ![Alex and Dudley fighting](docs/screenshots/20261209_073349.png) |

| Red Earth | Character select | Red Earth fight |
| --- | --- | --- |
| ![Red Earth title](docs/screenshots/20261209_073805.png) | ![Leo on the selection screen](docs/screenshots/20261209_073818.png) | ![Leo fighting Hauzer](docs/screenshots/20261209_073839.png) |

## Install

1. Download **EmDav-CPS3-Pocket-v0.3.0.zip** from [Releases](https://github.com/emdavfpga-code/openFPGA-CPS3/releases) and extract it on your computer.
2. Merge the **Cores**, **Platforms** and **Assets** folders into the root of your Pocket microSD. Keep **Tools/CPS3** on your computer. Pocket OS 1.1 or later is required.
3. Build the game images from your own game and no-CD BIOS dumps with the included packer (below) and copy them to the folders in the table. The release contains no game ROMs, BIOS dumps or prepacked images.
4. Eject the card safely, start the Pocket, and open **openFPGA → Arcade** or **Arcade Multi → Capcom CPS 3**. Press **Select** to insert a credit, then **Start**.

**Upgrading from v0.1.0 or v0.2.0:** copy over the old files. Existing entries are replaced rather than duplicated, and your existing packed images still work.

## Games and ROM filenames

| Game | `-Game` | No-CD set | Arcade entry image | Size in bytes |
| --- | --- | --- | --- | --- |
| Street Fighter III: New Generation (1997) | `sfiii` | `sfiiin` or `sfiiina` | `Assets/cps3sf1/common/sfiii.rom` | 46,661,664 |
| Red Earth (1996) | `redearth` | `redearthn` | `Assets/cps3re/common/redearth.rom` | 46,661,664 |
| Street Fighter III: 2nd Impact (1997) | `sfiii2` | `sfiii2n` | `Assets/cps3sf2/common/sfiii2.rom` | 84,410,400 |
| Street Fighter III: 3rd Strike (1999) | `sfiii3` | `sfiii3n` | `Assets/cps3sf3/common/sfiii3.rom` | 84,410,400 |
| JoJo's Venture (1998) | `jojo` | `jojonr2` | `Assets/cps3jojo/common/jojo.rom` | 84,410,400 |
| JoJo: Heritage for the Future (1999) | `jojoba` | `jojobanr2` | `Assets/cps3jojoba/common/jojoba.rom` | 84,410,400 |

For the six-game launcher, put the same images together in `Assets/cps3multi/common/`.

Archive layouts and revisions vary across MAME collections. The packer identifies each chip by SHA-1 and lists anything missing before it writes an image. Full chip names and hashes are in `Tools/CPS3/cps3_sets.json`.

## Pack a game on Windows

Open PowerShell in the extracted release folder and substitute your own paths:

```powershell
$archives = @('C:\Roms\sfiii3n.zip', 'C:\Roms\sfiii3.zip')
& .\Tools\CPS3\Pack-Cps3.ps1 -Game sfiii3 -Source $archives -OutputFile .\sfiii3.rom
```

Use the `-Game` value from the table for the other games. If your no-CD set already contains every chip, one archive is enough. If Windows blocks the script, run `Set-ExecutionPolicy -Scope Process Bypass` in that window first.

## Controls

| Pocket | Street Fighter III, Red Earth | JoJo games |
| --- | --- | --- |
| D-pad | Move / select | Move / select |
| A / B / X | Light / medium / heavy punch | Light / medium / heavy attack |
| Y | Light kick | Stand |
| L / R | Medium / heavy kick | Not used |
| Select / Start | Insert credit / start | Insert credit / start |

**Game test menu:** open **Core Settings → Cabinet buttons**, choose **Test pressed**, return to the game briefly, then set it back to **Released**.

## Known issues

- **One timing miss remains.** At Quartus's slow-silicon corners, the 96 MHz game clock misses its setup target by up to about 1.65 ns in the build used by 3rd Strike, 2nd Impact and the JoJo games, and by about 2.2 ns in the one used by New Generation and Red Earth. All hold checks and the other clocks pass. The builds play correctly on the test Pocket, but another unit, or a hot one, could behave differently. Please report crashes or graphics corruption.
- **Settings and unlocks are not saved after power-off.** Test-menu changes and secret characters last for the session only.
- **Keep the microSD inserted while playing.** 3rd Strike reads some graphics from the card during play.
- **Sleep is not supported.**
- **Test coverage is limited to one Pocket.** Every game has been played, but full completion, every matchup and long sessions have not been certified.
- **2nd Impact:** leave Screen Mode at NORMAL. Widescreen output is not supported.

## Troubleshooting

- **Missing required chips.** Supply the matching parent set as well as the no-CD set, and compare hashes with `cps3_sets.json`.
- **The image does not appear.** Check the assets folder, filename and exact size.
- **Reporting a problem.** Include the Pocket OS version, game and region, release version, which launcher you used, and where the problem happens. A screenshot helps.

## Source and credits

Each release includes **EmDav-CPS3-Source-v0.3.0.zip** with both Quartus projects, shared HDL, the build script and notices, and **SHA256SUMS.txt**. [Quartus build guide](docs/BUILD.md)

Pocket port and hardware testing by **EmDav**. The source derives from [javi-ivaj's CPS-3 FPGA project](https://github.com/javi-ivaj/cps3-fpga/tree/923d1ba3a60dbc17c196581a81f377588e194a7b), with JTFRAME by José Tejada (Jotego) and SH7604 work by Sergiy Dvodnenko (srg320). ROM set definitions follow [MAME](https://github.com/mamedev/mame). Licensed under GPL-3.0; third-party notices are in the source archive. The arcade games and their artwork belong to their respective rights holders.

## Support

This core is free and always will be. If you'd like to support my Pocket porting work, you can [buy me a coffee](https://buymeacoffee.com/emdavfpgav).

<a href="https://buymeacoffee.com/emdavfpgav"><img src="https://raw.githubusercontent.com/emdavfpga-code/openFPGA-Battletoads/1a2ee0d9f5565688d263b91995d32ef1c2679331/docs/images/buy-me-a-coffee-qr.png" alt="Buy Me a Coffee QR code" width="180"></a>
