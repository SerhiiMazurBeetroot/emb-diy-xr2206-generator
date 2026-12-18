# Parts inventory

Parts of the XR2206 kit (board `HYDZ251`), checked before soldering. Reference
designators are from the PCB silkscreen. Nominal values come from colour bands,
capacitor codes and pot markings. The "Measured" column is for a multimeter check:
don't trust colour bands alone.

The same list, with each part's role in the circuit, is the BOM in the
[README](../README.md#bill-of-materials-by-reference-designator).

Photos: [`images/parts/`](images/parts/), whole kit: [`images/01-kit-unboxed.jpg`](images/01-kit-unboxed.jpg).

## Electronic parts

| ✓ | Ref (silkscreen) | Part | Marking | Nominal | Measured | Qty | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [x] | U1 | XR2206CP | `HLF 25A8` | — | — | 1 | DIP-16 socket included |
| [x] | R1 | Metal-film resistor | colour bands | 1 kΩ | | 1 | |
| [x] | R3, R5, R6 | Metal-film resistor | colour bands | 5.1 kΩ | | 3 | |
| [x] | R4 | Metal-film resistor | colour bands | 330 Ω | | 1 | |
| [x] | R2 | Potentiometer + knob | | 50 kΩ | | 1 | Amplitude |
| [x] | R7 | Potentiometer + knob | | 50 kΩ | | 1 | Fine |
| [x] | R8 | Potentiometer + knob | | 100 kΩ | | 1 | Coarse |
| [x] | C5 | Ceramic capacitor | `105` | 1 µF | | 1 | Timing, range 1 |
| [x] | C6 | Ceramic capacitor | `473` | 47 nF | | 1 | Timing, range 2 |
| [x] | C7 | Ceramic capacitor | `222` | 2.2 nF | | 1 | Timing, range 3 |
| [x] | C8 | Ceramic capacitor | `101` | 100 pF | | 1 | Timing, range 4 |
| [x] | C2 | Ceramic capacitor | `104` | 100 nF | | 1 | |
| [x] | C1 | Electrolytic capacitor | | 47 µF 16 V | | 1 | Polarity! 16 V rating: check adapter voltage |
| [x] | C3, C4 | Electrolytic capacitor | | 10 µF 25 V | | 2 | Polarity! |

## Mechanical parts and connectors

| ✓ | Ref (silkscreen) | Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| [x] | — | DIP-16 IC socket | 1 | For U1 |
| [x] | P2, J1, J2 | Pin header strip (1×20), cut to size | 1 | P2 = 2×4, J1/J2 = 2 pins each |
| [x] | — | Jumper | | Board needs 2: P2 (range) and J1/J2 (waveform). The kit photo shows only one black jumper, the board has two green ones: fill in |
| [x] | P1 | 3-pin screw terminal, 5 mm | 1 | Outputs `SIN/TRI`, `SQU`, `GND` |
| [x] | JK1 | DC barrel jack | 1 | Power input |
| [x] | — | Knobs | 3 | For R2, R7, R8 |
| [x] | — | Acrylic case panels | 6 | Top, bottom, 4 sides. Protective paper on |
| [x] | — | Screws and nuts | | Case and PCB mounting |

No trimmers and no switches in this kit: the range and the waveform are selected with
jumpers.

## Capacitor code cheat sheet

| Code | Value |
| --- | --- |
| `101` | 100 pF |
| `102` | 1 nF |
| `103` | 10 nF |
| `104` | 100 nF |
| `105` | 1 µF |
| `222` | 2.2 nF |
| `473` | 47 nF |

First two digits = value, third digit = number of zeros, unit = pF.
Example: `473` = 47 + 000 = 47 000 pF = 47 nF.
