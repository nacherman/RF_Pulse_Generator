# JLCPCB order: NLTL Sharpener rev A9 (panel 2×3)

> ✅ Rev A9: 50 Ω line confirmed in the full-board 3D simulation (diode line 49.9 Ω, feeds 49.5 / 50.2 Ω).
> ERC 0, board and panel DRC 0 with the JLCPCB rules. Expected edge: 24-25 ps at 12 V / 35 ps input (README → Performance).

**What JLCPCB makes:** a **2×3 panel** (6 boards) on Rogers RO4350B 1.524 mm, and **Standard PCBA of C1-C48 and
RB1-RB24 only**. The diodes, both 2.4 mm jacks and both headers are bought and soldered by us
(`docs/ASSEMBLY_BY_HAND.md`). Why a panel: Standard PCBA (needed for 01005) accepts single boards from 70 × 70 mm and
needs edge rails + fiducials; one board is 39.08 × 20.88 mm. Every capability item is checked in `docs/JLCPCB_CAPABILITIES.md`.

| upload | file |
|---|---|
| Gerber (PCB) | **`fab/NLTL_Sharpener_JLCPCB_panel_gerbers.zip`** |
| BOM (PCBA) | **`fab/NLTL_Sharpener_JLCPCB_panel_BOM.csv`** (2 lines: 288 × C2168619, 144 × C25744) |
| CPL (PCBA) | **`fab/NLTL_Sharpener_JLCPCB_panel_CPL.csv`** (432 parts, panel coordinates, JLC rotations) |
| reference | `fab/NLTL_Sharpener_assembly_top.pdf`, `docs/gerber_preview.png` |

Support questions: prepared answers in **`docs/JLCPCB_SUPPORT_NOTES.md`** (log the real ones there).

## PCB form

| Option | Value | Why |
|---|---|---|
| Base Material | **Rogers** | RF design (material confirmed) |
| Material type | **RO4350B** | used in all simulations |
| Layers | 2 | |
| Dimensions | **94.16 × 80.64 mm** (panel; read from the Gerber) | |
| PCB Qty | 5 (minimum; = 30 boards) - or the lowest quantity the form allows | |
| Product Type | Industrial/Consumer electronics | |
| Different Design | 1 | one design, repeated |
| Delivery Format | **Panel by Customer** (panel already in the Gerber: 2 columns × 3 rows, frame, mouse bites) | if asked: "Panel format 2 × 3" |
| PCB Thickness | **1.524 mm** (shown as 1.52 / 1.5 mm) | ⚠️ 50 Ω geometry is designed for this core; no substitute |
| PCB Color | Green | 0.10 mm mask bridges are within spec only for green (white/black need 0.13 mm) |
| Silkscreen | White | |
| Surface Finish | **ENIG** | HASL is not offered for HF boards; flat pads for 01005 / dies |
| Outer Copper Weight | 1 oz | the only option for Rogers |
| Via Covering | **Tented** | no via has a mask opening |
| Min via hole size / diameter | **0.2 mm / (0.45 mm)** | standard price (0.2 mm with < 0.45 mm would cost extra) |
| Board Outline Tolerance | ±0.2 mm (regular) | |
| Mark on PCB | **Remove Mark** | no order number on the RF copper |
| Confirm Production file | **Yes** | |
| Edge plating / castellated / gold fingers / impedance control / via-in-pad | **No** | not needed (`JLCPCB_CAPABILITIES.md`) |

## PCB Assembly form

| Option | Value |
|---|---|
| PCBA Type | **Standard** (01005 → Standard; Economic only from 0402) |
| Assembly Side | Top side |
| PCBA Qty | **2 panels** (= 12 boards) - minimum; more if wanted |
| Edge Rails / Fiducials | already in the panel (5 mm frame, 3 × 1 mm fiducials, 4 × 2 mm tooling holes at 3.85 mm) |
| Confirm Parts Placement | **Yes** |
| Stencil | JLC standard for the order; thin stencil requested in the remark |
| Parts | BOM → C2168619 (Murata GRM0225C1E101JA02L, 01005 100 pF, extended part, 2 per diode) and C25744 (UNI-ROYAL 0402WGF1002TCE, 0402 10 kΩ, **basic** part), both in stock |

Check stock of C2168619 and C25744 on jlcpcb.com/parts on the order day.

## PCB remark (copy/paste)
```
Rogers RO4350B, 1.524 mm (60 mil) core, 2 layers, 1 oz, ENIG. Please do not substitute material or thickness
(RF design simulated for exactly this core). Panel by customer: 2 x 3 boards with 5 mm frame, mouse bites only on the
long edges, 2 mm routed gaps. On each board the copper at the left and right board edge (2.4 mm end-launch connector
pads + RF trace) runs to the edge on purpose - please do not pull it back there; all other copper keeps 0.2 mm.
Vias tented. No order number on the panel/boards.
```

## PCBA remark (copy/paste)
```
Assemble only C1-C48 (01005) and RB1-RB24 (0402) on every board, as in the BOM/CPL. D1-D24, J1-J4 are NOT assembled
(we fit them later), but PLEASE PRINT PASTE ON ALL PASTE OPENINGS INCLUDING THE D1-D24 PADS and reflow (pre-tinning
for our later hand assembly). J1-J4 have no paste. Please use a thin stencil (0.08-0.10 mm) for the 01005 parts.
```

## What JLCPCB checks, and where it is already verified
1. Design rules (tracks, vias, hole spacing, annular rings, edge, silk ≥ 1.0 mm, mask bridges) → KiCad DRC 0 (board
   and panel), `docs/JLCPCB_CAPABILITIES.md`. ✅
2. Panel for Standard PCBA (≥ 70 × 70 mm, rails, fiducials, tooling holes, mouse bites to spec) → panel DRC 0. ✅
3. Gerber completeness, outline, paste (1152 openings = 6 × 192) → `docs/gerber_preview.png`. ✅
4. BOM ↔ CPL ↔ JLC library footprints and rotations → checked against JLCPCB's own footprints
   (432 parts, 864 pads on their pads, no hand-fitted part in the CPL). ✅
5. Part stock → both parts in stock (C2168619: 33 574 on 2026-12-09, one panel needs 288). ⚠️ re-check on the order day.
6. Copper to the edge at J1/J2 → intentional, answer prepared (`JLCPCB_SUPPORT_NOTES.md` §2). ✅

## Files in the panel zip
```
NLTL_Sharpener_panel-F_Cu.gtl / B_Cu.gbl                 copper
NLTL_Sharpener_panel-F_Mask.gts / B_Mask.gbs             solder mask (1:1, vias tented)
NLTL_Sharpener_panel-F_Silkscreen.gto / B_Silkscreen.gbo silkscreen (panel text top, board labels bottom, >= 1.0 mm)
NLTL_Sharpener_panel-F_Paste.gtp                         paste: 1152 openings (C, RB, D pads), none on J1-J4
NLTL_Sharpener_panel-Edge_Cuts.gm1                       panel outline 94.16 x 80.64 mm, board outlines, mouse bites
NLTL_Sharpener_panel-PTH.drl                             432x 0.20, 408x 0.30, 48x 0.99, 288x 1.00 mm
NLTL_Sharpener_panel-NPTH.drl                            168x 0.50 mm (mouse bites), 4x 2.00 mm (tooling)
NLTL_Sharpener_panel-*-drl_map.gbr, -job.gbrjob          drill maps, Gerber job file
```

## Confirm with JLCPCB before paying
1. Paste printed and reflowed on the unpopulated D1-D24 pads (pre-tinning) - see PCBA remark.
2. Copper to the edge at J1/J2 accepted without pull-back.
3. Standard PCBA on the Rogers panel (no issue expected: Standard has no material/thickness limit).

## After delivery
`docs/ASSEMBLY_BY_HAND.md`: depanel, solder the 24 diodes (hot plate), diode test, headers, jacks, RF check.
