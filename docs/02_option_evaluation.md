# Option-by-option evaluation (brain dump list + original IDEAs)

Verdicts: **CORE** = in the recommended design | **CAND** = candidate, still being evaluated |
**NICHE** = only for an optional side mode | **NO** = rejected (reason given).
**CORRECTION** marks places where the original brain dump was wrong.
Sources are in `research/*.md`.

## A. Techniques 2.1-2.32

| # | Option | Reality (researched) | Verdict |
|---|---|---|---|
| 2.1 | Step recovery diode | Real parts in 2026: MACOM MMDB30-0805 (Tt 30 ps, about EUR 45, 10-week lead time), MMDB30/35/45 beam lead (quote only), MSD700 (60 ps), MA44769 (150 ps, too slow, out of stock until 02/2027). **CORRECTION: 1N3019 is a 9.1 V zener. MA4ST1120 doesn't exist (MA4ST is a MACOM varactor family).** Needs volts; sharpens one edge. | CAND (HV sharpener) |
| 2.2 | NLTL (varactor line) | Monolithic GaAs <1 ps at about 4 V (Rodwell 1994). PCB with discrete varactors + SRD: claimed 10.8 ps FWHM at 5-6 V, 10 MHz PRF (Rahman/Wu 2022, IEEE 9875354), but the thesis names a 12 GHz scope, so **doubtful**. Packaged varactors limit edges to about 20-30 ps (Bragg cutoff about 10 GHz); bare die / beam lead needed for better. Useless at 0.5-1 V, works at 2-10 V. | CAND (best shot at sub-10 ps; research risk) |
| 2.3 | Tunnel diode | Obsolete. Soviet new-old stock on eBay, or a $700 packaged detector (Pasternack). | NO |
| 2.4 | Avalanche transistor | kHz to low MHz only (record 25 MHz with interleaved stages, arXiv 1712.04819). | NICHE (optional HV low-rep mode) |
| 2.5 | Marx bank | kV pulsed power, Hz-kHz. | NO |
| 2.6 | Blumlein PFL | ns pulses, width fixed by line length. | NO |
| 2.7 | Shorted/open stub differentiator | Turns ONE fast edge into an impulse; width fixed by stub length; costs cents. | NICHE (fixed "impulse" output) / trick for both-edge sharpening |
| 2.8 | RC/CR differentiator | Lossy, slow. | NO |
| 2.9 | Limiting amplifier | ADI HMC866: 13 ps, 250-800 mV via VAC, about EUR 310; possible low-frequency cutoff `[UV]`. | NO (price) |
| 2.10 | Fast comparator | **Trigger input**: ADCMP580/582 (37 ps, about $10-34), ADCMP572/573 (35 ps, 100 ps minimum pulse width), HMC674 (15-24 ps, about EUR 99). Ramp+threshold width control: no (jitter). | CORE (trigger input) |
| 2.11 | CML/ECL gate (combiner) | **CORRECTION: this is the right combiner, not "MEH".** HMC722 AND 19/18 ps (about $140-230), HMC851 XOR about 15 ps (about $220-250), onsemi NB7L86A AND/OR/XOR about EUR 34 (edge time `[UV]`; the M version is 30 ps). Nothing active and affordable reaches 10 ps (HMC843/844 are obsolete). | CORE |
| 2.12 | Discrete pHEMT/HBT stage | Too slow as a logic gate (parasitics); maybe as the HV switch stage. | CAND (HV stage, pending) |
| 2.13 | FPGA SERDES | 30-100 ps edges, timing grid = bit period. | NO (edges) / NICHE (pattern / coarse timing) |
| 2.14 | DDS + DAC | 50-200 ps edges. | NO |
| 2.15 | PIN diode switch | Slow, low-frequency limit from carrier lifetime. | NO |
| 2.16 | GaN/SiC FET | Pending (HV switch stage research). | CAND |
| 2.17 | DSRD | kV class, low rep. | NO |
| 2.18 | SAS | Pulsed power. | NO |
| 2.19 | SOS | Pulsed power. | NO |
| 2.20 | PCSS / Auston switch | Needs a fs laser (k-EUR). | NO (budget) |
| 2.21 | Magnetic compression | ns, low rep. | NO |
| 2.22 | Spark gap | Slow, wears out. | NO |
| 2.23 | Mercury reed relay | Hz, toxic. | NO |
| 2.24 | BWO / PFN | Vacuum, ns-us. | NO |
| 2.25 | Mode-locked laser + photodiode | The ultimate route, but EUR 5-10k+. | NO (budget) |
| 2.26 | Electro-optic MZM | Needs a laser + driver; optical output. | NO |
| 2.27 | Kerr/soliton compressor | Optical only. | NO |
| 2.28 | DCF/grating compressor | Optical only. | NO |
| 2.29 | AOM/EOM pulse picker | Optical only. | NO |
| 2.30 | Bessel/Gaussian LPF | **CORRECTION: an LPF does NOT turn a step into an impulse. It only slows edges.** Useful only to tame ringing. | NO (as pulse former) |
| 2.31 | Schottky/SRD comb generator | Needs fixed-frequency sine drive; MACOM NLTL comb modules (MLPNC-7102) need 18-24 dBm. | NO |
| 2.32 | Varactor wave shaper | This is the NLTL (2.2). | see 2.2 |

## B. Brain-dump additions

| Option | Reality | Verdict |
|---|---|---|
| Passive Schottky diode AND | Diodes are fast (Keysight HSCH-9161: 0.035 pF, about 1.75 ps RC, $53). **But the output edge is no faster than the slower input.** The roughly 0.3-0.7 V turn-on threshold eats the logic swing, the AND is soft and temperature dependent, with no gain, no isolation, and reflections. No published picosecond example found. | NO |
| 180° hybrid / balun combiner | Linear, outputs s(t) − s(t−τ) = **bipolar doublet**, no duty control. | NO (for duty) |
| Vector modulator (ADL5390) | Real, 20 MHz-2.4 GHz, $26; only for a steady sine clock, needs I/Q DACs + calibration + limiter. Useless for trigger mode / single shot. **CORRECTION: LTC5594 is an I/Q DEMODULATOR, not a vector modulator.** | NO |
| ADF4351 | Correct: 35-4400 MHz, about $9-25. Output edge rate `[UV]`. LMX2572 (12.5 MHz-6.4 GHz, phase-adjustable via MASH_SEED + SYNC pin, $54) is the better choice for high rep. | CAND (high-rep source) |
| Varactor delay line | Plausible few-ps trim, nonlinear + temperature dependent, needs calibration. The SY89296U's built-in FTUNE pin (about 40 ps analog range) does the same job better. | NO (FTUNE replaces it) |

## C. Original IDEAs 1-10

| IDEA | Reality check | Verdict |
|---|---|---|
| 1 Bias-programmable diode AND/OR | Built on the rejected diode AND; a bias shift changes amplitude/offset, not a clean AND→OR morph. The ECL gate's built-in AND/OR mode does this properly. | NO |
| 2 Avalanche-driven SRD | Works, but avalanche limits rep to kHz-MHz. | NICHE (HV low-rep mode) |
| 3 Harmonic comb + 2-harmonic AND | **Physically wrong.** Two adjacent harmonics beat at the fundamental (sine-like). Short pulses need MANY harmonics in phase. | NO |
| 4 Varactor fine delay | Replaced by SY89296U FTUNE + DAC. | NO (superseded) |
| 5 Vector-mod + diode AND | Both parts rejected; replaced by 2× LMX2572 phase-synced (see architecture). | NO (superseded) |
| 6 SRD shunt edge sharpener | This is the **standard** SRD sharpener topology. One edge only, needs volts. | CAND |
| 7 TEC/oven stabilization | Valid for calibration stability; cheap version: heater + thermistor. | optional |
| 8 SiGe single-die integration | Tape-out costs tens of k-EUR. | NO (budget) |
| 9 Two-chip clock for rep + phase | Valid in a new form: 2× LMX2572 sharing a reference with SYNC, phase offset via MASH_SEED (my inference from the datasheet, not hardware-verified). | CAND (rep >1.2 GHz) |
| 10 Calibration LUT | Correct and necessary (width offset / gain / nonlinearity → LUT in the MCU). | CORE |

## D. Other claims in the brain dump

| Claim | Reality |
|---|---|
| "Si5345 max 1.028 GHz" | Correct for Rev D (100 Hz-1028 MHz); 90 fs rms jitter; about $41. |
| **"Si5345 0.15 ps phase step"** | **CORRECTION: not in the current Rev D datasheet or reference manual; the datasheet revision history literally says "Removed Output Skew Control section".** Remaining options: DCO frequency stepping (FINC/FDEC) per N divider to slide one output's phase (possible in principle, unverified), or a delay IC with analog FTUNE (SY89296U). A PLL clock can't serve trigger mode anyway (needs a continuous input). |
| Passive combiner, revisited | **Valid AFTER the sharpeners** as a linear subtractor of two sharp steps (Architecture B in 04_architecture.md). Rejected only as a combiner of unsharpened clocks. |
| ADCMP580 "100 ps minimum pulse" | Applies to the **trigger input** signal only; it does not limit the generated output width. |
| "Gate delay is common mode and cancels" | Partly true. The rise/fall delays of the gate and the two input paths differ, giving a fixed offset that calibration removes. |
| BOM "Si5345 $10, SRD $5, total a few hundred" | Wrong. Real: Si5345 about $41, a real SRD about EUR 45, fast gate EUR 34-230, 26.5-40 GHz connectors EUR 11-40 each. |
| Seed paper IEEE 9847662 | Pitcher, Baard, Nikolova, "Design and Performance Analysis of a Picosecond Pulse Generator", IEEE Trans. Instrum. Meas. 2022, doi:10.1109/TIM.2022.3195265. Monocycle UWB pulse, 0.5 to >5 GHz bandwidth, jitter analysis. **Not a sub-10 ps design**; useful for its jitter methodology. |
