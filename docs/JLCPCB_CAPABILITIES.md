# JLCPCB capabilities vs. this board (complete review)

Source: jlcpcb.com → Capabilities → *Rigid PCB* and *PCBA* (read 2026-12-02). Every item on those pages is listed
here with the board's value and what to do: **use** (needed, set in the order), **ok** (we are inside the limit),
or **not needed** (option exists, not relevant for this board → leave at the default / "No").
The order form itself is `docs/ORDER_JLCPCB.md`.

**What JLCPCB does for us:** bare panel (2×3 boards, Rogers RO4350B 1.524 mm) + Standard PCBA of **C1-C48 (01005)
and RB1-RB24 (0402) only**, top side. **We do by hand:** 24 diodes, 2 × 2.4 mm connectors, 2 × 2×12 headers
(`docs/ASSEMBLY_BY_HAND.md`).

## 1. Material, stack-up, board

| JLCPCB item | JLCPCB capability | this board | status |
|---|---|---|---|
| RF PCB | "1 oz copper, 2-layer RF PCBs with Rogers and PTFE cores" | Rogers RO4350B, 2 layers, 1 oz | **use** (material confirmed by us) |
| Thickness | 0.4-4.5 mm | 1.524 mm core (finished ≈ 1.59 mm incl. copper) | **use**: select 1.52/1.524 mm, no substitute |
| Thickness tolerance (≥ 1 mm) | ±10 % | | ok (impedance set by the core, see `docs/08`) |
| Layer count | 1-32 | 2 | ok |
| Finished outer copper | 2-layer: 1 / 2 / 2.5 / 3.5 / 4.5 oz; RF: 1 oz | 1 oz | **use** 1 oz |
| Inner copper | 0.5 / 1 / 2 oz | – | not needed (2 layers) |
| Max. dimensions Rogers | 590 × 438 mm | panel 94.16 × 80.64 mm | ok |
| Min. dimensions FR4/Rogers | 3 × 3 mm | board 39.08 × 20.88 mm | ok |
| Dimension tolerance (routing) | ±0.2 mm regular, ±0.1 mm precision (needs ≥ 50 × 50 mm + 3 tooling holes ≥ 1.5 mm) | regular is enough | **ok, regular** (precision not needed) |
| Surface finish | HASL / ENIG / OSP; **HF boards: no HASL** | ENIG | **use** ENIG (flat pads for 01005, dies) |
| Solder mask colours | green, purple, red, yellow, blue, white, black (LPI) | green | **use** green (0.10 mm mask bridges allowed for green; white/black need 0.13 mm) |
| Solder mask Dk / thickness | 3.8 / ≥ 10 µm | simulated with 20 µm, εr 3.8 | ok |
| Controlled impedance (multilayer, ±10 %) | 4-32 layers | 2 layers, geometry simulated by us | **not needed** (not offered for 2 layers) |
| HDI / blind / buried vias / backdrill / blind slots | 4+ layers or HDI | – | **not needed** |
| Aluminium / copper core | – | – | not needed |

## 2. Drilling

| JLCPCB item | capability | this board | status |
|---|---|---|---|
| Drill diameter 2-layer | 0.15-6.3 mm | 0.20, 0.30, 0.99, 1.00 mm (+ panel NPTH 0.5 / 2.0 mm) | ok |
| Min. via hole / diameter | 0.15 / 0.25 mm; **0.2 mm hole with < 0.45 mm via costs extra** | 0.20 / **0.45 mm** (72/board), 0.30 / 0.60 mm (68/board) | ok, **standard price** (select "0.2 mm / 0.45 mm" or larger) |
| Via diameter − hole | ≥ 0.10 mm, 0.15 preferred | 0.25 / 0.30 mm | ok |
| Hole size tolerance | +0.13 / −0.08 mm | header 1.00 mm (0.64 mm pins), jack 0.99 mm | ok |
| Recommended PTH ≥ 0.5 mm (mask/tin in hole) | – | vias 0.2/0.3 mm are tented, not soldered | ok |
| Hole plating | 18 µm average | – | ok |
| Hole position tolerance | ±0.075 mm | – | ok |
| Via hole-to-hole | 0.2 mm | ≥ 0.30 mm | ok (DRC rule) |
| Pad hole-to-hole | 0.45 mm | ≥ 0.70 mm | ok (DRC rule) |
| Min. NPTH | 0.50 mm | mouse bites 0.50 mm, tooling 2.0 mm (panel frame only) | ok |
| Plated / non-plated slots, rectangular holes | 0.5 / 1.0 mm; rectangular not supported | none | not needed |
| Castellated holes | ≥ 0.5 mm | none | **not needed** |
| Press-fit, countersink | – | none | not needed |

## 3. Traces, pads, clearances

| JLCPCB item | capability | this board | status |
|---|---|---|---|
| Track / space 1 oz, 2-layer | 0.10 / 0.10 mm | ≥ 0.13 / 0.13 mm (bias traces 0.13 mm, RF line 0.38 mm, gaps 0.15 / 0.23 mm) | ok (DRC) |
| Track width tolerance | ±20 % (their example: 0.10 ± 0.02 mm) | ±0.03 mm on our traces (gap changes the other way). Diode line 0.38 ± 0.03 mm → about ±1.1 Ω (simulated: w 0.30/0.38/0.42 → 53.0/50.3/48.7 Ω); feed: ≈ ±3 Ω computed for the earlier 1.121 mm feed (not redone for 0.90 mm). ≤ 3 % reflection | ok, accepted (no tighter tolerance offered for 2-layer) |
| PTH annular ring 2-layer 1 oz | ≥ 0.25 mm recommended, 0.18 mm absolute | headers 0.35 mm, jacks 0.505 mm | ok |
| Via hole to track | 0.2 mm | ≥ 0.2 mm | ok (DRC hole clearance) |
| PTH to track | 0.28 mm (0.35 recommended) | ≥ 0.28 mm | ok (DRC rule) |
| NPTH to track | 0.2 mm | mouse bites touch the board edge, board copper 0.2 mm inside | ok (panel DRC) |
| Pad to track | 0.1 mm | ≥ 0.13 mm | ok (DRC rule) |
| SMD pad to pad, different nets | 0.15 mm | ≥ 0.15 mm | ok (DRC rule) |
| Minimum SMD pad | 0.25 × 0.25 mm (general) | 01005 pads 0.22 × 0.24 mm, die pads 0.215 × 0.19 mm | ok: JLCPCB's own 01005 footprint has 0.21 × 0.22 mm pads; die pads are datasheet land pattern, only pre-tinned |
| BGA pads | 0.2 mm, ENIG | – | not needed |
| Same-net track spacing | 0.25 mm | narrow same-net gaps only inside GND fingers | ok |
| Hatched grid, trace coils | – | none | not needed |
| Copper to routed edge | ≥ 0.2 mm | 0.2 mm (GND fill pulled back), **except J1/J2 pads + RF launch to the edge** | ok, exception intentional (remark, `JLCPCB_SUPPORT_NOTES.md` §2) |
| Copper to V-cut edge | ≥ 0.4 mm | no V-cut | not needed |

## 4. Solder mask and silkscreen

| JLCPCB item | capability | this board | status |
|---|---|---|---|
| Mask expansion | 1:1 (LDI since 2025-06) | 1:1 | ok |
| Mask opening to neighbouring trace | ≥ 0.09 mm | ≥ 0.13 mm | ok |
| Mask bridge (1 oz, green) | 0.10 mm | ≥ 0.10 mm (DRC) | ok |
| Plugged vias (mask filled) / via-in-pad (epoxy/copper filled, capped) | options | vias tented, no via in pad | **not needed** → "Tented" |
| Silk line width | ≥ 0.15 mm | 0.18 mm | ok |
| Silk text height | ≥ 1.0 mm | ≥ 1.0 mm (all labels on the bottom) | ok (DRC) |
| Pad to silkscreen | 0.15 mm | ≥ 0.15 mm | ok (DRC) |

## 5. Outline and panel

| JLCPCB item | capability | this board / panel | status |
|---|---|---|---|
| Routed edges | copper ≥ 0.2 mm | see §3 | ok |
| Mouse-bite panel | spacing 1.6 or 2 mm; holes 0.5-0.8 mm, 0.2-0.3 mm between holes; tab ≥ 5 mm; 5 mm tooling edges, 2 mm tooling holes, 1 mm fiducials at 3.85 mm | 2 mm gaps; 0.5 mm holes at 0.8 mm pitch (0.3 mm webs); 5 mm tabs only on the long edges; 5 mm frame; 4 × 2 mm tooling holes + 3 × 1 mm fiducials at 3.85 mm | **use** (`kicad/panel/`) |
| V-cut | copper ≥ 0.4 mm, ±0.4 mm | – | **not used**: the connector edges need clean routed edges |
| Panelization with space | ≥ 2 mm | 2 mm | ok |
| Edge plating / plated edges | ≥ 10 × 10 mm, ENIG, ≥ 3 breaks | – | **not needed**: GND continuity comes from the via fences; the 2.4 mm jacks solder to top pads + through holes |
| Gold fingers | – | – | not needed |

## 6. Assembly (PCBA)

| JLCPCB item | Economic | Standard | this board | status |
|---|---|---|---|---|
| Minimum package | 0402 | **01005** | 01005 capacitors | **Standard PCBA required** |
| Single-board size | 10 × 10 mm min. | **70 × 70 mm min.** | board 39 × 21 mm | **panel required** → 2×3 panel 94 × 81 mm |
| Panel size | – | 70 × 70 to 250 × 250 mm | 94.16 × 80.64 mm | ok |
| Edge rails / fiducials | – | **necessary** | 5 mm frame, 3 fiducials, 4 tooling holes | ok |
| Sides | single | single & double | top only | ok |
| Thickness / finish / colour / stack-up | limited | no limit | Rogers 1.524 mm, ENIG, green | ok (Standard) |
| Reflow temperature | 255 ± 5 °C | 240 ± 5 °C | C0G 01005, thick-film 0402 | ok |
| SPI / AOI / visual | – | yes / yes / yes | – | included |
| X-ray | BGA etc. | BGA etc. | no hidden-joint parts placed by JLC | not needed |
| THT (wave soldering) | yes | yes | headers / jacks soldered by us | **not used** |
| Unused through-holes | protected from solder | | header + jack holes stay open | ok |
| Step stencil | recommended for very different package sizes | | only 01005 + 0402 + die pads (all small) | **not needed**; ask for a thin stencil (0.08-0.10 mm) |
| Stacked parts, MCU programming, wires | options | | – | not needed |
| Build time | 1-3 days | ≥ 4 days | | Standard |

## 7. Parts (JLCPCB library)
| ref | LCSC | stock 2026-12-09 | by |
|---|---|---|---|
| C1-C48 | C2168619 (Murata GRM0225C1E101JA02L) | 33 574 | JLCPCB (extended part) |
| RB1-RB24 | C25744 (UNI-ROYAL 0402WGF1002TCE) | 31 434 324 | JLCPCB (**basic** part, no feeder fee) |
| D1-D24 | (C7543716, stock 0) - MACOM MAVR-011020-14110P | bought by us | hand (pads pre-tinned by JLCPCB) |
| J1, J2 | (C3173859, stock 0) - Cinch 147-0701-251 | bought by us (Mouser 530-147-0701-251) | hand |
| J3, J4 | (C5383110) - 2×12 header 2.54 mm | bought by us | hand |
