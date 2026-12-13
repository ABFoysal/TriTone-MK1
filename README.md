# TriTone MK1

A three-band analog audio mixer built around two TL074 quad op-amps. Separate bass, midrange, and treble paths feed 20 kΩ level controls and an inverting summing stage.

![TriTone MK1 PCB render](docs/pcb-preview.png)

## Project files

| File | Contents |
| --- | --- |
| [KiCad project](TriTone_MK1.kicad_pro) | Open with KiCad 10 |
| [Schematic](TriTone_MK1.kicad_sch) · [preview](docs/schematic-preview.png) | Editable circuit, two TL074s, filters, mixer, and supply connections |
| [PCB layout](TriTone_MK1.kicad_pcb) | Routed 108 × 72 mm two-layer through-hole board, with ground fills and four M3 mounting holes |
| [BOM](bom.csv) | Grouped part values, references, footprints, and assembly details |
| [Fabrication ZIP](fabrication/TriTone_MK1_Gerbers.zip) | Copper, solder mask, front legend, outline, and separate plated and non-plated drill files |
| [Simulation deck](simulation/TriTone_MK1.cir) · [results](simulation/README.md) | ngspice AC sweep and 4.1 kHz transient test |
| [ERC](docs/verification/KiCad-ERC.txt) · [DRC](docs/verification/KiCad-DRC.txt) | KiCad electrical and design-rule reports |

## Circuit

| Stage | Function | Nominal frequency |
| --- | --- | --- |
| IC1A | Treble Sallen–Key high-pass | 4.08 kHz |
| IC1B | Midrange multiple-feedback low-pass, with R5 = 9.1 kΩ | 4.07 kHz |
| IC1C | Midrange Sallen–Key high-pass, cascaded after IC1B | 408 Hz |
| IC1D | Bass Sallen–Key low-pass | 408 Hz |
| IC2A | Inverting summer with R13 = 18 kΩ | Audio band |

These are natural frequencies. The equal-value unity-gain Sallen–Key stages have Q = 0.5, which puts the ideal response at about −6 dB at each stage's natural frequency. IC2B–D are parked as followers with their non-inverting inputs grounded.

## Connections and assembly

| Connector | Pin 1 | Pin 2 | Pin 3 |
| --- | --- | --- | --- |
| J1 | Audio input | Signal ground | |
| J2 | Audio output | Signal ground | |
| J3 | +12 V | Common ground | −12 V |

Use a regulated split supply and a high-impedance line-level load. Align IC1 and IC2 with their pin-1 markings. C13 has its positive lead on +12 V. C14 has its positive lead on ground and its negative lead on −12 V. The layout uses vertical Bourns PTV09A-1-style controls. Verify pot pin spacing and shaft and terminal orientation against the parts you will fit.

## Reconstruction status

The circuit was reconstructed from the supplied [schematic reference](docs/original-schematic-reference.png) and component list. The PCB placement, board outline, and footprints are new. The original physical board and the reconstructed PCB have yet to be compared on the bench. The reported simulation uses an approximate op-amp model for small-signal checks. [Texas Instruments TL074 datasheet and model](https://www.ti.com/product/TL074)
