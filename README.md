# NanoVNA-S

A visual refresh for the NanoVNA-H: a new home screen, flat full-screen menus
and switchable color themes. It is a new look, not a reduced instrument — the
full VNA (S11/S21, Smith chart, phase, calibration) is one tap away.

Firmware for the NanoVNA-H, based on [NanoVNA-D](https://github.com/DiSlord/NanoVNA-D) by DiSlord, which is itself based on edy555's NanoVNA. Target: **NanoVNA-H (STM32F072, 2.8")**. Version 1.0.0.

<p align="center"><img src="docs/home-bars.png" width="320"> <img src="docs/home-line.png" width="320"></p>

## Home screen (BEST SWR)

- **Big readout of the lowest SWR** in the band, colored: green < 1.5, yellow < 2.5,
  orange < 4, red above. Below it, the frequency of the minimum.
- **R / X** at the best-match point.
- **SWR graph** across the whole sweep (scale 1–4, guide lines at 1.5 / 2 / 3).
  **Tap the graph** to switch bars ⇄ line (a continuous line, colored by SWR).
  The best point is marked white (in bar mode).
- **Amateur bands:** 160 m … 70 cm plus CB, picked with the BAND key or the lever
  (up/down changes band). The header shows the band name or `CUSTOM`, and the range.
- Calibration indicator: `CAL OK` / `NO CAL`.

Bottom keys:

| Key | Action |
|---|---|
| **GRAPH** | classic VNA plot view (S11/S21, Smith, phase) |
| **BAND** | amateur band list |
| **CAL** | calibration menu |
| **MENU** | full menu |

<p align="center"><img src="docs/graph.png" width="320"> <img src="docs/themes-menu.png" width="320"></p>

## Menu

Full-screen flat tiles (1–2 columns), touch operated. HOME is the last entry of
the main menu. The TRACE menu shows what each trace measures, a check mark marks
visible traces, and the trace color is a bar on the tile.

## Color themes

`CONFIG → THEMES` changes the palette of the whole interface (plot, menus, home
screen) instantly, no restart. `CONFIG → SAVE CONFIG` stores the choice.

<p align="center"><img src="docs/themes.png" width="660"></p>
<p align="center"><img src="docs/themes-plot.png" width="660"></p>

| Theme | Character |
|---|---|
| **Nord** *(default)* | cool navy, pastel traces |
| **Classic** | original black background, bright traces |
| **Dark Slate** | graphite, code-editor style |
| **Amber CRT** | amber monitor, easy on the eyes in the dark |
| **Green Phosphor** | green phosphor |

Custom theme: the `themes[]` table in `ui.c` (18 RGB colors per theme) and
`LCD_DEFAULT_PALETTE` in `nanovna.h` (startup palette). Live over USB:
`color` prints the palette, `color <id> <0xRRGGBB>` changes one color.

> If the device already holds a saved config, it overrides the default palette —
> pick Nord in THEMES and run SAVE CONFIG.

## Build and flash

Needs `arm-none-eabi-gcc` and `dfu-util`.

```
make -j8 TARGET=F072 BUILDDIR=build_F072
# put the device in DFU mode (serial command `reset dfu`, or hold BOOT while powering on), then:
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D build_F072/H.bin
```

Back up the original firmware before the first flash.

## Releases

Each release has a tag `vX.Y.Z` and a GitHub release with `NanoVNA-S-vX.Y.Z-H.bin`. Commit the same file to `firmware/`
on `main`: the web flasher lists the GitHub releases and downloads the binary from there.

## License

NanoVNA-S is a derivative of NanoVNA-D (GPL-2.0-or-later) and is released under
the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
Original copyright notices of @DiSlord and @edy555 are kept in the source files.
