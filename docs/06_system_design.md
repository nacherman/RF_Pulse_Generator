# Complete system design: thought through, with simulated numbers (2026-11-30)

Everything here is based on datasheets plus our own simulations (`results/`, `ems_results/`). `[UV]` = unverified.
Simulation caveat: the varactor-line simulator is a lumped circuit model (no line loss, no dispersion, no radiation).
Real hardware will be somewhat **worse** than these numbers. openEMS (3D field sim) is installed for the next step.

---------------------------------------------------------------------------------------------------
## 1. Block diagram (user's modular principle: pulse → voltage → sharpener)

```
 ┌──────────────────────── FR4 4-layer main board (cheap) ─────────────────────────────┐
 │                                                                                     │
 │  USB ─ MCU (RP2040/STM32G4) ── SPI/I2C ──┬─ Si5351A clock (internal rep rate)       │
 │                                          ├─ 16-bit DAC → SY89296U FTUNE (fine Δt)   │
 │                                          ├─ 4-ch DAC → tail currents (amplitude A/B)│
 │                                          └─ GPIO: mode, AND/OR, enable              │
 │                                                                                     │
 │  TRIG IN (SMA) → ADCMP580/582 comparator ─┐                                         │
 │  Si5351A ────────────────────────────────┴→ select → fanout ─┬→ fixed delay ──→ A   │
 │                                                              └→ SY89296U (Δt) ──→ B │
 │                                                                                     │
 │  A, B → predriver (small current switch, ~1 V swing, low Z)                         │
 │       → STAGE ② current switch (BFR106/BFQ19S, DC-coupled, I_tail from DAC)          │
 │         amplitude = I_tail × 50 Ω     (≈300 ps edges @10 V, ≈160 ps @2 V, simulated) │
 │                                                                                     │
 │  Power: 12 V adapter → DC-DC → LDOs; −16 V rail for stage ②; logic rails            │
 └───────────────┬───────────────────────────────┬─────────────────────────────────────┘
                 │ coax link A (U.FL/MMCX/SMA)     │ coax link B   (300 ps edges: FR4 + U.FL is fine)
 ┌───────────────▼───────────────────────────────▼───────── Rogers RO4350B 2-layer ────┐
 │  STAGE ③  NLTL A (varactor line)          NLTL B (mirror polarity)                 │
 │           ~13-16 ps edge (simulated)      ~13-16 ps edge                             │
 │                     └──── resistive combiner (3 R, 0201) ────┘                      │
 │                                     │                                               │
 │                           2.92 mm end-launch output (50 Ω)                          │
 └─────────────────────────────────────────────────────────────────────────────────────┘
```

**Output pulse:** width = Δt (A edge to B edge), edges = NLTL edge time, height = channel amplitude / 2 (combiner loss).

---------------------------------------------------------------------------------------------------
## 2. Stage by stage: what it does, which part, what the simulation/datasheet says

### Stage ① Timing (FR4)
| Function | Part | Why | Price |
|---|---|---|---|
| Internal rep rate | Si5351A (2.5 kHz-200 MHz) + MCU timer for <2.5 kHz / single shot; optional LMX2572 later for 200 MHz-1 GHz | cheapest; continuous clock | about EUR 2 (+50) |
| Trigger input | ADCMP580/582 | 37 ps, 180 ps delay, 200 fs rms jitter | about EUR 10-32 |
| Fine Δt (width) | SY89296U: 10 ps steps over 3.2-14.8 ns + FTUNE analog (~40 ps range) | sub-ps after calibration; <1 ps rms jitter; ±10 ps INL → **LUT calibration mandatory** | about EUR 14 |
| FTUNE DAC | 16-bit (e.g. DAC8551 class) | sets fine Δt | about EUR 5-8 `[UV]` |
| Fanout / select | small ECL/CML buffer/mux | | about EUR 5-34 |

Width range: min ≈ NLTL edge time (about 15-25 ps), max ≈ 11.6 ns from the delay chip (more with an MCU/FPGA coarse counter).
Note: the Si5345 "0.15 ps" feature does not exist in current silicon (see 02_option_evaluation.md).

### Stage ② Voltage stage (FR4): ngspice-simulated, real BFR106 model
Emitter-coupled current switch, DC-coupled (single shot works), **amplitude = DAC-set tail current × 50 Ω**.
| Case | Output swing | 10-90 % edge |
|---|---|---|
| 200 mA, 2× BFR106, 0.4 V drive (logic level directly) | 9.9 V | **1230-1380 ps** (too slow) |
| 200 mA, 2× BFR106, 1.0 V drive, 10 Ω source | 9.7 V | 490-580 ps |
| **200 mA, 2× BFR106, 1.0 V drive, 2 Ω source (predriver)** | **9.4 V** | **300-340 ps** |
| 100 mA, 1× BFR106, 1 V drive | 4.8 V | 310-330 ps |
| 40 mA, 1× BFR106, 1 V drive | 2.0 V | 160-180 ps |
Findings:
- **A predriver is required** (about 1 V swing, low source impedance). The logic can't drive it directly. Cost about EUR 1-3.
- **Power:** constant I_tail × V ≈ 2 W per channel at 10 V, which exceeds 2× BFR106 (0.7 W each). Use 3-4× BFQ19S (1 W, SOT-89)
  plus copper heat spreading, or **gate the tail current off between bursts**. More parallel devices → slower edges (684 ps for 4× BFR106).
  Realistic: 10 V full continuous at 1 GHz is marginal; 10 V at low duty / gated is fine.

### Stage ③ Varactor line (NLTL) on Rogers: simulated with REAL datasheet varactor data
Input 300 ps edge (from stage ②), 10 V:
| Varactor | Status | Line | Output edge |
|---|---|---|---|
| **MACOM MAVR-011020-14110P** GaAs flip-chip, 0.23 pF, VBR 22 V | **active**, about $3.06 @100 | 149 sections, ~96 mm | **15.4 ps** |
| MACOM MAVR-000120 (MA46H120) flip-chip, 1.1 pF | active, 0 stock until 12/2026 | 30 sections, 85 mm | 34.8 ps |
| Skyworks SMV1430-040LF SOD-882 | obsolete | 37 sections | 90 ps |
| Skyworks SMV2019-040LF SOD-882 | obsolete | 15 sections | 101 ps |
| Skyworks SMV1405-040LF SOD-882 | obsolete | 17 sections | 141 ps |

MAVR-011020 sensitivity:
| Condition | Output edge |
|---|---|
| 16 V drive | 12.6 ps |
| 10 V, if the real Rs is 6 Ω instead of the estimated 13 Ω | 12.9 ps |
| 10 V, sloppier mounting (0.2 nH instead of 0.08 nH) | 19.4 ps |
| 5 V (input 160 ps) | 22 ps |
| 2 V (input 160 ps) | 40 ps |
| 2-stage: MA46H120 line first (300→35 ps), then 20× MAVR-011020 (13 mm) | 15.7 ps |

**Key physics findings:**
1. **Diode package inductance decides everything.** SOD-882/SC-79 packages (0.45-0.7 nH) cannot go below about 60-140 ps. Only flip-chip parts reach the 10-20 ps range.
2. **Diode pitch must be about 0.3-0.7 mm** for 10-20 ps (only possible with flip-chip).
3. **Edge speed depends on amplitude.** 10-16 V → 13-16 ps, 5 V → 22 ps, 2 V → 40 ps. **Amplitude and edge are coupled.** Options:
   (a) accept slower edges at low amplitude, (b) run the NLTL at a fixed high amplitude and attenuate afterwards
   (needs a 40 GHz attenuator: ADRF5720 about EUR 115, or fixed 0201 pi-pads hand-selected), (c) 2-stage line.
4. **Overshoot 10-40 %**: needs a damping/termination design (in simulation) and limits the max amplitude to about VBR/1.3 ≈ 16 V.
5. **Sub-10 ps is NOT reached with buyable parts** in this model. 7-10 ps appears only with idealized diodes
   (0.1-0.2 pF, ≤0.1 nH, ≤2 Ω). Realistic target: **about 13-20 ps edges.**

### Combiner + output (Rogers)
- 3-resistor star (0201 thin-film), 6 dB loss → output pulse height = channel amplitude / 2.
- Channels at 16 V → **about 8 V output**; channels at 10 V → 5 V. 10 V output would need 20 V channels, which exceeds the varactor VBR (22 V) with overshoot. **Realistic output: about 1-8 V.**
- Amplitude matching A/B via the tail-current DACs (calibration). The slow return edges coincide and cancel.
- Output connector: 2.92 mm end launch (Amphenol SV 1521-60051, about EUR 25). 26.5 GHz SMA is not enough for 15 ps.

---------------------------------------------------------------------------------------------------
## 3. What goes on the Rogers board, and what stays on FR4
| Block | Highest frequency content | Board |
|---|---|---|
| MCU, DACs, power, Si5351, trigger comparator, delay chip, logic | ≤ few GHz (edges ≥ 30-100 ps, short traces) | **FR4 4-layer** (controlled-impedance 50 Ω traces) |
| Predriver + stage ② current switch | ~300 ps edges ≈ 1.2 GHz | **FR4** (keep the output trace short) |
| Link FR4 → Rogers | 300 ps edges | 2× short coax (U.FL/MMCX/SMA), **length matched** (Δt is calibrated anyway) |
| NLTL A/B + combiner + output connector | 13-20 ps edges ≈ 25-35 GHz | **Rogers RO4350B 2-layer**, GCPW, via fences, no solder mask on RF |

**The Rogers board is minimal: only the two varactor lines + combiner + output connector** (about 30 × 110 mm).
JLCPCB offers RO4350B 2-layer (0.51/0.76/1.52 mm); for 90 Ω high-Z lines with 0.65 mm sections, 0.51 mm or thinner is preferred. `[UV]` quote.
**Assembly caveat:** flip-chip varactors (MAVR-011020 is 0.8 × 0.4 mm) on a 0.65 mm pitch need precise placement. JLC 0201 assembly may work `[UV]`; otherwise hand placement under a microscope / reflow.

---------------------------------------------------------------------------------------------------
## 4. Cost: the honest picture
| Block | EUR |
|---|---|
| Stage ① timing (Si5351, ADCMP58x, SY89296U, DACs, buffer) | 40-90 |
| MCU + USB | 5-10 |
| Stage ② ×2 (predriver + 3-4 BFQ19S each) | 10-20 |
| Power (adapter, DC-DC, LDOs, −16 V) | 25-40 |
| FR4 4-layer board | 10-20 |
| Rogers 2-layer board | 30-80 `[UV]` |
| Connectors (2.92 mm out + SMA trig + 2 coax links) | 35-50 |
| **Stage ③ varactors** | **see below: the biggest cost driver** |
| Passives, enclosure | 30-40 |
| **Subtotal without varactors** | **≈ 185-350** |

**Varactor cost (the big one):**
- 1-stage MAVR-011020, about 150 per channel × 2 channels × about $3 = **about EUR 850**. Way over budget.
- 2-stage (MA46H120 ×30 + MAVR-011020 ×20 per channel) ≈ $180/channel ≈ **EUR 330** for both channels.
- Faster stage ② edge (e.g. 150 ps instead of 300 ps) roughly halves the diode count.
- **Cost-down research needed:** cheap Schottky diodes in tiny packages (TSLP/SOD-923, about EUR 0.1-0.3) as varactors. Not yet evaluated.

---------------------------------------------------------------------------------------------------
## 5. REALISTIC performance summary
| Spec | Wanted | Realistic (this design) | Confidence |
|---|---|---|---|
| Modes | internal + trigger | yes | high |
| Rep rate | up to ~1 GHz | single shot to 200 MHz easy (Si5351); to 1 GHz with LMX2572 + gated/cooled stage ② | high / medium |
| Width resolution | as fine as possible | sub-ps (FTUNE + 16-bit DAC + LUT calibration); jitter <1-2 ps rms | high |
| Min width | 1-10 ps | **about 15-25 ps** (= NLTL edge) | medium |
| Edges | sub-10 ps | **about 13-20 ps** at ≥10 V channel amplitude; slower at low amplitude | medium (simulated, lumped) |
| Amplitude | 2-10 V adjustable | **about 1-8 V** output (combiner halves it); edge gets slower at low amplitude | medium |
| Cost | as cheap as possible | about EUR 500-700 with a 2-stage line; under EUR 500 only with a cheaper varactor solution (open) | medium |

### What would get to sub-10 ps
- Better varactors (≤0.15 pF, ≤2-5 Ω, ≤0.05 nH): not found as buyable parts so far.
- A commercial GaAs MMIC NLTL / edge compressor (k-EUR, out of budget).
- Driving higher (16-20 V) with a VBR ≥30 V low-L varactor (not found).

---------------------------------------------------------------------------------------------------
## 6. Risks and next steps
1. **Cost-down of stage ③**: research cheap Schottky/varactor parts in tiny packages, and simulate them.
2. **Faster stage ②** (150 ps at 10 V) to shorten the line: try BFQ19S/BFP196/BFU590 models, cascode, better predriver.
3. **openEMS 3D simulation** of one NLTL section (flip-chip on RO4350B GCPW) → real L/C/parasitics → feed back into the circuit sim.
4. NLTL damping/termination against overshoot.
5. Get real MAVR-011020 Rs (ask MACOM, or measure).
6. JLCPCB quote for RO4350B + flip-chip assembly feasibility.
7. Then: schematic (KiCad 10 is installed).
