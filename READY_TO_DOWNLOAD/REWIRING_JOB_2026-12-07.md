# JOB 1 - FREE IB16 (short production stop, ~15 min) - do this FIRST

Only wires 1-5 below + **FC300 v0.2**. **No HW Config change, no CPU STOP needed.**

| Step | Who | What |
|---|---|---|
| 0 | Before | Symbol table already done (`L508_Symboles_2026-12-07.ASC`). Compile **FC300 LIGHT CURTAIN - SAFETY v0.2** (do not download yet) |
| 1 | Operator | Production stop, line idle (C1-C4 stopped) |
| 2 | Electrician | Move wires 1-5: I16.0 -> I1.0, I16.1 -> I1.1, I16.4 -> I1.2, I16.2 -> I1.3, I16.6 -> I1.5 |
| 3 | PLC | **Download FC300 v0.2** (CPU can stay in RUN) |
| 4 | Test | LEDs I1.0...1.3 / I1.5 follow the buttons / curtains; **no LED on I16.x**; cross each catwalk curtain: C1-C4 freeze, resume with the catwalk / floor buttons as before |
| 5 | Operator | Production restart |

Between steps 2 and 3, FC300 v0.1 still reads I16.x: the curtains look "crossed", so C1-C4 stay
frozen. That is safe; it ends with the download in step 3.

---

# JOB 2 - INTERRUPTS (later, needs a CPU STOP for HW Config)

Wires 6 and 7 + DB40 / OB20 / OB40 / FC950 / FC932 + HW Config (sections B to E below).
Wires 1-5 are already done in Job 1.

---

# REWIRING JOB - interrupt card (one job, one stop) - 2026-12-07

**7 wires.** The interrupt card's byte IB16 is **freed completely** (5 wires moved to
byte I1 of the DI32 in slot 4), and 2 wires are added in parallel on I17.0 / I17.1.
Same allocation as the new symbol table `L508_Symboles_2026-12-07.ASC`.

## A. Wiring list (electrician)

| # | Signal | FROM (today) | TO | Slot 4 terminal | Action |
|---|---|---|---|---|---|
| 1 | PB lower floor - elevator | **I 16.0** (slot 8) | **I 1.0** | 12 | **MOVE** |
| 2 | PB upper catwalk - conveyor 1 | **I 16.1** (slot 8) | **I 1.1** | 13 | **MOVE** |
| 3 | PB catwalk - slat out / C4 | **I 16.4** (slot 8) | **I 1.2** | 14 | **MOVE** |
| 4 | Light curtain 1 - catwalk C3 slat in | **I 16.2** (slot 8) | **I 1.3** | 15 | **MOVE** |
| 5 | Light curtain 2 - catwalk C3 out / C4 | **I 16.6** (slot 8) | **I 1.5** | 17 | **MOVE** |
| 6 | **B9.7** C9 packet edge | stays on **I 9.7** (slot 6, t. 19) | **+ I 17.0** (slot 8) | - | **ADD** parallel wire |
| 7 | **B6.7** C4 infeed | stays on **I 6.7** (slot 5, t. 29) | **+ I 17.1** (slot 8) | - | **ADD** parallel wire |

I 1.4 (feeder light curtain) stays where it is. I 1.6 / I 1.7 stay free.

**Terminals**
- **DI32 6ES7 321-1BL00/1BL80**, 40-pin front connector: byte n.0...n.7 on terminals
  2-9 / 12-19 / 22-29 / 32-39 (1st / 2nd / 3rd / 4th byte of the card).
  - I 1.0...1.5 = slot 4, terminals 12...17 (2nd byte of the card).
  - I 9.7 = slot 6, terminal 19; I 6.7 = slot 5, terminal 29.
- **DI16 interrupt card 6ES7 321-7BH01** (slot 8): ALL of I16.x out, I17.0 / I17.1 in.
  Take the terminal numbers from the **label inside the front door** of the card.

**Rules**
- **Wires 3 and 4 are an addition:** the sensor wire stays on I9.7 / I6.7. A second wire goes
  from the same sensor output (or the same terminal) to I17.0 / I17.1. A 24 V PNP sensor
  drives 2 inputs without problem.
- **0 V:** each card's M (0 V) must be the same 24 V supply as the sensors (normally already
  so in the cabinet).
- **Label** the new wires: "B9.7 INT" and "B6.7 INT".

## B. Before the stop (production running, no effect on the machine)

1. **Symbol table:** already done in `L508_Symboles_2026-12-07.ASC`: I1.0...1.5, I16.x
   "INTERRUPT", DB40 INTERRUPT DB, OB40 PROCESS INTERRUPT, OB20 STOP DELAY, SFC41 / SFC42.
   - Optional: SFC 32 = SRT_DINT; I17.0 comment "B9.7 PARALLEL"; I17.1 comment "B6.7 PARALLEL".

2. **Compile** all the sources below (if SFC 32 / 41 / 42 are not found: copy them from
   Standard Library > System Function Blocks).
3. **Load online (one by one, any time):**
   - DB40 INTERRUPT DB v0.1
   - OB20 C9 STOP DELAY v0.1
   - OB40 PROCESS INTERRUPT v0.1
   - FC950 C9 v1.4
   - FC932 C4 v0.15

   With the DB40 Enable bits = 0 the machine runs exactly as before.
4. **Prepare HW Config, do not download yet:** rack 0, slot 8, Inputs tab:
   - hardware interrupt **ON**;
   - input delay **0.5 mS**;
   - pair **8-9 rising + falling**, all others none.

   Save and compile.

## C. During the stop (one window)

| Step | Who | What |
|---|---|---|
| 1 | Operator | Line empty, **CPU to STOP**, power to the cabinet as your site rules require |
| 2 | Electrician | Wires 1-5 **moved** (all of I16.x -> I1.0...1.5) |
| 3 | Electrician | Wires 6 and 7 **added** (B9.7 -> I17.0, B6.7 -> I17.1) |
| 4 | PLC | **Download HW Config** (CPU in STOP) |
| 5 | PLC | **Download FC300 LIGHT CURTAIN - SAFETY v0.2** (reads I1.0...1.5) |
| 6 | PLC | CPU to **RUN** |

**Steps 2 and 5 belong together:** if only one is done, the PLC reads the catwalk buttons
and curtains in the wrong place (C1-C4 frozen, or a curtain / button ignored).

## D. Tests right after the stop

| # | Test | Expected |
|---|---|---|
| 1 | Cross catwalk curtain 1, then curtain 2 | LEDs **I1.3 / I1.5** follow. C1-C4 freeze, then resume with the catwalk / floor buttons **I1.0 / I1.1 / I1.2** exactly as before (FC300) |
| 1b | Interrupt card | **No LED lit on I16.x** (byte empty) |
| 2 | Pass a packet / hand at B9.7 | LEDs **I9.7 AND I17.0** both light |
| 3 | Pass a packet / hand at B6.7 | LEDs **I6.7 AND I17.1** both light |
| 4 | CPU stays in RUN, no OB40 / OB85 entry in the diagnostic buffer | |

## E. Switch on (production, VAT on DB40)

1. **C4 length:** `DB40.DBX0.1 = 1`.
   - DBW12 goes +2 per packet.
   - `HOUSE_KEEPING DB.C4_Packet_Length_mm` is steadier: compare 10 identical packets.
2. **C9 stop:** NS12 in control (Tst ON), then `DB40.DBX0.0 = 1`.
   - Per packet: DBW8 +1, DBW10 +1, DBW16 = 0.
   - Mark 10 stop positions; adjust with the NS12 C9 arrows or `DB40.DBW2` (offset, default 25 mS).
3. **Back to the old behaviour at any time:** Enable bits = 0 (no download).

**Details:** `INTERRUPT_PACKAGE_2026-12-07.md`. Still wanted: C9 drive deceleration time and stop mode.
