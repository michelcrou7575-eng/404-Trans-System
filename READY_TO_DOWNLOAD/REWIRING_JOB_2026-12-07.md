# REWIRING JOB - interrupt card (one job, one stop) - 2026-12-07

**4 wires.** 2 are moved, 2 are added in parallel. Nothing else changes.

## A. Wiring list (electrician)

| # | Signal | Sensor | FROM (today) | TO | Action |
|---|---|---|---|---|---|
| 1 | Catwalk light curtain 1 (slat in) | curtain | **I 16.2** (rack 0, slot 8, interrupt card) | **I 1.5** (rack 0, slot 4, DI32) | **MOVE** |
| 2 | Catwalk light curtain 2 (slat out / C4) | curtain | **I 16.6** (rack 0, slot 8) | **I 1.6** (rack 0, slot 4) | **MOVE** |
| 3 | C9 packet edge | **B9.7** | stays on **I 9.7** (rack 0, slot 6) | **+ I 17.0** (rack 0, slot 8) | **ADD** parallel wire |
| 4 | C4 infeed | **B6.7** | stays on **I 6.7** (rack 0, slot 5) | **+ I 17.1** (rack 0, slot 8) | **ADD** parallel wire |

**Terminals**
- **DI32 6ES7 321-1BL00/1BL80**, 40-pin front connector: byte n.0...n.7 on terminals
  2-9 / 12-19 / 22-29 / 32-39 (1st / 2nd / 3rd / 4th byte of the card).
  - **I 1.5 = slot 4, terminal 17**; **I 1.6 = slot 4, terminal 18**.
  - I 9.7 = slot 6, terminal 19; I 6.7 = slot 5, terminal 29.
- **DI16 interrupt card 6ES7 321-7BH01** (slot 8): I16.2 / I16.6 out, I17.0 / I17.1 in.
  Take the terminal numbers from the **label inside the front door** of the card.

**Rules**
- **Wires 3 and 4 are an addition:** the sensor wire stays on I9.7 / I6.7. A second wire goes
  from the same sensor output (or the same terminal) to I17.0 / I17.1. A 24 V PNP sensor
  drives 2 inputs without problem.
- **0 V:** each card's M (0 V) must be the same 24 V supply as the sensors (normally already
  so in the cabinet).
- **Label** the new wires: "B9.7 INT" and "B6.7 INT".

## B. Before the stop (production running, no effect on the machine)

1. **Symbol table:**

| Symbol | Address | Comment |
|---|---|---|
| E 1.5 | I 1.5 | SENS CURTAIN CATWAY SLAT IN |
| E 1.6 | I 1.6 | SENS CURTAIN CATWAY SLAT OUT / COLLATOR CONV 4 |
| E 16.2 / E 16.6 | I 16.2 / I 16.6 | FREE |
| B 9.7 INT | I 17.0 | B9.7 parallel - interrupt C9 |
| B 6.7 INT | I 17.1 | B6.7 parallel - interrupt C4 |
| INTERRUPT DB | DB 40 | |
| PROCESS INTERRUPT | OB 40 | |
| C9 STOP DELAY | OB 20 | |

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
| 2 | Electrician | Wires 1 and 2 **moved** (I16.2 -> I1.5, I16.6 -> I1.6) |
| 3 | Electrician | Wires 3 and 4 **added** (B9.7 -> I17.0, B6.7 -> I17.1) |
| 4 | PLC | **Download HW Config** (CPU in STOP) |
| 5 | PLC | **Download FC300 LIGHT CURTAIN - SAFETY v0.2** (reads I1.5 / I1.6) |
| 6 | PLC | CPU to **RUN** |

**Steps 2 and 5 belong together:** if only one is done, the PLC sees the curtains wrong
(C1-C4 frozen or the curtain ignored).

## D. Tests right after the stop

| # | Test | Expected |
|---|---|---|
| 1 | Cross catwalk curtain 1, then curtain 2 | LEDs **I1.5 / I1.6** follow. C1-C4 freeze and resume as before (FC300) |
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
