# Hand assembly after delivery: diodes, headers, 2.4 mm jacks

JLCPCB delivers the 2×3 panel with **C1-C48 (01005, two per diode) and RB1-RB24 (0402) soldered** and the **diode pads pre-tinned**
(paste printed and reflowed, no part). We fit the rest:

| ref | part | qty per board | buy |
|---|---|---|---|
| D1-D24 | MACOM MAVR-011020-14110P, GaAs flip-chip varactor, case 1500, pocket tape | 24 (+ spares) | DigiKey / MACOM |
| J3, J4 | 2×12 pin header, 2.54 mm, straight (e.g. LCSC C5383110 or any brand) | 2 | any |
| J1, J2 | Cinch 147-0701-251, 2.4 mm end-launch jack | 2 | Mouser 530-147-0701-251 |

Datasheet rules for the die (`ref/datasheets/MAVR-011020-1411.pdf` p.2): mount **junction side down** with Sn63/Pb37
or RoHS solder (reflow profile: MACOM application note M538); **max. mounting temperature +260 °C**; ESD sensitive;
**do not clean the die after mounting** → use no-clean flux.

Tools: stereo microscope, ESD mat + wrist strap, fine tweezers (vacuum pick-up is best), no-clean tacky gel flux,
hot plate (or reflow oven) with temperature control, soldering iron, lab supply + µA meter.

## 1. Depanel
Break the boards out along the mouse-bite rows (only on the long edges, the sides with the headers): hold the board
flat, bend the frame away with pliers, never flex the diode area. File the small web stubs flush. The left/right
edges (2.4 mm jacks) are routed and need no work - do not file them (copper runs to the edge there).

## 2. Diodes D1-D24 (first, while the board is flat and has no headers/jacks)
1. Put a thin film of tacky no-clean flux on the pre-tinned diode pads (two small pads per diode, between the line and
   each 01005 capacitor).
2. Place each die **printed side up** (junction down), long side across the line: **the bar of the printed diode
   symbol points to the RF line** (cathode on the line, anode on the bias island) - see `renders/NLTL_Sharpener_diodes_angle.png`
   and the assembly drawing `fab/NLTL_Sharpener_assembly_top.pdf` (pad "K" = cathode). All 24 point towards the line.
3. Reflow on the hot plate: preheat ≈ 150 °C for 60-90 s, then to ≈ 235-245 °C until the solder melts (the dies
   settle and self-align), max. 260 °C, ≈ 30-60 s above melting, then let it cool without touching. The JLC parts
   reflow again; surface tension keeps them in place - don't bump the board while hot.
   (Hot air from above is not recommended: it blows the 01005 parts away.)
4. Inspect every die under the microscope: flat, centred on both pads, bar towards the line.

## 3. Diode test (before the headers make the bias pins hard to reach)
RF centre pad (end of the line at J1) to the lab supply GND. Through a µA meter, apply the voltage to each bias pin
(J3/J4 odd pins, map in `README.md`; before the headers are fitted, use the bias via of that
diode):

| applied to the bias pin | good diode | flipped diode | open joint |
|---|---|---|---|
| +3 V (forward, through 10 kΩ) | ≈ 0.18 mA | < 1 µA | < 1 µA |
| −3 V (reverse) | < 1 µA | ≈ 0.18 mA | < 1 µA |

A short (≈ 0.3 mA at both polarities) means a solder bridge.

## 4. Headers J3, J4
Insert from the top (the side with the diodes), solder from the bottom with the iron (≈ 330 °C). Odd pins = bias of
one diode each, even pins = GND (labels on the bottom silkscreen).

## 5. 2.4 mm jacks J1 (IN, left) and J2 (OUT, right)
Slide the Cinch 147-0701-251 onto the board edge so its centre pin lies flat and centred on the 0.6 mm centre pad.
Solder the 4 GND legs in the through holes and the 2 top GND pads (iron ≈ 350 °C, the GND mass is large), then the
centre pin with very little solder (no fillet up the pin). Keep the iron away from the diode section.

## 6. Final check
- Repeat the diode test through the headers.
- RF: VNA S11/S21 or TDR from J1 to J2 (expected: about 50 Ω along the line, see `README.md`).
- Bias: EVAL-AD5370 outputs to the odd header pins, its GND to the even pins; bias 0 … −10 V, never above +0.5 V.
