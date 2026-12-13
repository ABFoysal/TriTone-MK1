# Simulation

The supplied ngspice deck follows the KiCad electrical netlist. It uses a 100 kΩ output load, a low-impedance source, and 20 kΩ linear pots set to their midpoint. The generic op-amp approximation uses 100 dB open-loop gain, a 3 MHz gain-bandwidth product, and 50 Ω open-loop output resistance. It omits clipping, slew rate, offset, input bias, and noise. No hardware measurements were used.

![Simulated frequency response for the bass, midrange, treble and mixed output](../Results/frequency-response.png)

| Frequency (Hz) | Bass (dB) | Midrange (dB) | Treble (dB) | Mixed output (dB) |
| ---: | ---: | ---: | ---: | ---: |
| 20 | -0.02 | -47.38 | -92.39 | +0.11 |
| 100 | -0.51 | -19.91 | -64.44 | +0.47 |
| 410 | -6.06 | -1.03 | -40.01 | +2.89 |
| 1,000 | -16.91 | +3.21 | -24.94 | +4.26 |
| 4,100 | -40.17 | -1.01 | -5.98 | +2.93 |
| 10,000 | -55.59 | -11.89 | -1.35 | +0.99 |
| 20,000 | -67.47 | -23.00 | -0.36 | +0.34 |

With a 4.1 kHz sine input, the steady-state amplitudes were **100.00 mV peak** at the input, **50.24 mV peak** at the treble filter output, and **140.17 mV peak** at the mixer output. The mixed output combines the branches with their respective phase shifts.

[AC data](../Results/ac-response.csv) · [Transient data](../Results/transient-4100Hz.csv) · [SPICE deck](TriTone_MK1.cir)

To rerun, start ngspice from this directory with `ngspice TriTone_MK1.cir`. The control block produces `ac_response.dat` and `transient_4100Hz.dat`. The `treble`, `mid`, and `bass` parameters range from 0 for minimum output to 1 for maximum output.
