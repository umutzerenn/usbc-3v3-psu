# usbc-3v3-psu

USB-C powered **5 V / 3.3 V breadboard power module**, designed from simulation to fabrication-ready PCB as the first board of a hardware design self-study curriculum.

<p align="center">
  <img src="docs/img/3d_top.png" width="48%" alt="PCB top, 3D render">
  <img src="docs/img/3d_bottom.png" width="48%" alt="PCB bottom, 3D render">
</p>

| | |
|---|---|
| **Input** | USB-C (sink, 5.1 kΩ Rd on CC1/CC2), 4.75–5.25 V |
| **Outputs** | +5 V (after Schottky) and +3.3 V (AMS1117-3.3 LDO), **≤ 500 mA total** |
| **Protection** | 750 mA PTC fuse, reverse-current Schottky (SS14) |
| **Header** | 1×5, 2.54 mm, symmetric pinout `GND 3V3 5V 3V3 GND` — reverse-insertion safe |
| **Board** | ≈ 33 × 24 mm, 2 layers, 1.6 mm FR-4, 1 oz Cu |
| **Operating range** | 0 … +50 °C |
| **Status** | Rev A — DRC clean, Gerbers generated, **not yet fabricated** |

## Design flow
1. **LTspice verification** — operating point, dropout margin, LDO stability vs. output-capacitor ESR ([GT-001 note](docs/GT-001_tasarim_notu.md))
2. **KiCad schematic** — part selection with MPNs, ERC clean ([GT-002 note](docs/GT-002_tasarim_notu.md), [schematic PDF](docs/usbc-3v3-psu.pdf))
3. **KiCad PCB** — footprint verification, track sizing, thermal design, DRC clean, Gerbers ([GT-003 note](docs/GT-003_tasarim_notu.md))

> Design notes are in Turkish.

## Key engineering decisions
- **Schottky instead of silicon diode.** With a 1N4007, simulation showed the 3.3 V rail falling out of ±3 % regulation even at a nominal 5.00 V input. The Schottky keeps regulation down to the USB minimum of 4.75 V.

  <img src="docs/sim/A2_dropout_schottky.png" width="60%" alt="Dropout sweep, Schottky">

- **Output capacitor chosen by ESR, not just capacitance.** The AMS1117 needs ESR inside a window. A ceramic part (≈ 0 Ω) oscillates, and a standard tantalum (3 Ω) undershoots below 2.97 V on a 10 → 500 mA load step. Selected: KEMET T495D, 200 mΩ.

  <img src="docs/sim/A3_esr_secilen.png" width="60%" alt="Load-step transient, selected ESR">

- **Track width set by voltage drop, not heating.** IPC-2221 allows 0.115 mm for 0.5 A at ΔT = 10 °C, but that width would consume most of the ≈ 61 mV regulation margin. Power nets use 0.8 mm, giving ≈ 13 mV drop on the longest path.
- **Thermal copper on +3V3, not GND.** The AMS1117 tab is VOUT. Top-side copper around the tab is solidly connected, with 6 thermal vias to a bottom-side +3V3 pour (target θJA ≈ 65 °C/W, Tj ≈ 95 °C at 50 °C ambient). The same bottom pour also bridges header pins 2 and 4, so the header needs no via crossing.
- **Separate Rd on CC1/CC2.** A shared resistor is misdetected as an audio accessory with e-marked cables, the known Raspberry Pi 4 Rev 1.1 issue.

## Known limitations (to verify on the prototype)
- **Dropout margin is tight in the worst case:** 4.75 V input, full load, a tripped PTC and maximum diode Vf all at once. It will be measured at TP1. A Rev B candidate is a lower-dropout LDO.
- **USB current budget:** about 509 mA at full load, roughly 2 % over USB 2.0 default power. This deviation is accepted and documented.
- **Mechanics:** the board is held by the header only (cantilevered), so the USB cable can lever it.

## Repository layout
```
docs/                design notes (GT-001…003), schematic PDF, ERC/DRC reports, images
docs/sim/            LTspice model (.asc) and result plots
hardware/            KiCad 9 project (.kicad_pro / _sch / _pcb)
hardware/gerber/     Gerber + Excellon drill files (JLCPCB settings)
hardware/production/ zipped fabrication package
```

## Tools
LTspice · KiCad 9 · JLCPCB Gerber Viewer

---
Umut Zeren · Electrical & Electronics Engineering · 2026
