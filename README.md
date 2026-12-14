# Low-Voltage Analog Sensor Signal Conditioning Board using LM358B

## Overview

A board that filters and amplifies a small analog sensor signal.

Signal path: input → RC low-pass filter → non-inverting amplifier → output

**Status:** Simulation and two-layer PCB design completed. The PCB has not been fabricated or hardware-tested.

## Specifications

- Supply: single +5 V
- Input range: 0–100 mV
- Gain: 1 + (90 kΩ / 10 kΩ) = 10
- Filter cutoff: 1 / (2π × 10 kΩ × 1 µF) ≈ 15.9 Hz
- PCB: two layers, 50 mm × 40 mm
- Tools: LTspice 26.1.1, KiCad 10.0.8

## Verification

- LTspice operating point, DC sweep, transient and AC analysis
- KiCad ERC and DRC: 0 errors, 0 warnings
- 3D view and Gerber Viewer inspection

## Project folders

- `Reports` – design calculations, LTspice report and KiCad report
- `LTspice` – simulation schematic
- `KiCad` – project, schematic and PCB files
- `Gerbers` – Gerber and drill files
- `Images` – screenshots

## Simulation model

Download the TI model from https://www.ti.com/lit/zip/SLOM472 and place it beside the `.asc` file.

## Limitations

- Results are from simulation and depend on the op-amp model.
- Some runs showed about 0.12 V output at 10 mV input (expected 0.1 V). The cause is not confirmed.
- The LM358B output cannot swing up to the +5 V supply.
- This is not a certified industrial instrument.

## References

- [LM358B datasheet](https://www.ti.com/lit/ds/symlink/lm358b.pdf)
- [TI CIRCUIT060057](https://www.ti.com/tool/CIRCUIT060057) (topology reference only)
- [TI AN-116](https://www.ti.com/lit/an/snoa662b/snoa662b.pdf) (topology reference only)
