# Reality check: what is actually doable

> **UPDATE 2026-11-30: superseded by the simulated numbers in `06_system_design.md` §5.** Short version: realistic edges about
> 13-20 ps (best buyable flip-chip varactor MAVR-011020), output about 1-8 V, min width about 15-25 ps, sub-ps width
> resolution. Sub-10 ps is not reached with buyable parts in simulation. The biggest cost driver is varactor count.

Status 2026-11-30. One open research item: the cheapest 2-10 V fast output stage (agent still running).

## RELIABLE: proven parts, normal engineering, high confidence
| Feature | Expected performance | Basis |
|---|---|---|
| Internal rep rate, single shot to about 1.2 GHz | yes | MCU timer / Si5351 / LMX2572 + SY89296U delay (max >1.5 GHz) |
| Trigger mode | latency about 4 ns, timing jitter about 0.3-1 ps rms, width jitter about 1 ps rms | ADCMP58x + SY89296U datasheets (estimate) |
| Adjustable width at logic level | min about 30-60 ps (depends on gate edges), up to ns+ | ECL/CML gate + delay IC |
| Width resolution | 10 ps digital steps; **sub-ps** with FTUNE + 16-bit DAC + calibration LUT | SY89296U: ±10 ps INL, <1 ps rms → calibration is mandatory |
| 0-100 % duty | AND mode 0-50 %, OR mode 50-100 % (NB7L86A / HMC722 are configurable) | datasheets |
| Logic-level output | about 0.4-1.1 V, about 20-30 ps edges | gate datasheets |

## REALISTIC WITH EFFORT: should work, needs careful design/iteration
| Feature | Expected | Risk |
|---|---|---|
| 2-10 V adjustable amplitude | likely via a switching stage whose swing follows a DAC-controlled supply | the HV driver part is not yet chosen (research pending); rep rate at 10 V will be lower than at logic level |
| Edges about 15-30 ps at volts | SRD (MMDB30, 30 ps Tt) or a short PCB NLTL after the HV driver | layout, ringing, one-edge-only |
| Rep rate 1.2-4 GHz | 2× LMX2572 phase-synced, width via phase | phase linearity/drift unverified; HV stage probably can't follow at full amplitude |

## RESEARCH-GRADE: possible, but not guaranteed
| Feature | Why uncertain |
|---|---|
| **Sub-10 ps edges on a PCB** | Only one published PCB result (10.8 ps FWHM, 5-6 V, 10 MHz), measured on a 12 GHz scope → unverified. Needs beam-lead/bare-die varactors or SRDs, several volts, Rogers board, 2.92 mm connectors, EM simulation. Expect several board iterations. |
| Sub-10 ps on BOTH edges | needs two opposite-polarity sharpeners (ringing/misalignment problems reported) or the split-delay-subtract trick (then width is fixed by a stub, not adjustable) |
| Sub-10 ps at GHz rep rate AND 10 V | thermal/power limits of the sharpener; no published example found |

## NOT DOABLE in this budget (these are all the "one expensive part does everything" routes, which we are NOT taking)
- Sub-10 ps edges straight out of one logic IC (no active part; HMC843/844 obsolete). Irrelevant to our plan,
  because the sharpener stage makes the edges.
- Optical approaches (fs laser, mode-locked laser + UTC photodiode, PCSS): EUR 5k+.
- Commercial NLTL edge-compressor modules (MACOM/PSPL, about 4-9 ps): no public price, expected k-EUR each `[UV]`.
- Custom SiGe die.

## Plan (user's modular approach)
Three separate cheap stages, each doing ONE job: (1) timing chain, (2) voltage stage, (3) sharpener.
Stages 1 and 2 are standard engineering. Stage 3 at sub-10 ps is the part that needs design work and board
iterations (EM simulation first). That is a development risk, not a "not possible".

## Honest summary
- **A cheap (about EUR 150-300), reliable generator** with ns-to-30 ps adjustable width, trigger mode, single shot
  to about 1 GHz, and adjustable amplitude: **doable.**
- **Sub-10 ps edges** at 2-10 V: **a research project inside the project.** It's worth attempting as a separate
  sharpener board (cheap to iterate: a small 2-layer Rogers board), so the main board works either way.
