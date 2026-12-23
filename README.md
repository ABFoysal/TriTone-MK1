# TriTone-MK1 · Three-band analog equalizer

Three parallel filter paths let a listener adjust bass, midrange and treble before an inverting stage mixes them into a line-level output.

## Original equalizer board

| Component side | Copper side |
|:---:|:---:|
| ![Three blue trimmers and socketed op-amps on the original board](Images/original-components.jpg) | ![Copper tracks and through-hole solder joints](Images/original-copper.jpg) |

The original board carries three trimmers marked 203 (20 kΩ) and a UA741CN alongside a TL074CN. The KiCad design below uses two TL074 packages and a different layout.

## KiCad reconstruction

**KiCad 10 · ngspice · TL074**

![Reconstructed two-layer PCB render. The original schematic guided the design.](Images/pcb-preview.png)

*Reconstructed two-layer PCB render. The original schematic guided the design.*

## Simulation results

At 4.1 kHz with centered controls, the model gives 50.24 mV peak on the treble path and 140.17 mV peak at the mixed output for a 100 mV peak input. The summer combines the branch voltages with their phase shifts.

![Two TL074 packages implement the filters and summing stage.](Hardware/schematic-preview.png)

*Two TL074 packages implement the filters and summing stage.*

![Small-signal AC simulation, 20 Hz to 20 kHz, with all three pots at midpoint.](Results/frequency-response.png)

*Small-signal AC simulation, 20 Hz to 20 kHz, with all three pots at midpoint.*

## Key specifications

| Parameter | Design basis |
|---|---|
| Board | 108 × 72 mm, two layers, through-hole |
| Supply | ±12 V split rails |
| Controls | Three 20 kΩ linear pots |
| Filter frequencies | 408 Hz and 4.08 kHz nominal natural frequencies |

## Working principle

Two quad amplifiers provide five active stages with three spare sections parked as followers. The bass path uses a low-pass, the treble path a high-pass and the midrange cascades a multiple-feedback low-pass with a high-pass. The 18 kΩ feedback resistor sets the summer gain against each effective input resistance.

For the equal-component stages, f₀ = 1/(2πRC). With 3.9 kΩ, 100 nF gives 408 Hz and 10 nF gives 4.08 kHz. For x = sRC, the ideal low-pass is 1/(1+x)² and high-pass is x²/(1+x)². Each reaches −6.02 dB at its natural frequency. The midrange low-pass uses unequal components. Keep input and summer return paths away from output currents and inspect bypass placement before fabrication. Compare the [original reference](Hardware/original-schematic-reference.png) with the [reconstruction](Hardware/assembly.md).

## Engineering files

[PCB render](Images/pcb-preview.png) · [Circuit](Hardware/schematic-preview.png) · [KiCad project](KiCad/TriTone_MK1.kicad_pro) · [BOM](Hardware/bom.csv) · [Fabrication](Fabrication/) · [ngspice circuit](Simulation/TriTone_MK1.cir) · [Simulation data](Simulation/README.md)

[Editable schematic](KiCad/TriTone_MK1.kicad_sch) · [PCB layout](KiCad/TriTone_MK1.kicad_pcb)

[Reproduction instructions](Docs/reproduce.md)

## Verification and limitations

KiCad ERC, DRC and schematic parity checks passed. The ngspice model approximates an op-amp with one pole. Clipping, slew rate and noise are outside it. The original physical board and this reconstruction have no bench comparison.
