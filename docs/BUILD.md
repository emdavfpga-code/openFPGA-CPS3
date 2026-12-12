# Building the Pocket CPS-3 cores

Both Quartus projects target the Analogue Pocket Cyclone V 5CEBA4F23C8 and use the revision `ap_core`. The release builds used Quartus Prime Lite 23.1std.0 Build 991 with Cyclone V device support.

| Project | Games using this build | v0.2.0 bitstream SHA-256 |
| --- | --- | --- |
| `test6/fpga/ap_core.qpf` | Street Fighter III: New Generation and Red Earth | `b046def8ba7e7ecb1d66bc294a1ec1e3150c1540b59b8092460625d3654a97d1` |
| `third-strike/fpga/ap_core.qpf` | Street Fighter III: 2nd Impact, 3rd Strike, JoJo's Venture, JoJo: Heritage for the Future | `b61bf60162955f0f4341ea7ce7e20e64c3b2f8f253056f94c2f1f2b827699b01` |

Download and extract [the corresponding source archive](https://github.com/emdavfpga-code/openFPGA-CPS3/releases/download/v0.2.0/EmDav-CPS3-Source-v0.2.0.zip). Paths below are relative to its extracted source tree.

## Build

Keep the directories together. Both projects resolve shared HDL via `../../donor` relative to the project directory. Each project contains its own pin assignments, timing constraints, Pocket clocks, memory initialization inputs and local RTL. The included hexadecimal coefficient file is the audio filter. The included MIF initializes the framework's build-identification table.

In PowerShell with Quartus on your PATH, run the desired command from this directory.

```powershell
.\Build-Pocket.ps1 -Variant test6
.\Build-Pocket.ps1 -Variant third-strike
```

On Windows, `-QuartusBin` can point to your installation's `quartus/bin64` directory. Each command runs map, fit and assembly, converts the RBF to Pocket bit order, then requests a static timing report. The converted file is `output_files/bitstream.rbf_r` under the selected project. The retained release hashes above identify the published binaries. The APF pre-flow hook records build time when invoked, so a clean rebuild can produce a different binary hash. A successful assembly produces an FPGA image. Evaluate the timing reports and verify a changed build on hardware.

## Timing status

Both v0.2.0 builds miss setup on the 96 MHz game clock at the slow corners: -2.17 ns worst slack for `test6` and -2.08 ns for `third-strike`. Hold checks and the other clocks pass. Quartus therefore still prints "Timing requirements not met".

## Port changes

The Pocket wrapper handles APF data slots, reset, controllers, video, audio, and the progress display. The loader accepts a packed game image through the Pocket bridge. Files under `cps3_palette` adapt the game, palette, sprite and character paths to Pocket memory. The SDRAM wrapper handles mobile SDRAM initialization and aligns BIOS readback. The Test6 memory map supports the 44 MiB SIMM sets.

The 3rd Strike variant retains the 16 MiB program and lower 30 MiB of graphics in SDRAM. Two CellularRAM devices hold the next 32 MiB of graphics. The car bonus-stage artwork (graphics pages 188-191) also stays in CellularRAM. Pages 160-163 (2 MiB) are read from the SD card through a four-page LRU cache, and Character and Palette DMA wait until the page they need is resident. The other large games leave both ranges blank. See `core/mobile/cps3_pocket_map.v`, `core/mobile/cps3_third_ext.v`, `core/third_tail_cache.sv` and `core/memory_instance.svh` in the 3rd Strike project.

## Dependencies and notices

- The CPS-3 donor is javi-ivaj/cps3-fpga at commit `923d1ba3a60dbc17c196581a81f377588e194a7b`. Its README credits JTFRAME by José Tejada (Jotego), upstream revision `7d55a29a56bc28a9a038ebd52e48fdb769c8d55d`, and the SH7604 by Sergiy Dvodnenko (srg320). The shared donor directory contains the files needed by these Quartus builds. [Upstream revision](https://github.com/javi-ivaj/cps3-fpga/tree/923d1ba3a60dbc17c196581a81f377588e194a7b) · Upstream credits · CPS-3 license · JTFRAME license
- The Pocket integration adapts EmDav's Namco System 2 APF wrapper and includes the December 2026 CPS-3 Pocket changes described above. Source files retain their authorship and license notices.
- Analogue's Pocket Framework is under each project's `fpga/apf` directory. Its license notice appears at the start of `apf_top.v`. APF notice · [Referenced Pocket EULA](https://www.analogue.link/pocket-eula)
- Intel/Altera notices accompany the Quartus project and the generated IP source for the Cyclone V PLL and I/O blocks. Install the matching Quartus tools and device libraries to rebuild these components. Quartus project notice

