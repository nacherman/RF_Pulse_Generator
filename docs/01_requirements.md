# Requirements (confirmed by the user, 2026-11-30)

| # | Requirement | Value | Notes |
|---|---|---|---|
| R1 | Mode A: internal source | pulse train, rep rate adjustable from low Hz / single shot **up to about 1 GHz** | more is a bonus, not required (user, 2026-11-30) |
| R0 | Architecture principle | **modular chain of separate cheap stages**: (1) pulse generation/timing → (2) voltage/amplitude stage → (3) sharpening stage | user's explicit direction; no expensive all-in-one chips |
| R2 | Mode B: external trigger | trigger edge in, one pulse out, low jitter | |
| R3 | Width / duty | adjustable; sharpener + combiner; 0-50 % (AND) acceptable, 0-100 % (AND/OR or XOR) nice | |
| R4 | Edges | **sub-10 ps at the OUTPUT** | The timing chain itself may be slow (e.g. Si534x class, about 100 ps edges); the sharpener makes the fast edge |
| R5 | Amplitude | **digitally adjustable, about 2-10 V into 50 ohm** | |
| R6 | Control | MCU (SPI/I2C), all settings digital | |
| R7 | Output | 50 ohm coax | connector must match the bandwidth (sub-10 ps → 2.92 mm / 40 GHz) |
| R8 | Cost | **as cheap as possible**; EUR 500 is an absolute ceiling, not a target | |
| R9 | Verification | user has very fast scopes + EM/circuit simulation | metrology is not a planning concern |
| R10 | Time resolution | as fine as possible (width/delay steps) | |

## Physics constraints (non-negotiable)
1. **Minimum width ≈ 1-2× the edge time *before* sharpening.** A sharpener can make edges steeper, but cannot restore the
   amplitude of a pulse that was already a triangle. So the slow source sets the minimum *width*, and the sharpener
   sets the *edge* speed.
2. **Duty = width × rep rate.** A 10 ps pulse at 1 GHz is 1 % duty.
3. **Bandwidth ≈ 0.35 / rise time.** 10 ps needs about 35 GHz in everything after the sharpener (PCB, connector, cable,
   attenuator if any).
4. **Fine delay steps do not give fast edges**, and fast edges do not give fine steps. They are separate subsystems.
5. **SRD and NLTL sharpen one edge polarity, and need volts of drive.** Sharpening both edges needs two stages, or a
   "split + delay + subtract" trick.
6. **High amplitude (2-10 V into 50 ohm = 40-200 mA, up to 2 W peak) is the hardest part at ps speeds.**
