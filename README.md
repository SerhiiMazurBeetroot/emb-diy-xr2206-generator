# XR2206 Function Generator Kit (HYDZ251, with case)

![Project Status](https://img.shields.io/badge/status-assembled%2C%20testing%20next-yellow)
![Category](https://img.shields.io/badge/category-embedded%20electronics-blue)
![IC](https://img.shields.io/badge/IC-XR2206-green)
![Type](https://img.shields.io/badge/type-test%20equipment-orange)

A DIY function generator kit built around the **XR2206** monolithic function generator
IC. It produces **sine, triangle and square** waves. The frequency is set by a range
jumper plus *coarse* and *fine* potentiometers, and the output level by an *amplitude*
potentiometer.

I use this repository to document assembling the kit, learning how the XR2206 works,
and measuring what it can really do. It is part of my embedded development learning
journey.

<p align="center">
  <img src="docs/images/00-finished-generator.jpg" alt="Finished XR2206 generator in its acrylic case" width="420">
</p>

> **Status:** ✅ Assembled and fitted into the case. ⏳ Power-on checks and
> measurements are next. Specs marked *to verify* come from the XR2206 datasheet
> and typical listings, not from my own measurements yet.

| Item | Value |
| --- | --- |
| Kit | XR2206 function generator kit, acrylic case |
| Board marking | `XR2206`, `HYDZ251` |
| Construction | Through-hole (THT), single-sided routing, DIP-16 IC in a socket |
| Purpose | Test signal source for the Black Pill Scope project |

---

## Contents

- [XR2206 Function Generator Kit (HYDZ251, with case)](#xr2206-function-generator-kit-hydz251-with-case)
  - [Contents](#contents)
  - [Related project](#related-project)
  - [Features](#features)
  - [Photos](#photos)
    - [Finished](#finished)
    - [The kit](#the-kit)
    - [Parts](#parts)
    - [PCB](#pcb)
  - [Hardware](#hardware)
    - [Board overview](#board-overview)
    - [Key IC: XR2206](#key-ic-xr2206)
    - [Bill of materials (by reference designator)](#bill-of-materials-by-reference-designator)
  - [How it works](#how-it-works)
  - [Assembly](#assembly)
  - [First power-on](#first-power-on)
  - [Tests and measurements](#tests-and-measurements)
    - [1. Waveforms](#1-waveforms)
    - [2. Frequency range per P2 position → frequency-ranges.md](#2-frequency-range-per-p2-position--frequency-rangesmd)
    - [3. Output characteristics → output.md](#3-output-characteristics--outputmd)
    - [4. Waveform quality](#4-waveform-quality)
    - [5. Stability](#5-stability)
  - [Calibration](#calibration)
  - [Possible mods](#possible-mods)
  - [Progress](#progress)
  - [Repository structure](#repository-structure)
  - [Credits and disclaimer](#credits-and-disclaimer)

---

## Related project

This generator is the test signal source for my next project, **Black Pill Scope**:
an oscilloscope / logic analyzer on an **STM32F411** "Black Pill" board.

I'll use the generator there for:

- **Bandwidth tests**: sweep the frequency and see where the scope's displayed
  amplitude drops.
- **Trigger tests**: a clean, stable square and sine wave to check the trigger level
  and edge.
- **FFT tests**: a sine with known harmonics to check the scope's FFT view.

In return, the Black Pill Scope FFT view will help me measure this generator's
distortion (see [Calibration](#calibration)).

---

## Features

| Feature | Hardware on this board | Status |
| --- | --- | --- |
| Sine wave output | XR2206 pin 2, jumper on **J1 "Sine"** | ⏳ To test |
| Triangle wave output | XR2206 pin 2, jumper on **J2 "Triangle"** | ⏳ To test |
| Square wave output | XR2206 pin 11 (open collector + pull-up) | ⏳ To test |
| Frequency ranges | **P2** jumper header: picks one of the timing capacitors **C5–C8** (4 ranges) | ❓ To measure |
| Frequency adjust | **R8 "Coarse"** and **R7 "Fine"** potentiometers | ⏳ To test |
| Amplitude control | **R2 "Amplitude"** potentiometer | ⏳ To test |
| DC offset control | Not on this board (only a fixed bias, see [mods](#possible-mods)) | — |
| Power input | **JK1** DC barrel jack, 9–12 V DC (kit spec) | ⏳ To test |
| Outputs | **P1** 3-pin screw terminal: `SIN/TRI`, `SQU`, `GND` | ⏳ To test |
| Enclosure | Laser-cut acrylic case, included | ✅ Assembled |

> The XR2206 datasheet allows up to 1 MHz. Kits like this usually lose amplitude and
> waveform quality well before that, so I'll measure the real usable range.

---

## Photos

### Finished

| In the case | In the case, without knobs |
| --- | --- |
| ![Finished generator](docs/images/00-finished-generator.jpg) | ![In case, no knobs](docs/images/steps/step04-in-case-no-knobs.jpg) |

### The kit

| Kit contents | Kit with case and hardware |
| --- | --- |
| ![Kit unboxed](docs/images/01-kit-unboxed.jpg) | ![Kit with case](docs/images/02-kit-with-case.jpg) |

| Acrylic case parts (protective paper still on) | XR2206CP and DIP-16 socket |
| --- | --- |
| ![Case parts](docs/images/03-case-parts.jpg) | ![IC and socket](docs/images/parts/ic-xr2206-and-socket.jpg) |

### Parts

| Potentiometers and knobs | Resistors | Ceramic capacitors |
| --- | --- | --- |
| ![Pots](docs/images/parts/pots-and-knobs.jpg) | ![Resistors](docs/images/parts/resistors.jpg) | ![Ceramic caps](docs/images/parts/ceramic-capacitors.jpg) |

| Electrolytic capacitors | Pin header, jumper, screw terminal, DC jack |
| --- | --- |
| ![Electrolytic caps](docs/images/parts/electrolytic-capacitors.jpg) | ![Connectors](docs/images/parts/headers-jumper-terminal-dc-jack.jpg) |

### PCB

| Bare PCB, front (silkscreen) | Bare PCB, back (traces) |
| --- | --- |
| ![PCB front](docs/images/05-pcb-bare-front.jpg) | ![PCB back](docs/images/06-pcb-bare-back.jpg) |

| Assembled, front | Assembled, back (solder joints) | On the case base plate |
| --- | --- | --- |
| ![Assembled front](docs/images/steps/step01-pcb-assembled-front.jpg) | ![Assembled back](docs/images/steps/step02-pcb-assembled-back.jpg) | ![On base plate](docs/images/steps/step03-pcb-on-base-plate.jpg) |

*Scope screenshots will go into `docs/images/scope/` once I start measuring.*

---

## Hardware

### Board overview

Identified from the silkscreen ([bare PCB photo](docs/images/05-pcb-bare-front.jpg)):

| Item | Value |
| --- | --- |
| Board model (silkscreen) | `HYDZ251`, `XR2206` |
| IC | **U1**: XR2206CP (marked `HLF`, date code `25A8`), in a DIP-16 socket |
| Power input | **JK1**: DC barrel jack. Polarity: *to verify with a multimeter* |
| Frequency range | **P2**: 2×4 pin header + 1 jumper. Selects C5, C6, C7 or C8 |
| Waveform select | **J1 "Sine" / J2 "Triangle"**: 2-pin headers + 1 jumper |
| Pots | **R2** Amplitude, **R7** Fine, **R8** Coarse |
| Outputs | **P1**: screw terminal `SIN/TRI` · `SQU` · `GND` (the `SQU` label is printed as `SOU`) |
| Trimmers | **None.** Sine shaping and symmetry are fixed by the board (see [Calibration](#calibration)) |

```text
        ┌──────────────────────────────────────────┐
        │  R5 R3            JK1 (DC in)         C1 │
        │ ┌──────┐   C5 C6 C7 C8                C2 │
        │ │  R2  │   [ P2  range jumper ]          │
        │ │ Ampl │ C4                              │
        │ ├──────┤        ┌───────────────┐        │
        │ │  R7  │  R6    │  U1  XR2206   │  J2 Tri│
        │ │ Fine │        └───────────────┘  J1 Sin│
        │ ├──────┤  C3   R4                        │
        │ │  R8  │       R1                        │
        │ │Coarse│   [ P1: SIN/TRI  SQU  GND ]     │
        │ └──────┘                                 │
        └──────────────────────────────────────────┘
```

### Key IC: XR2206

| Parameter | Value |
| --- | --- |
| Function | Monolithic function generator: VCO + sine shaper + multiplier |
| Package | DIP-16 |
| Waveforms | Sine, triangle, square, ramp, pulse |
| Frequency range | 0.01 Hz to 1 MHz (datasheet) |
| Frequency setting | Timing capacitor C (pins 5–6) and timing resistor R (pin 7 or 8) |
| Sine distortion | About 0.5 % THD after trimming (datasheet, typical), ~2.5 % untrimmed |
| Supply | Single 10–26 V, or split ±5 to ±13 V (datasheet) |
| Square output | Open collector, needs a pull-up resistor |

> **Supply note:** the datasheet minimum is about 10 V, but the kit says 9–12 V.
> I plan to use a **12 V** adapter so the chip runs inside its datasheet range.

XR2206 pinout:

```text
              +---\_/---+
     AMSI   1 |         | 16  SYMA2
      STO   2 |         | 15  SYMA1
       MO   3 |         | 14  WAVEA2
      VCC   4 |         | 13  WAVEA1
      TC1   5 | XR2206  | 12  GND
      TC2   6 |         | 11  SYNCO
      TR1   7 |         | 10  BIAS
      TR2   8 |         |  9  FSKI
              +---------+
```

| Pin | Name | Function | On this board (*to verify by tracing*) |
| --- | --- | --- | --- |
| 1 | AMSI | AM signal input | Probably biased by a resistor divider |
| 2 | STO | **Sine / triangle output** | → P1 `SIN/TRI` |
| 3 | MO | Multiplier output. Resistance to GND sets the amplitude, DC voltage sets the output DC level | R2 Amplitude. Should read ≈ ½ VCC |
| 4 | VCC | Positive supply | From JK1 |
| 5 | TC1 | **Timing capacitor**, one end | P2 → C5–C8 |
| 6 | TC2 | **Timing capacitor**, other end | P2 → C5–C8 |
| 7 | TR1 | **Timing resistor 1** (to GND) | R8 Coarse + R7 Fine + series resistor (R6?) |
| 8 | TR2 | Timing resistor 2 (FSK second frequency) | Probably unused |
| 9 | FSKI | FSK input: selects TR1 or TR2 | Probably left open (→ TR1) |
| 10 | BIAS | Internal voltage reference, needs a bypass capacitor | C3 or C4? |
| 11 | SYNCO | **Sync / square output** (open collector) | → P1 `SQU`, with a pull-up |
| 12 | GND | Ground | P1 `GND` |
| 13 | WAVEA1 | **Sine shaping** | J1 "Sine" jumper + fixed resistor |
| 14 | WAVEA2 | **Sine shaping**. Open = triangle | J1/J2 jumper |
| 15 | SYMA1 | **Symmetry** adjust | Fixed (no trimmer) |
| 16 | SYMA2 | **Symmetry** adjust | Fixed (no trimmer) |

### Bill of materials (by reference designator)

Roles marked *to trace* are not confirmed yet: I'll follow the PCB traces to the
XR2206 pins.

| Ref | Qty | Part | Marking | Value | Role |
| --- | --- | --- | --- | --- | --- |
| U1 | 1 | XR2206CP + DIP-16 socket | `HLF 25A8` | — | Function generator IC |
| R2 | 1 | Potentiometer + knob | | 50 kΩ | Amplitude (pin 3) |
| R7 | 1 | Potentiometer + knob | | 50 kΩ | Fine frequency (pin 7) |
| R8 | 1 | Potentiometer + knob | | 100 kΩ | Coarse frequency (pin 7) |
| R1 | 1 | Metal-film resistor | colour bands | 1 kΩ | *To trace* |
| R3, R5, R6 | 3 | Metal-film resistor | colour bands | 5.1 kΩ | *To trace* (one is probably the timing series resistor, others bias / pull-up) |
| R4 | 1 | Metal-film resistor | colour bands | 330 Ω | Probably sine shaping, pins 13–14 (datasheet: ~200 Ω) |
| C5 | 1 | Ceramic capacitor | `105` | 1 µF | Timing capacitor, range 1 (lowest) |
| C6 | 1 | Ceramic capacitor | `473` | 47 nF | Timing capacitor, range 2 |
| C7 | 1 | Ceramic capacitor | `222` | 2.2 nF | Timing capacitor, range 3 |
| C8 | 1 | Ceramic capacitor | `101` | 100 pF | Timing capacitor, range 4 (highest) |
| C2 | 1 | Ceramic capacitor | `104` | 100 nF | Decoupling / bypass, *to trace* |
| C1 | 1 | Electrolytic capacitor | | 47 µF 16 V | Probably supply filtering, *to trace* |
| C3, C4 | 2 | Electrolytic capacitor | | 10 µF 25 V | BIAS bypass / output coupling, *to trace* |
| P2 | 2×4 pin header + jumper | — | Frequency range select |
| J1, J2 | 2-pin headers + jumper | — | Sine / triangle select |
| P1 | 3-pin screw terminal | — | Outputs |
| JK1 | DC barrel jack | — | Power input |
| — | Acrylic case, screws, nuts | — | Enclosure |

---

## How it works

```text
              P2 range jumper          R8 Coarse + R7 Fine
              (C5–C8 on pins 5–6)      (R on pin 7)
                    │                     │
                    ▼                     ▼
              ┌────────────────────────────────┐
              │  VCO (current-controlled osc.) │──► Square ──► Pin 11 ──► P1 SQU
              │  f ≈ 1 / (R · C)               │
              └───────────────┬────────────────┘
                              │ triangle
                              ▼
              ┌────────────────────────────────┐
  J1 / J2 ───►│  Sine shaper (pins 13–14)      │  open → triangle
  jumper      │                                │  resistor → sine
              └───────────────┬────────────────┘
                              ▼
              ┌────────────────────────────────┐
  R2 Ampl. ──►│  Multiplier / output buffer    │──► Pin 2 ──► P1 SIN/TRI
  (pin 3)     │  DC level = voltage on pin 3   │
              └────────────────────────────────┘
```

**1. VCO.** The heart of the chip is a current-controlled oscillator. It charges and
discharges the timing capacitor C with a current set by the timing resistor R. This
gives a triangle inside the chip and a square at pin 11.

**2. Frequency.** The frequency is roughly:

```text
f ≈ 1 / (R · C)

Example: R = 10 kΩ, C = 100 nF  →  f ≈ 1 / (10 000 × 0.000 000 1) = 1 kHz
```

- The **P2 jumper** picks a different capacitor. On this board each step is about
  **21×** (1 µF → 47 nF → 2.2 nF → 100 pF), and f ∝ 1/C, so each range is ~21× higher.
- **R8 Coarse** and **R7 Fine** change R → smooth adjustment inside a range.
- The datasheet recommends R between about 4 kΩ and 200 kΩ. A fixed resistor in series
  with the pots keeps R from reaching 0 Ω, where the timing current would be too high.

**3. Sine shaper.** The triangle goes through a non-linear shaper that "rounds" its
peaks into a sine. A resistor between pins 13 and 14 (jumper on **J1 "Sine"**) turns
the shaper on. With 13–14 open (**J2 "Triangle"**) you get the plain triangle.

**4. Symmetry.** Pins 15–16 balance the rising and falling halves of the wave. On this
board they are fixed, so any asymmetry shows up as **even harmonics** in the sine.

**5. Amplitude and DC level.** The resistance from pin 3 to GND sets the output
amplitude (bigger R → bigger signal). The DC voltage on pin 3 sets the DC level of the
output on pin 2, usually about half the supply. So the `SIN/TRI` output **sits on a DC
level of about VCC/2** unless the board AC-couples it through a capacitor. I'll check this.

**6. Square output.** Pin 11 is an open-collector transistor: it can only pull the line
to GND. A pull-up resistor to VCC makes the high level, so the square swings roughly
from 0 V to VCC. **Careful:** with a 12 V supply that is too much for a 3.3 V STM32 input.
Use a divider before connecting it to the Black Pill.

---

## Assembly

Recommended order: low parts first, tall parts last, so the board lies flat on the table
while soldering.

- [x] Unpack and check the parts against the kit list. Photograph everything
- [x] Solder resistors R1, R3–R6
- [x] Solder ceramic capacitors C2, C5–C8
- [x] Solder the DIP-16 socket (notch matches the silkscreen). IC not inserted yet
- [x] Solder the pin headers P2, J1, J2
- [x] Solder electrolytic capacitors C1, C3, C4 (long leg = +, stripe = −)
- [x] Solder pots R2, R7, R8, screw terminal P1, DC jack JK1
- [x] Insert the XR2206 (pin 1 / notch matches the silkscreen)
- [x] Remove the protective paper from the acrylic and assemble the case


Why a socket: if the IC is damaged (wrong polarity, ESD), it can be swapped without
desoldering 16 pins. It also keeps soldering heat away from the chip.

Details and problems: [docs/build-log.md](docs/build-log.md).

---

## First power-on

Do this before connecting the generator to anything else.

![Probe points for the first power-on](docs/images/first-power-on-probe-points.png)

| Step | Check | Expected | Why |
| --- | --- | --- | --- |
| 1 | Resistance **VCC (pin 4) ↔ GND**, power off | Not a short (not ~0 Ω) | A short would burn the adapter or the board |
| 2 | Adapter polarity at the plug | Centre pin + (usual), check the jack traces | Reverse polarity can kill the XR2206 |
| 3 | Adapter voltage **with no load** (not plugged into the board) | **Below 16 V** | C1 is rated 16 V. A cheap unregulated "12 V" adapter can give 14–16 V with no load, and this board draws only ~15 mA, so it is almost no load |
| 4 | **Pin 4 (VCC)** to GND, powered | ≈ adapter voltage, 9–12 V | Confirms power reaches the IC |
| 5 | **Pin 3 (MO)** to GND | ≈ ½ VCC | This sets the output DC level. If it's wrong, the output is clipped or dead |
| 6 | Supply current | To record (datasheet: ~12–17 mA typical) | Much higher = a fault, power off |
| 7 | Touch the IC | Not hot | A hot IC means a short or a wrong part |

Black probe on `GND` of terminal P1 the whole time, red probe on pins 4 and 3.

---

## Tests and measurements

These are the tests I'll do next. Results go into `docs/measurements/`, scope
screenshots into `docs/images/scope/`.

### 1. Waveforms

- [ ] Sine visible on `SIN/TRI` (J1 jumper)
- [ ] Triangle visible on `SIN/TRI` (J2 jumper)
- [ ] Square visible on `SQU`
- [ ] Each P2 position gives a different range
- [ ] Coarse, Fine and Amplitude knobs all work across their whole travel

### 2. Frequency range per P2 position → [frequency-ranges.md](docs/measurements/frequency-ranges.md)

Expected values use `f ≈ 1 / (R · C)` with R from 5.1 kΩ (both pots at minimum, only
the series resistor left) to 155.1 kΩ (5.1 kΩ + R8 100 kΩ + R7 50 kΩ). That assumes the
two pots are in series with one 5.1 kΩ resistor. *To verify by tracing.*

| P2 position (capacitor) | Expected min | Expected max | Measured min | Measured max | Notes |
| --- | --- | --- | --- | --- | --- |
| 1 (C5, 1 µF) | ~6.4 Hz | ~196 Hz | | | |
| 2 (C6, 47 nF) | ~137 Hz | ~4.2 kHz | | | |
| 3 (C7, 2.2 nF) | ~2.9 kHz | ~89 kHz | | | |
| 4 (C8, 100 pF) | ~64 kHz | ~2 MHz on paper | | | Datasheet limit is 1 MHz; stray capacitance and the chip will cut it lower |

The ranges overlap (each max is above the next min), so there are no gaps between them.

### 3. Output characteristics → [output.md](docs/measurements/output.md)

| Measurement | Sine | Triangle | Square | Method |
| --- | --- | --- | --- | --- |
| Max amplitude (Vpp, no load) | | | | Scope |
| Max amplitude (Vpp, into 50 Ω) | | | | Scope + 50 Ω load |
| Output impedance | | | | From the two rows above |
| DC level at output | | | | Multimeter DC |
| Rise / fall time | — | — | | Scope |

Output impedance from the two amplitude readings (the output and the load form a
voltage divider):

```text
Z_out = R_load × (V_open / V_loaded − 1)       with R_load = 50 Ω
```

### 4. Waveform quality

| Measurement | Value | Method |
| --- | --- | --- |
| 2nd harmonic (dBc) at 1 kHz | | FFT |
| 3rd harmonic (dBc) at 1 kHz | | FFT |
| Amplitude flatness, 10 Hz → max | | Scope, per range |

### 5. Stability

| Measurement | Value | Method |
| --- | --- | --- |
| Frequency drift after power-on (first 10 min) | | Frequency counter / scope |
| Frequency drift over 1 hour | | |
| Supply voltage and current | | Multimeter |

---

## Calibration

This board has **no symmetry or distortion trimmers**: pins 13–16 use fixed parts. So
there is nothing to adjust yet. The plan:

1. **Measure first.** Look at the sine at ~1 kHz on a scope. Check the triangle for equal
   rising and falling slopes.
2. **FFT with the Black Pill Scope.** Record the **2nd harmonic** (comes from asymmetry,
   pins 15–16) and the **3rd harmonic** (comes from sine shaping, pins 13–14).
3. **If the distortion is high**, do the trimmer mod (below), then:
   - adjust the symmetry trimmer to minimise the 2nd harmonic,
   - adjust the shaping trimmer to minimise the 3rd harmonic,
   - repeat both, because they affect each other a little.

---

## Possible mods

| Mod | Why | Notes |
| --- | --- | --- |
| **Distortion + symmetry trimmers** | Datasheet: ~0.5 % THD trimmed vs ~2.5 % untrimmed | ~500 Ω trimmer on pins 13–14, ~25 kΩ trimmer on pins 15–16 (per datasheet) |
| **50 Ω output** | Standard source impedance for test gear, cleaner into coax | Op-amp buffer + 50 Ω series resistor. Op-amp must handle the bandwidth |
| **DC offset control / AC coupling** | Shift the signal for single-supply ADC inputs (Black Pill Scope) | Coupling cap + pot-biased divider on the output |
| **3.3 V-safe square output** | The square swings to VCC (≈12 V) | Resistor divider or a pull-up to 3.3 V |
| **BNC connectors** | Screw terminal is awkward with scope probes | Mount in the case side panel |
| Frequency counter / display | See the real frequency | Later, maybe with an STM32 |

---

## Progress

- [x] Buy the kit (Voron 033805)
- [x] Unpack, photograph, check parts
- [x] Identify the board (HYDZ251) and its controls from the silkscreen
- [x] Assemble the PCB
- [x] Fit into the case
- [ ] Fill in the BOM values ([parts-inventory.md](docs/parts-inventory.md))
- [ ] First power-on checks ([table](#first-power-on))
- [ ] First waveforms on a scope
- [ ] Measure frequency ranges
- [ ] Measure amplitude, DC level and output impedance
- [ ] Measure frequency drift
- [ ] Measure harmonics with the Black Pill Scope FFT view
- [ ] Trace the schematic (KiCad, optional)
- [ ] Try mods (optional)

---

## Repository structure

```text
emb-diy-xr2206-generator/
├── README.md                    ← this file
├── raw-photos/                  ← full-size phone photos (git-ignored)
└── docs/
    ├── build-log.md             ← assembly diary: what I did, problems, fixes
    ├── parts-inventory.md       ← parts check before soldering
    ├── images/
    │   ├── 00-finished-generator.jpg
    │   ├── 01…06-*.jpg          ← kit, case and bare PCB overview shots
    │   ├── first-power-on-probe-points.png
    │   ├── parts/               ← part groups and markings
    │   ├── steps/               ← assembly progress photos
    │   └── scope/               ← waveform screenshots (to come)
    └── measurements/
        ├── frequency-ranges.md  ← min/max frequency per range position
        └── output.md            ← amplitude, output impedance, harmonics, drift
```

Planned additions:

```text
docs/circuit-overview.md    Traced schematic notes
hardware/schematic/         KiCad schematic (optional)
hardware/datasheets/        Link to the XR2206 datasheet
```

---

## Credits and disclaimer

This project is based on a commercially available **XR2206 function generator kit**
(board `HYDZ251`) sold by Voron (code 033805). The original PCB design and the kit
belong to their respective authors. The XR2206 was designed by Exar (now MaxLinear).
This repository documents my own assembly, study and testing of the kit. It is **not**
an original hardware design.
