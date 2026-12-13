# TriTone-MK1 · Three-band line-level mixer

Separate bass, midrange and treble controls shape an audio signal before the three paths return to one output.

## Hardware and software

Two TL074 quad op-amps, three 20 kΩ pots, a regulated ±12 V supply, KiCad 10 and ngspice.

## Working principle

The bass filter rolls off above 408 Hz. The midrange path combines high-pass and low-pass stages. The treble path passes signals above about 4.08 kHz.

## System design

The 108 × 72 mm board routes the three wipers to an inverting summer. J1 is the input, J2 the output and J3 the split supply. Check the [connector and capacitor polarities](Hardware/assembly.md) before assembly.

## Results

At 4.1 kHz with the controls centered, the simulation gives 50.24 mV peak on the treble path and 140.17 mV peak at the mixer for 100 mV peak input. The branches add with different phase shifts.

![Simulated gain of each band and the mixed output](Results/frequency-response.png)

## Project files

[PCB render](Images/pcb-preview.png) · [Circuit](Hardware/schematic-preview.png) · [KiCad project](KiCad/TriTone_MK1.kicad_pro) · [BOM](Hardware/bom.csv) · [Fabrication](Fabrication/) · [Simulation data](Simulation/README.md)

## How to run

```powershell
cd Simulation
ngspice TriTone_MK1.cir
```

Start in the repository root. Open the KiCad project to inspect the board. The deck writes AC and transient data in the simulation folder.

## Validation status and limitations

Reconstructed from the [original schematic](Hardware/original-schematic-reference.png). [ERC](Results/KiCad-ERC.txt) and [DRC](Results/KiCad-DRC.txt) are clean. The simplified op-amp model omits clipping, slew rate and noise. The new layout has no bench comparison.
