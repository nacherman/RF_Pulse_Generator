# Open questions

## Research (in progress / to do)
1. **HV output stage (2-10 V, fast, cheap)**: modulator driver vs discrete pHEMT/GaN/SiGe switch vs SRD drive. Research agent running.
2. NB7L86A real edge time (datasheet download failed).
3. Is supply-voltage amplitude control clean on the chosen HV stage (edge speed vs supply)?
4. Sharpener design: SRD vs NLTL vs both; beam-lead varactor/SRD sources and prices; how to sharpen both edges.
5. LMX2572 phase-step linearity/drift (only needed for >1.2 GHz width control).
6. JLCPCB RO4350B 2-layer quote; 2.92 mm connector footprint on 0.51 mm RO4350B.

## Decisions for the user
1. ~~Rep rate >1.2 GHz?~~ Decided: target about 1 GHz, more is a bonus. LMX2572 pair dropped from phase 1.
2. Separate swappable sharpener board (recommended) vs everything on one board?
3. Accept edges about 15-30 ps in phase 1, with sub-10 ps as phase 2 (sharpener board iterations)?
