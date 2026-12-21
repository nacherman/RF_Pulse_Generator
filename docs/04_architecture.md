# Architecture (current recommendation, pending the HV output-stage research)

## Core principle (user's idea, adopted): slow cheap timing → HV stage → sharpener
The user's point is correct: the timing chain does **not** need fast edges. Cheap logic sets *when* and *how wide*.
The sharpener at the output sets the *edge speed*. The one consequence: the slow edges of the timing chain set the
**minimum width** (a sharpener can't rebuild a pulse that already collapsed into a triangle). So the cheaper and
slower the gate, the larger the minimum width. Edge speed is unaffected.

```
                 ┌──────────── MODE A: internal ────────────┐
 MCU (RP2040/STM32) ── SPI ──> Si5351 (≤200 MHz) / LMX2572 (≤6.4 GHz, optional)
                                         │
 EXT TRIG (SMA) ─> ADCMP580/582 comparator ┤  (MODE B: trigger)
                                         ▼
                                   fanout (2 paths)
                          ┌──────────────┴──────────────┐
                    direct + fixed delay        SY89296U delay (10 ps steps
                          │                     + FTUNE analog ~40 ps, DAC)
                          └──────────────┬──────────────┘
                                         ▼
                      ECL/CML gate NB7L86A (AND = 0-50 %, OR = 50-100 %)
                                         │  logic-level pulse, ~30 ps edges
                                         ▼
                  HV driver stage, swing ≈ DAC-controlled supply (2-10 V)   ← PENDING research
                                         │
                                         ▼
                  Sharpener board (separate, swappable): SRD / NLTL     ← research-grade for sub-10 ps
                                         │
                                         ▼
                              2.92 mm (40 GHz) output, 50 ohm
```

## Rep-rate / width method by range
| Range | Source | Width method |
|---|---|---|
| single shot to about 10 MHz | MCU/FPGA timer makes a long "start" level | gate: start AND NOT(delayed start); width = delay only, independent of period. >15 ns widths: FPGA coarse counter + delay IC |
| 10 MHz to about 1.2 GHz | Si5351 (≤200 MHz) or LMX2572 | split, one branch through SY89296U; AND/OR mode |
| (bonus, not required) 1.2 to 4 GHz | 2× LMX2572, shared reference + SYNC | relative phase via MASH_SEED (inferred from datasheet, unverified). **Dropped from phase 1: the user's target is up to about 1 GHz.** |

## Why these parts (cheapest that meet the spec)
| Function | Choice | Price | Why not the alternatives |
|---|---|---|---|
| Combiner | onsemi NB7L86A | about EUR 34 | HMC722/851 are 4-7× the price for faster edges we don't need (the sharpener makes the edges). Edge time `[UV]`; fallback HMC722. |
| Delay | Microchip SY89296U | about $15 | 10 ps steps, ±10 ps INL, <1 ps rms, FTUNE for sub-ps trim; better INL than MC100EP195/196 and NB6L295. HMC856 is $375. |
| Trigger in | ADI ADCMP580/582 | about $10-34 | 37 ps edges are plenty for a trigger input. |
| Low-rep clock | Si5351A | about $2 | |
| High-rep clock (optional) | LMX2572 (×1, or ×2 for width >1.2 GHz) | about $54 each | Si5345 is limited to 1028 MHz and has no fine phase step (brain-dump claim false). |
| MCU | RP2040 or STM32G4 | about EUR 5-10 | |
| Amplitude | DAC → adjustable supply of the HV stage | a few EUR | ADRF5720 40 GHz attenuator (about EUR 115) only if supply control proves unworkable. |
| RF board | 2-layer RO4350B 0.51 mm (JLCPCB), GCPW | `[UV]` quote | |
| Control/power board | 4-layer FR4 | about EUR 10 | |
| Output connector | 2.92 mm end-launch (Amphenol SV 1521-60051) | about EUR 25 | 26.5 GHz SMA (Cinch 142-0761-881, about EUR 11) is OK for ≥15 ps, not for sub-10 ps. |

## Rough BOM, cheapest version (excluding the pending HV stage + sharpener)
| Item | EUR |
|---|---|
| NB7L86A ×2 (gate + fanout) | 68 |
| SY89296U ×1 | 14 |
| ADCMP580/582 | 15-32 |
| Si5351A | 2 |
| MCU + 16-bit DAC | 15 |
| LDOs (LT3045/LT3094 or cheaper) + DC-DC | 25-45 |
| Connectors: 2× SMA in + 1× 2.92 mm out | 47 |
| PCBs (RF Rogers 2-layer + FR4 4-layer) | 60-90 `[UV]` |
| Passives, misc, enclosure | 40 |
| **Subtotal** | **≈ EUR 290-350** |
| + LMX2572 (high rep, optional) | +50 |
| + HV stage + sharpener | pending |

## Architecture B: "sharpen first, then combine": target minimum width about 5-10 ps (added 2026-11-30)
User requirement: the smallest generated pulse should be about 1-10 ps, with the width set by the fine offset between two edges.
Problem: any logic gate (AND/XOR) has a minimum pulse width ≈ its own edge time (best buyable about 14-19 ps edges →
about 20-30 ps minimum full-amplitude pulse). A fine 0.15 ps *offset* gives fine *resolution*, but not a short
*minimum width*.
Solution: put the combiner AFTER the sharpeners, and make it a linear passive subtractor:

```
 timing (Si534x / delay IC, fine Δt) ─┬─> CH A: logic → HV driver (DAC supply) → SRD/NLTL sharpener → +step ─┐
                                       └─> CH B: logic → HV driver (DAC supply) → SRD/NLTL sharpener → −step ─┤
                                                                                     resistive combiner (3 R, 40 GHz+, cents)
                                                                                                             ▼
                                                     output pulse: width = Δt, edges = sharpened edge time
```
- **Minimum width ≈ sharpened edge time** (target 5-10 ps; 1 ps is not realistic on a PCB). **Resolution = Δt resolution.**
- The passive combiner is correct HERE (earlier rejection was for combining unsharpened clocks): linear subtraction of
  two sharp steps gives a clean rectangle. Cost: 6 dB loss → the HV stage supplies the amplitude.
- **Amplitude matching** of CH A/B via the per-channel supply DACs (calibration), otherwise you get a step pedestal.
- **Slow (unsharpened) transitions** also subtract; with Δt << slow edge time the residue is small (≈ Δt / t_slow × amplitude).
  Can be cleaned up later if needed.
- The two channels need matched sharpeners (same layout, same parts).
- For wide pulses (>about 30 ps), Architecture A (gate → HV → sharpener) still works and can share the hardware.

## Stage ② (2-10 V voltage stage): research results 2026-11-30
| Option | Swing | Edges | Amplitude control | Price | Verdict |
|---|---|---|---|---|---|
| GaN HEMT Qorvo TGF2977-SM (DC-12 GHz) + predriver | up to about 10 V (follows drain supply) | about 70-150 ps `[UV]` | DAC → drain supply (user's VCC idea works here) | about EUR 40 + predriver, about EUR 60-80 total | **CHEAPEST. The slow edges are fine because the sharpener follows** |
| ADI HMC871LC5 modulator driver | up to about 3-4 Vpp | 17-20 ps (20-80 %) | VC pin 0-2 V | `[UV]` about EUR 300 | too expensive for the modular plan |
| ADI HMC870LC5 | 2.5-8 Vpp | about 20 ps | Vctl 0-2 V | EUR 320-430 | too expensive |
| ADI HMC994A distributed amp | about 10 V | no pulse data | Vdd | about EUR 235 | expensive, unverified |
| SiGe RF BJT (BFP740/840) | BVceo about 2-4 V `[UV]` | fast | — | EUR 0.20-0.60 | can't swing 10 V |
| Avalanche / DSRD | kV | ns | — | cheap | rep too low |

**Chosen direction (cheapest):** GaN switch stage (amplitude = DAC-controlled drain supply) → SRD (MMDB30-0805, Tt 30-38 ps,
BV ≥14 V → max about 10 V clean) converts the slow high-current drive into a fast step → optional PCB NLTL (varactors are cheap,
e.g. BBY65 about EUR 0.60, or MA46H120) compresses that edge toward about 10 ps `[UV]`.
Known couplings: SRD/NLTL edge time and delay shift with amplitude → per-amplitude calibration LUT, or run at fixed amplitude.
Low rep/single shot: bias tees cause baseline shift and droop → DC-coupled design or big broadband choke.

**Cost per channel (stage ② + ③), estimate:** GaN + predriver about EUR 60-80, SRD about EUR 45, NLTL varactors about EUR 5-20 → **about EUR 110-145.**
Architecture A (1 channel) total ≈ EUR 290-350 (stage ①, boards, connectors) + about EUR 125 ≈ **EUR 415-475**.
Architecture B (2 channels) ≈ **EUR 540-620 → over the ceiling.** Cost-down candidates: cheaper connectors (26.5 GHz SMA on the
inputs), a cheaper gate (NB7L86A only where needed), skipping LT30xx LDOs, finding a cheaper SRD.

## Design decisions still open
See `05_open_questions.md`.
