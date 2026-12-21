# Standalone edge-sharpener module (goal as of 2026-11-30)

Scope: ONLY the sharpener, as a module (SMA in → sharpened edge out). An amplifier in front is allowed.
Input: flexible (logic level, fast multi-volt, or slow ns pulses).

## Physics conclusions (research + simulation)
1. **Passive linear PCB structures cannot do it.** An ideal equalizer on a 300 ps edge reaches 190 ps at 6 dB loss and 83 ps at 60 dB loss
  . A nonlinear element is mandatory.
2. **Diodes are the only cheap nonlinear element fast enough.** MLCC, ferrite, BST and saturable-inductor lines only work at ns/kV;
   optical (laser + photodiode) gives no faster edge and far less amplitude; MMIC/CMOS/SiGe need a fab (literature survey 2026-11-30).
3. **Best published PCB result:** 10.1 ps FWHM with both edges compressed (Rahman et al., IEEE TIM 2021, doi:10.1109/TIM.2021.3075526),
   SRD + varactor NLTL architecture.
4. **Physical floor of a diode NLTL:** t_r ≈ 2.2·Rs·C. Ideal diodes give 3-4 ps in our simulation; the buyable MAVR-011020
   (Rs about 13 Ω from Q) gives 13-15 ps.
5. **Input edge speed decides cost AND cleanliness** (see the figure): a 300 ps input into a long tapered line gives heavy ringing
   and soliton-like spikes. A ~35 ps input into a short line gives a clean edge.

![options](figs/sharpener_options.png)

## Simulated options (10 V, lumped model)
| Option | Input | Line | Edge | Waveform | Diode cost |
|---|---|---|---|---|---|
| **A: fast input + 20× MAVR-011020** | 35 ps | 13 mm | **15.1 ps** | **clean** (20 % overshoot, settles in about 50 ps) | **$61** |
| A': fast input + 10× MAVR | 35 ps | 6 mm | 18.9 ps | clean | $31 |
| A'': fast input + 30× MAVR | 35 ps | 19 mm | 13.9 ps | clean-ish (26 %) | $92 |
| B4: 40 BAS70L + 40 BAT62 + 20 MAVR | 300 ps | 222 mm | "12 ps" spike | **heavy ringing, 116 % overshoot**, not a clean step | $71 |
| B5: 30 MA46H120 + 20 MAVR | 300 ps | 98 mm | 13.4 ps | heavy ringing | $183 |
| uniform 149× MAVR | 300 ps | 96 mm | 15.4 ps | ok | $456 |
| cheap Schottky only (40 BAS70L) | 300 ps | 171 mm | 72 ps | | $2 |
(BAS70L/BAT62 Rs, Vj and M are assumed; no datasheet SPICE exists.)

## Recommended module architecture
```
SMA in ─> [1 amplifier / limiter]    ─> [2 SRD pre-sharpener]    ─> [3 MAVR line, 20 diodes]  ─> 2.92 mm out
          current switch, DAC amplitude   MMDB30-0805 (Tt 30-38 ps)    13 mm, flip-chip, Rogers
          (any input → ~300 ps, 2-12 V)   ~300 ps → ~35 ps              ~35 ps → ~15 ps
```
| Block | Part | Cost |
|---|---|---|
| 1 Amplifier/limiter | input comparator/limiter (ADCMP580 class, or bypass) + predriver + BFR106/BFQ19S current switch | EUR 15-40 |
| 2 SRD stage | MACOM MMDB30-0805 + bias choke/resistor | EUR 47-50 |
| 3 NLTL | 20× MAVR-011020-14110P | EUR 57 |
| Boards | small Rogers RO4350B 2-layer for blocks 2+3; FR4 for block 1 + power (or all on Rogers, the module is small) | EUR 30-60 `[UV]` |
| Connectors | SMA in, 2.92 mm out | EUR 35 |
| Power | DC-DC + LDOs + DAC/MCU (or a pot for manual amplitude) | EUR 15-30 |
| **Total** | | **≈ EUR 200-270** |

Expected: **about 15 ps edge (10-90 %) at about 10 V**, one edge polarity, repetition up to the amplifier limit (about 1 GHz),
amplitude ≤ about 12 V (SRD VBR 14 V, MAVR 22 V, 20 % overshoot). Lower amplitude → slower edge (5 V about 22 ps, 2 V about 40 ps)
unless the line runs at a fixed amplitude with an attenuator after it.

## Optimisation of option A, 35 ps input
| Variant | V | Line Z | Length | Edge | Overshoot | Diodes |
|---|---|---|---|---|---|---|
| 20× MAVR (reference) | 10 | 90 Ω | 13 mm | 15.1 ps | 19 % | 20 ($61) |
| 20× MAVR | 10 | 70 Ω | 23 mm | 18.3 ps | 24 % | 20 |
| 20× MAVR | 10 | 120 Ω | 8 mm | 14.2 ps | 18 % | 20 |
| 20× MAVR | 12 | 90 Ω | 12 mm | 13.7 ps | 20 % | 20 ($61) |
| **24× MAVR** | **12** | **120 Ω** | **9 mm** | **12.4 ps** | **21 %** | **24 ($73)** |
| 20× MAVR | 16 | 90 Ω | 10 mm | 11.9 ps | 19 % | 20 |
| 30× MAVR | 16 | 120 Ω | 10 mm | 10.3 ps | 25 % | 30 ($92) |
| 40× MAVR / 150 Ω / 25 ps input | 16 | | | 10.2 ps | 25-27 % | no further gain (floor) |
| 20× stacked pairs (2 in series) | 24 | 90 Ω | 6 mm | 15.7 ps | 0 % | 40 |
| 40× stacked pairs | 30 | 120 Ω | 7 mm | 9.8 ps | 14 % | 80 ($245) |
| 12 MAVR + 12 stacked (mixed) | 18 | 90 Ω | 10 mm | 13.1 ps | 11 % | 36 |

Conclusions:
- **Floor with MAVR-011020 ≈ 10 ps.** More sections, a higher line impedance or a faster input don't go below it; it is set by the diode's own Rs/Ls.
- **Higher line impedance (120 Ω)** helps (shorter line, faster edge). **70 Ω hurts.**
- **Higher voltage helps most**, but the module's amplitude is capped by the SRD (MMDB30 VBR 14 V) → about 12 V → **realistic ≈ 12.4 ps**.
  16 V (≈ 10-12 ps) would need a different pre-sharpener or a source that delivers ≥16 V directly at ~35 ps.
- **Stacked pairs** give a clean edge (0-14 % overshoot) and allow 24-30 V, but need 2× the diodes and the pitch becomes physically impossible
  (two dies per 0.2-0.3 mm section). **Not practical.**
- **Physical pitch check:** 24 sections in 9 mm = 0.375 mm pitch. Feasible only by alternating dies left/right of the line (0.75 mm per side),
  with the 0.4 mm die side along the line.

## DC bias / operating point: diodes on a DAC bias instead of ground
24× MAVR, 120 Ω, 35 ps input. Bias = idle voltage across the diodes (+ = reverse).
| Swing | Bias -0.4 V | 0 V | +1 V | +2 V | +4 V | +6 V |
|---|---|---|---|---|---|---|
| 4 V | 22.0 ps / 17 % | 23.1 / 14 % | 25.8 / 8 % | 27.8 / 4 % | 30.4 / 0 % | 31.9 / 0 % |
| 8 V | 14.8 / 22 % | 15.4 / 19 % | 17.6 / 11 % | 19.9 / 5 % | 23.9 / 0 % | 26.9 / 0 % |
| 12 V | 12.0 / 24 % | 12.4 / 21 % | 14.1 / 13 % | 16.1 / 6 % | 20.2 / 0 % | 23.8 / 0 % |
(edge 10-90 % / overshoot)

- **The bias is a DAC-tunable knob that trades edge speed against overshoot.** Reverse bias → cleaner but slower;
  0 to slight forward → fastest. The steepest part of the C-V curve is near 0 V, so that's where compression is strongest.
- **It does NOT decouple amplitude from edge speed.** At 4 V swing the edge stays ≥22 ps at any bias.
  For fast edges at low amplitude: run the line at a fixed ~12 V and attenuate after it.
- Recommended: put the bias into the signal (DC-coupled amplifier offset) rather than on the diode returns. Returning
  the diodes to a rail needs one RF bypass capacitor per diode, whose ESL adds to the critical diode inductance.
- Bias near forward conduction (-0.4 V) is at the edge of the model's validity (forward current is not modelled).

## Per-diode DAC bias, parallel lines, substrate: 24× MAVR, 12 V, 35 ps input
| Idea | Edge | Overshoot | Pitch |
|---|---|---|---|
| Reference: all diodes to ground (CPW grounds) | **12.4 ps** | 21 % | 0.37 mm |
| Per-diode bias ramp -0.4 → +3 V (ideal bypass) | 14.3 ps | 13 % | |
| Per-diode bias ramp +3 → -0.4 V | 14.0 ps | 12 % | |
| Last 6 diodes at +3 V ("damper") | 13.2 ps | 17 % | |
| **Realistic: per-diode bypass cap adds +0.15 nH** | **17.2 ps** | 30 % | |
| 2 parallel lines (100 Ω each, combined to 50 Ω) | 15.3 ps | 31 % | 0.99 mm |
| 3 parallel lines (150 Ω each) | 19.1 ps | 35 % | 1.48 mm |
| Substrate eps_eff 1.8 (PTFE e.g. RT5880) | 12.4 ps | 21 % | **0.45 mm** |
| eps_eff 1.15 (suspended / air line) | 12.4 ps | 21 % | **0.56 mm** |

- **Per-diode DACs:** no speed gain (bias only trades speed for overshoot), and the bypass capacitor each diode then needs
  costs +4.8 ps. **Not worth it.** A global bias via the signal offset gives the same knob for free.
- **Parallel lines:** more room, but each line must run at higher impedance → lower Bragg frequency → slower. Also 200-300 Ω
  traces are hard to make, and the lines need ps skew matching. **Not worth it.**
- **Diodes on the board underside:** need vias (+0.1-0.3 nH) → like the bypass-cap case, slower. **No.**
- **Best layout for room:** a coplanar line (CPW) with diodes **alternating to the left and right ground** (no vias, shortest
  ground path) → 0.74 mm per side on RO4350B. A **lower-eps substrate** (PTFE, eps_eff about 1.8) adds a further 20 % room at
  no speed cost; a suspended/air line adds 50 % but is mechanically complex.

## Open items / risks
1. **SRD stage not yet simulated.** The standard SPICE diode can't model snap-off; next step is a charge-control (Lauritzen-Ma) model in ngspice.
2. **One edge only.** For pulses with both edges sharp: a dual-polarity line (Rahman 2021) or two channels + combiner (06_system_design.md).
3. Flip-chip assembly at 0.65 mm pitch; real MAVR Rs (estimated 13 Ω).
4. openEMS check of the line section on RO4350B (lumped model has no loss/dispersion → reality somewhat worse).
5. Long-line ringing (options B) could perhaps be tamed with damping/termination. Not pursued, since option A is clean and cheaper.
