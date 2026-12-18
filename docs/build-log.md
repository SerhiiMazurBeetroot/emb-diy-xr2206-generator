# Build log

A short diary of the assembly. One entry per session. Write down mistakes too —
they are the most useful part.

Photo naming: `docs/images/steps/stepNN-<what>.jpg` (one photo after each group).

> Dates below are the dates of the photos. Fix them if the work happened on other days.

---

## Template (copy for each session)

### YYYY-MM-DD — <what I did>

**Done:**

- …

**Problems / fixes:**

- …

**Photos:** `steps/stepNN-….jpg`

**Next:**

- …

---

## Entries

### 2026-12-11 — Unboxing and parts check

**Done:**

- [x] Photo of the whole kit ([`images/01-kit-unboxed.jpg`](images/01-kit-unboxed.jpg),
      [`images/02-kit-with-case.jpg`](images/02-kit-with-case.jpg))
- [x] Photos of part groups ([`images/parts/`](images/parts/))
- [x] XR2206 marking: `XR2206CP`, `HLF`, date code `25A8`
      ([`images/parts/ic-xr2206-and-socket.jpg`](images/parts/ic-xr2206-and-socket.jpg))
- [x] Bare PCB, both sides ([`images/05-pcb-bare-front.jpg`](images/05-pcb-bare-front.jpg),
      [`images/06-pcb-bare-back.jpg`](images/06-pcb-bare-back.jpg))
- [x] Case parts: 6 acrylic panels with protective paper
      ([`images/03-case-parts.jpg`](images/03-case-parts.jpg))
- [x] Parts checked against [parts-inventory.md](parts-inventory.md)

**Findings:**

- Board model from the silkscreen: `HYDZ251`.
- No trimmers and no switches: the frequency range (P2) and sine / triangle (J1/J2) are
  selected with jumpers. So symmetry and sine distortion cannot be adjusted without a mod.
- Timing capacitors C5–C8 = 1 µF, 47 nF, 2.2 nF, 100 pF: each range is ~21× higher
  than the previous one.


### 2026-12-18 — PCB assembly and case

**Done:**

- [x] Soldered resistors R1, R3–R6
- [x] Soldered ceramic capacitors C2, C5–C8
- [x] Soldered the DIP-16 socket (notch to the silkscreen mark)
- [x] Soldered pin headers P2, J1, J2
- [x] Soldered electrolytic capacitors C1, C3, C4 (checked polarity)
- [x] Soldered pots R2, R7, R8, screw terminal P1, DC jack JK1
- [x] Inserted the XR2206 (pin 1 to the notch)
- [x] Removed the protective paper and assembled the acrylic case


**Photos:**

- [`steps/step01-pcb-assembled-front.jpg`](images/steps/step01-pcb-assembled-front.jpg)
- [`steps/step02-pcb-assembled-back.jpg`](images/steps/step02-pcb-assembled-back.jpg) — solder joints
- [`steps/step03-pcb-on-base-plate.jpg`](images/steps/step03-pcb-on-base-plate.jpg)
- [`steps/step04-in-case-no-knobs.jpg`](images/steps/step04-in-case-no-knobs.jpg)
- [`steps/step05-in-case-with-knobs.jpg`](images/steps/step05-in-case-with-knobs.jpg)


