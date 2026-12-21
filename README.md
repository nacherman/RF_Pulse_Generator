# NLTL Sharpener: 24-diode varactor edge sharpener with per-diode bias (rev A9)

This board makes fast pulse edges faster. A pulse enters at the 2.4 mm jack J1, runs along a 50 Ω line that is loaded
with **24 GaAs flip-chip varactor diodes** (a nonlinear transmission line, NLTL) and leaves at J2 with a steeper edge.
The diode capacitance falls with voltage, so the top of the edge travels faster than the bottom and the edge compresses:
a **35 ps / 12 V input edge leaves with about 24-25 ps** (simulation; 17 ps in the idealised circuit model).

Every diode has its **own DC bias**: 24 DAC channels (EVAL-AD5370) connect through two 2×12 headers, so the compression
can be tuned diode by diode. The board is made by **JLCPCB** (Rogers RO4350B, 01005 capacitors and 0402 resistors
assembled there); the bare diode dies, the jacks and the headers are soldered by hand.

![signal on the board](docs/figs/board_signal_still.png)

*The board layout with the simulated signal 330 ps after a 12 V / 35 ps edge entered at J1: the edge has passed the
24 diodes (squares, coloured by their voltage) and runs sharpened towards J2. Inset: voltage at J1 (blue) and J2 (orange).*

| part of the signal path | what it does |
|---|---|
| **J1 → feed** | 2.4 mm end launch into a 50 Ω coplanar line (CPWG) with a two-row via fence |
| **taper** | 0.4 mm transition from the 0.90 mm feed trace to the 0.38 mm diode line |
| **diode line** | 24 × MACOM MAVR-011020 at 0.96 mm pitch, alternating sides: **49.9 Ω**, compresses the rising edge |
| **bias network** (per diode) | **two** 100 pF 01005 to GND, one on each flank of the die (RF ground) + 10 kΩ 0402 → via → header (DC bias) |
| **feed → J2** | 50 Ω line out to the second 2.4 mm jack |

![top](renders/NLTL_Sharpener_top_angle.png)
![bottom](renders/NLTL_Sharpener_bottom_angle.png)

## Board

| | |
|---|---|
| Size | **39.08 × 20.88 mm** |
| Laminate | Rogers RO4350B, 1.524 mm core, Dk 3.66, Df 0.0037 |
| Layers | 2: top = RF line, diodes, GND; bottom = GND plane + 24 bias traces to the headers |
| Copper / finish | 1 oz, ENIG; green solder mask (1:1 openings, vias tented), white silk (labels on the bottom) |
| Connectors | 2 × Cinch 147-0701-251, 2.4 mm end launch, 0-50 GHz  |
| Feed | 50 Ω CPWG: trace 0.90 mm, gap 0.15 mm, via fence 2 rows, 0.30 mm drill, 0.6 mm pitch |
| Diode line | trace **0.38 mm**, gap **0.23 mm**, 24 diodes, pitch **0.96 mm** (1.92 mm per side), 23.04 mm long |
| Diodes | MACOM **MAVR-011020-14110P**, GaAs hyperabrupt varactor, flip-chip case 1500 (0.76 × 0.41 mm); cathode on the line |
| Per diode | 2 × C 100 pF C0G 01005 (C1-C48), one each side of the die, each with a GND via; RB 10 kΩ **0402** → 0.20 mm via → bottom trace |
| Headers | J3 (D1, D3 … D23) and J4 (D2, D4 … D24), 2×12, 2.54 mm; odd pins = bias, even pins = GND |
| Signal | positive pulses 0 … +15 V; bias 0 … −10 V per diode; line + bias ≤ 20 V |

![diode section](renders/NLTL_Sharpener_top_diodes.png)

![diodes close-up](renders/NLTL_Sharpener_diodes_angle.png)

*Diode section (KiCad 3D renders): the 0.38 mm line runs between the two rows of dies. Each MACOM die is drawn as the real
part (0.76 × 0.41 × 0.20 mm on solder bumps) with its printed diode symbol: the **bar (cathode)
faces the RF line** for all 24 dies, the anode sits on the bias island. On both flanks of each die an 01005 capacitor
(RF ground of the anode), further out the 0402 bias resistor (the GND fill passes between its pads) and the bias via.*

### Bias header pin map
| J3 pin | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 | 21 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| diode | D1 | D3 | D5 | D7 | D9 | D11 | D13 | D15 | D17 | D19 | D21 | D23 |

| J4 pin | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 | 21 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| diode | D24 | D22 | D20 | D18 | D16 | D14 | D12 | D10 | D8 | D6 | D4 | D2 |

Even pins (2 … 24) of both headers = GND. Bias = voltage on the diode anode: 0 V = fastest edge, negative = more
reverse bias (smaller capacitance, cleaner but slower edge). Keep it ≤ +0.5 V.

## Manufacturing (JLCPCB) and hand assembly

**JLCPCB** makes a **2×3 panel** (94.16 × 80.64 mm, Rogers RO4350B 1.524 mm, ENIG) and solders **only the 48 capacitors
(01005) and 24 resistors (0402)** per board; it also pre-tins the diode pads. We buy and solder the 24 diodes, both
2.4 mm jacks and both headers. Why a panel: JLCPCB's Standard assembly (needed for 01005) takes boards from 70 × 70 mm
with rails and fiducials.

| document | content |
|---|---|
| **[docs/ORDER_JLCPCB.md](docs/ORDER_JLCPCB.md)** | every order-form option, remarks to copy, files to upload, what to confirm |
| **[docs/JLCPCB_CAPABILITIES.md](docs/JLCPCB_CAPABILITIES.md)** | every item of JLCPCB's PCB + PCBA capability pages vs. this board: used / ok / not needed |
| **[docs/JLCPCB_SUPPORT_NOTES.md](docs/JLCPCB_SUPPORT_NOTES.md)** | prepared answers for JLCPCB support + log of real questions |
| **[docs/ASSEMBLY_BY_HAND.md](docs/ASSEMBLY_BY_HAND.md)** | depanel, diodes on the hot plate (polarity!), diode test, headers, jacks |

![panel](renders/NLTL_Sharpener_panel_top.png)

*The order panel (KiCad render with all parts, also the hand-fitted ones): 6 boards, 5 mm frame with 4 tooling holes and
3 fiducials, mouse-bite tabs only on the long edges, the jack edges cleanly routed.*

| upload | file |
|---|---|
| PCB (Gerber + Excellon) | `fab/NLTL_Sharpener_JLCPCB_panel_gerbers.zip` |
| PCBA BOM | `fab/NLTL_Sharpener_JLCPCB_panel_BOM.csv` |
| PCBA CPL | `fab/NLTL_Sharpener_JLCPCB_panel_CPL.csv` |

| ref (per board) | qty | part | LCSC / source | fitted by |
|---|---|---|---|---|
| C1-C48 | 48 | Murata GRM0225C1E101JA02L 100 pF C0G 01005 | C2168619 (extended) | JLCPCB |
| RB1-RB24 | 24 | UNI-ROYAL 0402WGF1002TCE 10 kΩ 1 % 0402 | C25744 (**basic** part) | JLCPCB |
| D1-D24 | 24 | MACOM MAVR-011020-14110P flip-chip varactor | DigiKey (we buy) | us (pads pre-tinned by JLCPCB) |
| J1, J2 | 2 | Cinch 147-0701-251 2.4 mm end launch | Mouser 530-147-0701-251 | us |
| J3, J4 | 2 | 2×12 pin header 2.54 mm | any (e.g. C5383110) | us |

![gerber preview](docs/gerber_preview.png)

## Electrical rules
- **Input must be positive** (0 … +15 V). The diodes block for positive line voltage; below about −1.2 V they conduct and clip.
- **Bias via J3/J4:** the diode's reverse voltage = V_line − V_bias. **V_bias = 0 … −10 V** adds reverse bias (cleaner,
  slower edge); 0 V = fastest. Keep V_bias ≤ +0.5 V (forward conduction otherwise; RB limits it to < 1 mA, not destructive).
- Peak line voltage + |V_bias| ≤ about 20 V (diode breakdown 22 V).
- **Die polarity** (hand assembly): the printed bar on the die = cathode, towards the RF line (footprint pad 1 "K").
  Test every diode after soldering (`docs/ASSEMBLY_BY_HAND.md` §3).

## Performance (simulated)

![TDR and S-parameters](docs/figs/board_final_A9_verify.png)

| quantity | result |
|---|---|
| diode line impedance (TDR, 60 ps / 20 ps) | **49.9 / 49.7 Ω** (ripple 47.5-52.1 Ω) |
| input / output feed | 49.5 / 50.2 Ω |
| 2.4 mm launch | 49.2-49.3 Ω |
| S11 | < −10 dB up to about 20 GHz |
| S21 (insertion loss) | −0.4 dB at 10 GHz, −1.6 dB at 20 GHz |
| upper band edge (Bragg cut-off of the loaded line) | **about 24.4 GHz**; −22.6 dB at 30 GHz |
| section delay / L / C | 8.16 ps, 407 pH, 164 fF per section (67 fF of it diode) |

The line passes up to about 24.4 GHz. That limit comes from the per-diode bias: every die needs an RF capacitor on
each flank, which makes each 0.96 mm section heavier.

**Edge compression** (diode: MACOM SPICE model, Cj0 0.233 pF, Vj 1.13 V, M 0.70, Rs 13 Ω, Ls 0.08 nH):

| input edge | amplitude | output edge | overshoot |
|---|---|---|---|
| 35 ps | 12 V | **24.1-24.8 ps** | about 17 % |
| 35 ps | 8 V | 25.4-26.0 ps | about 17 % |
| 35 ps | 6 V | 27.0-27.6 ps | about 16 % |
| 60 ps | 12 V | 27.7-28.3 ps | about 10 % |

![edge with board response](docs/figs/edge_A9_emcorr.png)

The board needs a fast source: **≤ 35-60 ps input edges at about 8-16 V**. A measurement of the first boards (S21 with
a VNA, edge with a fast scope) is the real check.

## Videos
- [videos/board_nltl_edge.gif](videos/board_nltl_edge.gif): the 12 V / 35 ps edge travelling over the board layout, diodes coloured by their voltage.
- [videos/board_field_A9.gif](videos/board_field_A9.gif) ([mp4](videos/board_field_A9.mp4)): electric field of a 6-28 GHz pulse
  travelling from J1 to J2 through the copper (top: Ez in the substrate, bottom: |E| above the copper).
- [videos/nltl_edge.gif](videos/nltl_edge.gif), [nltl_edge_60ps.gif](videos/nltl_edge_60ps.gif), [nltl_edge_6V.gif](videos/nltl_edge_6V.gif):
  voltage along the line vs time (12 V / 35 ps, 60 ps input, 6 V input).

## Simulation results and design reports
| where | contents |
|---|---|
| `ems_results/` | every openEMS 3D run (S-parameters `ports_e1.npz`, TDR, `verify.json/png`, port probes); final board = `board_final_A9/`, edge results `edge_A9/`; `geometries/` = copper model of each variant |
| `results/circuit_sweep/` | nonlinear circuit sweep of line/diode configurations (metrics per run, JSON lines) |
| `results/line_and_driver/` | 2D line field-solver results, substrate thickness study, driver-stage sweep output |
| `docs/figs/` | figures: board TDR / S-parameters, edge, EM model views, line impedance, PCB and schematic views |
| `docs/01`-`08` | design reports: requirements, option evaluation, reality check, architecture, open questions, system design, sharpener module, PCB and manufacturing |
| `ref/models/` | BFR106 SPICE model and datasheets (driver stage) |

## Checks (`fab/check_report.txt`)
| check | result |
|---|---|
| ERC (schematic, `kicad/erc.rpt`) | 0 messages |
| DRC with the JLCPCB rules (`kicad/drc.rpt`), all severities | 0 violations, 0 unconnected |
| DRC of the panel (`kicad/panel/panel_drc.rpt`) | 0 violations |
| DFM limits (`fab/dfm_report.txt`) | all pass |
| CPL on JLCPCB's own footprints (`fab/jlc_cpl_check.txt`) | 432 parts / 864 pads on their pads |
| Gerber read-back (`fab/gerber_check.txt`) | layers, outline, 1152 paste openings, drills |
| JLCPCB parts stock (`fab/jlc_parts_check.txt`) | both assembled parts in stock |

![placement check](docs/jlc_placement_check.png)

## Files
| folder / file | contents |
|---|---|
| `kicad/nltl_sharpener.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_dru` | KiCad 10 project of one board, with the JLCPCB design rules |
| `kicad/NLTL.pretty/`, `kicad/NLTL.3dshapes/` | footprints (Cinch launch, MACOM case 1500, 01005, 0402, header) and 3D models |
| `kicad/panel/` | 2×3 order panel |
| `fab/` | JLCPCB package: panel Gerber zip (+ unpacked `gerber/`), BOM, CPL, full BOM, assembly drawing; `single_board/` = Gerber of one board |
| `docs/` | order form, JLCPCB capability review, support notes, hand assembly, schematic PDF, design reports `01`-`08`, figures |
| `renders/` | KiCad 3D renders |
| `videos/` | animations of the edge and the field on the board |
| `ref/datasheets/` | MACOM MAVR-011020 and Cinch 147-0701-251 datasheets |
| `ems_results/`, `results/` | simulation results (see above) |
