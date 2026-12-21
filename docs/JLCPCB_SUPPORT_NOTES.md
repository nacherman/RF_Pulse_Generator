# JLCPCB support: questions to expect and the answers to give

Every point where JLCPCB engineering / support may question the files, with the answer to send. **The board must be manufactured exactly as the files show.**

Status: prepared before the first order (2026-12-02). When support actually asks something, add it under
*Log of real questions* at the end with the date and the confirmed answer.

---

## 1. Material: they may offer FR-4 or another Rogers thickness
**Answer:** the material is **Rogers RO4350B, 1.524 mm (60 mil) core, Dk 3.66, 2 layers, 1 oz, ENIG**. Do **not**
substitute. The 50 Ω feed (0.90 mm trace, 0.15 mm gap) and the diode line (0.38 mm trace, 0.23 mm gap) are calculated
and simulated for exactly this core. If 1.524 mm is short, put the order on hold and tell us.

## 2. Copper runs to the board edge at J1/J2
**Risk:** DFM flags copper closer than 0.2 mm to the routed edge and pulls it back.
**Answer:** intentional. J1/J2 are 2.4 mm **end-launch** jacks (Cinch 147-0701-251): the 0.6 mm centre pad, the RF
trace and the two 3 mm GND pads beside it must run **to the board edge** (left and right edge of every board, 6 mm
zone). Do not pull them back. All other copper, including the GND fill, keeps 0.2 mm from the edge.

## 3. Panel: "the board is too small for PCBA" / panel questions
**Answer:** the Gerber is already a **customer panel**, 94.16 × 80.64 mm, 2 × 3 boards, 5 mm frame, 4 tooling holes
2 mm and 3 fiducials 1 mm (all centred 3.85 mm from the panel edge), 2 mm routed gaps. Mouse bites (0.5 mm holes,
0.8 mm pitch) are **only on the long board edges**. The short edges (2.4 mm jacks) must be cleanly routed - **no tabs,
no V-cut there**. Please do not re-panelize.

## 4. Paste on pads without parts (D1-D24)
**Risk:** support asks why D1-D24 have paste but no part, or removes the apertures.
**Answer:** intentional. D1-D24 (bare GaAs flip-chip dies) are fitted by us after delivery. Please **print paste on
all apertures of the stencil, including D1-D24, and reflow** - the pre-tinned pads are needed for our hand assembly.
J1-J4 have no paste.

## 5. Very small parts: 01005 capacitors
**Answer:** C1-C48 are 01005 (Standard PCBA), two per diode. The pads (0.22 × 0.24 mm) are slightly larger than in JLCPCB's own
01005 footprint (0.21 × 0.22 mm). Please use a thin stencil (0.08-0.10 mm). Do not change pad sizes.

## 6. Thin solder-mask bridges and 1:1 mask openings
**Answer:** mask openings are 1:1 with the pads (JLCPCB LDI process since 2025-06); mask bridges are ≥ 0.10 mm
(green, inside JLCPCB's limit). Keep them; they prevent solder bridges between the 01005 / die pads.

## 7. The narrow RF line, small vias, tented vias
**Answer:** all intentional and inside JLCPCB's limits: track/space ≥ 0.13 mm, vias 0.20/0.45 mm and 0.30/0.60 mm,
via hole-to-hole ≥ 0.30 mm, PTH to track ≥ 0.28 mm. Vias are tented (no mask opening). Do not change track widths or
gaps (impedance).

## 8. Order number / marking
**Answer:** "Remove Mark". No order number anywhere on the panel or boards.

---

## Order form recap
| Option | Value |
|---|---|
| Material | **Rogers RO4350B**, 1.524 mm, Dk 3.66 - **no substitute** |
| Layers / copper / finish | 2 / 1 oz / ENIG |
| Size | panel 94.16 × 80.64 mm (2 × 3 boards of 39.08 × 20.88 mm), Panel by Customer |
| Solder mask / silk | green / white, 1:1 openings, vias tented |
| Min track / spacing, via | 0.13 / 0.13 mm (design), via 0.2 / 0.45 mm |
| Mark on PCB | Remove mark |
| PCBA | Standard, top side, C1-C48 (01005) + RB1-RB24 (0402) only; paste also on the D1-D24 pads; thin stencil |

## Log of real questions
| date | question from JLCPCB | answer given / confirmed |
|---|---|---|
| | | |
