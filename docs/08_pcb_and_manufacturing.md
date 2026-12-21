# NLTL sharpener board, rev A9: PCB, simulation results, manufacturing (JLCPCB)

> Order form: **`docs/ORDER_JLCPCB.md`**. The full-board openEMS run of rev A9 is clean (2026-12-10); order after the user's go (edge estimate 24-25 ps).

## What the board is
Standalone edge sharpener: 2.4 mm IN → 50 Ω CPWG → 24-diode varactor NLTL → 50 Ω → 2.4 mm OUT.
Each diode has its own DC bias (per-diode DAC, EVAL-AD5370 via jumper wires) and a local RF ground.

| Item | Value |
|---|---|
| Board | **39.08 × 20.88 mm**, **RO4350B 1.524 mm, 2 layers**, 1 oz, ENIG, green mask, white silk |
| Connectors | J1/J2 **Cinch 147-0701-251** (2.4 mm, 50 GHz, end launch); same footprint and 3D model as the antenna project (`cschalast/bowtie_antenna`) |
| Feed | 50 Ω CPWG w 0.90 / g 0.15 mm (no mask on the feed), two-row via fence → 0.4 mm taper |
| Diode line | **w 0.38 / g 0.23 mm**, 24 diodes at **0.96 mm** pitch, alternating sides, 23.04 mm, **49.9 Ω** (full-board openEMS) |
| Diodes | 24× **MACOM MAVR-011020-14110P** (GaAs flip-chip varactor, case 1500); cathode on the line, anode on the bias island |
| Per diode | **2 ×** C 100 pF C0G **01005** (C1-C48), one on each flank of the die (RF ground of the anode), each with a GND via; RB 10 kΩ **0402** (C25744, JLC basic part; GND fill passes between its pads) → via → bottom trace → J3/J4 |
| Headers | J3 (2×12) = bias of D1, D3, … (above the line); J4 = D2, D4, … (below); odd pins = BIAS, even pins = GND (`kicad/pin_map.json`) |

## Electrical rules for using it
- **Input must be positive** (0 … +15 V). The diodes block for positive line voltage; below about −1.2 V they conduct and clip.
- **Bias via J3/J4:** the diode's reverse voltage = V_line − V_tab. **V_tab = 0 … −10 V** adds reverse bias (cleaner, slower
  edge); 0 V = fastest. Keep V_tab ≤ +0.5 V (forward conduction otherwise; RB limits it to < 1 mA, not destructive).
- Peak line voltage + |V_tab| ≤ about 20 V (diode breakdown 22 V).

## Simulation results
### Full board (openEMS 3D, run `board_final_A9`, real copper of both layers from `kicad/geometry.json`)
24 diodes (junction C 0.067 pF = mid range), bottom bias traces and vias, solder, die bodies, mask, connector pins;
DC-free excitation 6-28 GHz, 200k steps. Results: `ems_results/board_final_A9/` (verify.json/png).

| quantity | result | target |
|---|---|---|
| diode line (TDR 60 / 20 ps) | **49.9 / 49.7 Ω**, ripple 47.5-52.1 Ω | 50 ± 0.5 Ω |
| feed in / out | 49.5 / 50.2 Ω | 50 ± 1 Ω |
| 2.4 mm launch | 49.2-49.3 Ω | 50 ± 1 Ω |
| S11 | < −10 dB up to about 20 GHz | |
| S21 | −0.4 dB @ 10 GHz, −1.6 dB @ 20 GHz, cut-off about 24.4 GHz, −22.6 dB @ 30 GHz | |

The 24.4 GHz cut-off is the accepted limit of the A9 layout (two 01005 caps per diode at 0.96 mm pitch, user decision
2026-12-09). The shorter-pitch layouts A5-A8 had a reflective stop band inside the signal band (A5 full board 11-19 GHz,
A7 13.8-22.7, A8 16.0-22.2 GHz in the 12-diode model); the isolation runs of 2026-12-07/08 traced it to the top side of
the diode section (one-sided RF capacitor / GND notch), and a second capacitor on the other flank removed it in the model
(`short_dual`). Every run: `ems_results/`.

Width tuning (12-diode short models with the real jacks): w 0.30 mm → 53.0 Ω, 0.42 → 48.7 Ω,
**0.38 → 50.3 Ω**; the full board with w 0.38 reads 49.9 Ω.

Section delay: S21 group delay full board (24 diodes) − short model (12 diodes, same feeds/jacks) = 97.9 ps / 12 =
**τ = 8.16 ps** (6-10 GHz; 8.57 ps at 8-14 GHz) → L = Z·τ = 407 pH, C = τ/Z = 164 fF per section (67 fF of it the diode).

### Edge (nonlinear transient simulation + full-board response)
MACOM SPICE diode (Cj0 0.233 pF, Vj 1.13, M 0.70, Rs 13 Ω, Ls 0.08 nH), sections from the full-board run (Z 49.9 Ω,
τ 8.16 / 8.57 ps; range = the two τ). Circuit model: `ems_results/edge_A9/edge_A9_final.json`
(small-signal cut-off 37-39 GHz, optimistic). With board response:
`ems_results/edge_A9/edge_A9_emcorr.json/png` (model output filtered by S21_EM / S21_model,lin with a lossless junction
like the EM; first-order estimate, the number to expect).

| Condition | circuit model | **with board response** |
|---|---|---|
| 35 ps input, 12 V | 16.8-17.4 ps (overshoot 28-29 %) | **24.1-24.8 ps** (17-18 %) |
| 35 ps input, 8 V | 19.7-20.3 ps | 25.4-26.0 ps |
| 35 ps input, 6 V | 22.4-23.0 ps | 27.0-27.6 ps |
| 60 ps input, 12 V | 20.1-20.7 ps | 27.7-28.3 ps |
| 35 ps input, 4 V | 27.3-27.8 ps | - |
| 100 ps input, 12 V | 52.4-53.3 ps | - |

Reference under the same circuit model: the docs/07 design with the diodes grounded directly (no per-diode bias) gives
12.4 ps at 12 V / 35 ps. The 24.4 GHz cut-off depends on the openEMS junction model (lossless C slab between the die
pads); S21 and edge measurements on the first boards are the real check.

## Manufacturing (JLCPCB) and hand assembly
JLCPCB: 2×3 panel (94.16 × 80.64 mm) on RO4350B 1.524 mm, Standard PCBA of C1-C48 + RB1-RB24 only, paste also on the
D1-D24 pads (pre-tinning). We fit D1-D24, J1-J4 (`docs/ASSEMBLY_BY_HAND.md`).
Order form `docs/ORDER_JLCPCB.md`; capability review (every JLCPCB PCB/PCBA item: used / ok / not needed)
`docs/JLCPCB_CAPABILITIES.md`; support Q&A `docs/JLCPCB_SUPPORT_NOTES.md`.

Design rules = JLCPCB's limits with margin (track/space ≥ 0.13 mm, SMD pad-pad ≥ 0.15, via 0.20/0.45, PTH-track ≥ 0.28,
copper-edge ≥ 0.2 except J1/J2, silk ≥ 1.0 mm, mask bridge ≥ 0.10). JLCPCB track-width tolerance ±20 % (±0.03 mm) moves
the diode line by about ±1.1 Ω (openEMS width tuning: 0.36 Ω per 0.01 mm); the feed sensitivity was computed for the
earlier 1.121 mm feed (≈ ±3 Ω) and not redone for 0.90 mm.
Checks (`fab/check_report.txt`): ERC 0, board + panel DRC 0, DFM, CPL overlay, Gerber, parts) → all pass.

## Risks / open points
1. **Die polarity** (hand assembly): the die back carries a printed diode symbol, **bar = cathode**, which goes towards
   the RF line (footprint pad 1 "K"). Test every diode after soldering (`docs/ASSEMBLY_BY_HAND.md` §3).
2. The per-diode RF capacitors make the line sections heavier (cut-off about 24.4 GHz) and limit the edge to about
   24-25 ps at 12 V / 35 ps (17 ps in the idealised circuit model); diodes straight to GND would give about 12.4 ps, but then there is no per-diode bias
   (user's chosen trade-off, 2026-12-08/09).
3. The 2.4 mm launch uses the antenna project's pad blended into the 0.90 mm feed; full-board TDR 49.2-49.3 Ω (within ±1 Ω).
4. Solder mask over the RF line (20 µm, εr 3.8) is included in all openEMS models.

## Files
| Path | Content |
|---|---|
| `kicad/nltl_sharpener.kicad_dru` | JLCPCB custom DRC rules |
| `kicad/NLTL.pretty/`, `kicad/NLTL.3dshapes/` | footprints (Cinch launch, MACOM case 1500, 01005, header) and 3D models |
| `kicad/geometry.json` | exact copper polygons + vias + pads → input of the openEMS full-board model |
| `fab/` | JLCPCB package (Gerber zip, BOM, CPL, assembly drawing) + check reports |
| `docs/schematic_nltl_sharpener.pdf` | schematic |
