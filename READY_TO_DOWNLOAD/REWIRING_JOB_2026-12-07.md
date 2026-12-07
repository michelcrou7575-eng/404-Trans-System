# REWIRING - two jobs (2026-12-07, symbol table of 2026-12-07)

Interrupt card = RACK 0 SLOT 8, **6ES7 321-7BH01** DI16 Interrupt (I16.0...I17.7).
DI32 for byte I1 = RACK 0 SLOT 4 (40-pin connector: 2nd byte = terminals 12...19).

---

# JOB 1 - FREE IB16 (short production stop, ~15 min) - do this FIRST

**5 wires moved + FC300 v0.2. No HW Config change, no CPU STOP.**

| # | Signal | FROM | TO | Slot 4 terminal |
|---|---|---|---|---|
| 1 | PB lower floor - elevator | I 16.0 | **I 1.0** | 12 |
| 2 | PB upper catwalk - conveyor 1 | I 16.1 | **I 1.1** | 13 |
| 3 | PB catwalk - slat out / C4 | I 16.4 | **I 1.2** | 14 |
| 4 | Light curtain 1 - catwalk C3 slat in | I 16.2 | **I 1.3** | 15 |
| 5 | Light curtain 2 - catwalk C3 out / C4 | I 16.6 | **I 1.5** | 17 |

I 1.4 (feeder curtain) does not move. I 1.6 / I 1.7 stay free.

| Step | Who | What |
|---|---|---|
| 0 | Before | Compile **FC300 LIGHT CURTAIN - SAFETY v0.2** (reads I1.0...1.5); do not download yet |
| 1 | Operator | Production stop, line idle (C1-C4 stopped) |
| 2 | Electrician | Move wires 1-5 |
| 3 | PLC | **Download FC300 v0.2** (CPU stays in RUN) |
| 4 | Test | LEDs I1.0...1.3 / I1.5 follow; **no LED on I16.x**; cross each catwalk curtain: C1-C4 freeze and resume with the catwalk / floor buttons as before |
| 5 | Operator | Production restart |

Between steps 2 and 3 the old FC300 still reads I16.x: the curtains look "crossed", so C1-C4
stay frozen. That is safe; it ends with the download.

---

# JOB 2 - INTERRUPTS (later, one stop with CPU STOP for HW Config)

## A. Wiring: 9 parallel wires (each sensor KEEPS its present input)

| # | Sensor | Stays on | **+ parallel to** | Used by the PLC |
|---|---|---|---|---|
| 6 | **B6.7** C4 infeed | I 6.7 (slot 5, t. 29) | **I 16.0** | **now:** C4 length (both edges) |
| 7 | B7.4 C7 / flipper infeed | I 7.4 | **I 16.1** | later |
| 8 | B8.2 C8 / turntable infeed | I 8.2 | **I 16.2** | later |
| 9 | **B9.7** C9 edge | I 9.7 (slot 6, t. 19) | **I 16.3** | **now:** C9 stop (rising edge) |
| 10 | B10.5 C10 full | I 10.5 | **I 16.4** | later (width during transfer, with the blanking) |
| 11 | B10.6 C10 exit | I 10.6 | **I 16.5** | later (width during transfer, with the blanking) |
| 14 | **B10.4** C10 infeed | I 10.4 | **I 17.0** | next phase: C10 collating stop + exact width at B10.4 (C10 full decision) |
| 12 | P11.5 loader lift 1L slow (NOT) | I 11.5 | **I 16.6** | later |
| 13 | P13.1 loader lift 2L slow (NOT) | I 13.1 | **I 16.7** | later |

- Terminal numbers on the interrupt card: see the label inside its front door.
- A 24 V PNP sensor drives 2 inputs without problem. Same 0 V (M) as the cards.
- Label the new wires "INT".

## B. Before the stop (production running, no effect)
1. **Symbol table:** E 16.4 comment = "INTERRUPT - B 10.5 CONVEYOR 10 - FULL SENS", E 17.0 comment =
   "INTERRUPT - B 10.4 CONVEYOR 10 - INFEED SENS". **And put these back:** They are missing in the table of 2026-12-07; the new blocks need them:

| Symbol | Address |
|---|---|
| INTERRUPT DB | DB 40 |
| PROCESS INTERRUPT | OB 40 |
| STOP DELAY | OB 20 |
| DIS_AIRT | SFC 41 |
| EN_AIRT | SFC 42 |
| SRT_DINT | SFC 32 (optional) |

2. **Compile:** DB40, OB20, OB40, FC950 v1.4, FC932 v0.15. If SFC 32 / 41 / 42 are not found,
   copy them from Standard Library > System Function Blocks.
3. **Load online, one by one:** DB40 -> OB20 -> OB40 -> FC950 -> FC932. While the DB40 Enable
   bits are 0, the machine runs as before.
4. **Prepare HW Config (do not download yet):** slot 8, Inputs tab:
   - hardware interrupt ON;
   - input delay 0.5 mS;
   - **pair 0-1: rising + falling** (I16.0 B6.7 needs both edges);
   - **pair 2-3: rising + falling** (I16.3 B9.7; OB40 uses only rising; B8.2 later needs falling);
   - **pair 4-5: rising + falling** (I16.4 B10.5 / I16.5 B10.6, width);
   - **pair 6-7: falling** (I16.6 P11.5 / I16.7 P13.1: NOT proxes, falling = slow prox reached);
   - **pair 8-9: rising + falling** (I17.0 B10.4: width needs both edges, C10 stop = falling);
   - pairs 10-11 ... 14-15: none.
   Pairs whose code does not exist yet only start OB40, which ignores them (harmless).

   Save and compile.

## C. During the stop

| Step | Who | What |
|---|---|---|
| 1 | Operator | Line empty, **CPU STOP** |
| 2 | Electrician | Wires 6-14 (parallel) |
| 3 | PLC | Download **HW Config** (OB40 / OB20 must already be in the CPU) |
| 4 | PLC | CPU **RUN** |

## D. Tests
- A hand at each of the 9 sensors: **both LEDs** light (present input + I16.x / I17.0).
- CPU stays in RUN. No OB85 / OB40 error in the diagnostic buffer.

## E. Switch on (production, VAT on DB40)
1. **C4:** `DBX0.1 = 1`. DBW12 goes +2 per packet; check the lengths on 10 identical packets.
2. **C9:** NS12 in control, then `DBX0.0 = 1`.
   - Per packet: DBW8 +1, DBW10 +1, DBW16 = 0.
   - **DBD18 must read 16#00000008** after a C9 edge (bit 3 = channel 3). Tell me if it shows another value.
   - Mark 10 stop positions; adjust with the NS12 C9 arrows or DBW2 (offset, 25 mS).
3. **Back to the old behaviour at any time:** Enable bits = 0 (no download).

**Details:** `INTERRUPT_PACKAGE_2026-12-07.md`.
