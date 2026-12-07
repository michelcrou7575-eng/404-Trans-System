# Interrupt package - C9 stop + C4 length on the interrupt card (2026-12-07)

**Goal**
- **C9:** the C9 rollers stop exactly *time* after the packet edge (B9.7), not up to
  2 scans later. Scatter about **±1 mS** instead of ±25 mS.
- **C4:** the C4 packet length is read at the exact B6.7 edges, not up to 1 scan late.
  Error about **±0.5 mm** instead of ±13 mm, so packets land in the right 15 mm length class.

**The machine keeps running exactly as now until you switch it on** (DB40 `Enable_...` = 0).

**Allocation changed 2026-12-07 (your symbol table): C4 = I16.0, C9 = I16.3. Wiring list and steps: `REWIRING_JOB_2026-12-07.md`.**

## 1. Wiring (electrician) - nothing removed, only 2 parallel wires

| New input | Signal | From | Card |
|---|---|---|---|
| **I 16.3** (channel 3) | **B9.7** C9 packet edge light barrier | same sensor output that goes to I 9.7 | RACK 0 SLOT 8, **6ES7 321-7BH01** DI16 Interrupt |
| **I 16.0** (channel 0) | **B6.7** C4 infeed light barrier | same sensor output that goes to I 6.7 | same card |

- I 9.7 and I 6.7 stay connected; all existing logic keeps using them.
- A 24 V PNP sensor output can drive 2 PLC inputs. Check both LEDs follow the sensor.
- The interrupt card has its own 24 V supply terminals (L+ / M), the same as the other DI cards.

## 2. Symbol table (add)

| Symbol | Address | Comment |
|---|---|---|
| `INTERRUPT DB` | DB 40 | Interrupt card data - C9 stop + C4 length |
| `PROCESS INTERRUPT` | OB 40 | Process interrupt card I16/I17 |
| `STOP DELAY` | OB 20 | Time-delay interrupt - C9 rollers stop |
| `E 16.3` | I 16.3 | INTERRUPT - B 9.7 (your table) |
| `E 16.0` | I 16.0 | INTERRUPT - B 6.7 (your table) |

Optional: `SRT_DINT` SFC 32, `DIS_AIRT` SFC 41, `EN_AIRT` SFC 42.

The blocks call SFC 32 / 41 / 42 **by number**. If the compiler does not find them, copy them
into the Blocks folder: Libraries > Standard Library > System Function Blocks.

## 3. Load order - each step is safe on its own

0. **IB16 freed (before the HW Config change):** all I16.x go to I1.0...1.5 (see
   `REWIRING_JOB_2026-12-07.md`), with **FC300 LIGHT CURTAIN - SAFETY v0.2** at the same time.

1. **DB40** INTERRUPT DB v0.1 (Enable bits = 0).
2. **OB20** C9 STOP DELAY v0.1.
3. **OB40** PROCESS INTERRUPT v0.1.
4. **FC950** C9 v1.4. With Enable_C9 = 0 it behaves exactly as v1.3.
5. **FC932** C4 v0.15. With Enable_C4_Len = 0 it behaves exactly as v0.14.

OB40 and OB20 **must be in the CPU BEFORE step 6**. An enabled interrupt with no OB40 sends
the CPU to STOP.

6. **HW Config** (CPU must be in **STOP** to load module parameters: plan it at a break).
   Double-click RACK 0 SLOT 8 (DI16xDC24V, Interrupt), Parameters tab:
   - **Hardware interrupt: enabled.** Diagnostic interrupt: leave as it is.
   - **Input delay: 0.5 mS** (applies to the WHOLE card). OK because **all of IB16 is
     moved off this card** (FC300 v0.2). Only interrupt signals are on it (I16.0...16.7, your table). 3 mS
     would also work: it is a fixed delay, it cancels in the C4 length and is covered by the
     C9 offset.
   - **Trigger for hardware interrupt:** set per channel PAIR on this card.
     - **pair 0-1: rising AND falling** (I16.0 = B6.7, C4 length needs both edges).
     - **pair 2-3: rising AND falling** (I16.3 = B9.7; OB40 acts only when I16.3 reads 1).
     - all other pairs: none.
   - Save and compile, **download to the CPU (STOP)**, then RUN.

## 4. Switch on and commission (VAT on DB40)

| DB40 | Meaning |
|---|---|
| DBX0.0 `Enable_C9` | 1 = C9 stop by interrupt |
| DBX0.1 `Enable_C4_Len` | 1 = C4 length by interrupt |
| DBW2 `C9_Offset_ms` | Added to the C9 class time. **25** = same average stop as before (the old method was on average 1 scan late). Lower it to 0 later and retune with the NS12 arrows if you prefer the real time |
| DBW8 `C9_Edge_Count` | +1 per B9.7 edge (wire OK) |
| DBW10 `C9_Stop_Count` | +1 per stop done by OB20 |
| DBW12 `C4_Edge_Count` | +2 per packet (front + tail) |
| DBW14 `C9_Delay_ms` | Last delay used |
| DBW16 `SRT_DINT_Ret` | 0 = OK (other = SFC32 error code) |

**Test:**
1. **Wires:** with Enable = 0, pass a packet. DBW8 and DBW12 stay 0, because OB40 only counts
   when enabled. Instead, watch the I16.0 / I16.3 LEDs; they must follow B9.7 / B6.7.
2. **C4:** Enable_C4_Len = 1. DBW12 goes +2 per packet. "HOUSE_KEEPING DB".C4_Packet_Length_mm
   should be close to the old values but steadier: compare 10 identical packets.
3. **C9:** NS12 in control (Tst ON). Set Enable_C9 = 1. Per packet: DBW8 +1, DBW10 +1, DBW16 = 0.
   Mark the packet stop position on 10 packets; the spread should be clearly smaller. Then adjust
   with the NS12 C9 arrows or DBW2.
4. **Back to the old behaviour at any time:** Enable bits = 0. No download needed.

## 5. How it works
- **OB40** runs within ~1 mS of an enabled edge on the card. It reads the card inputs directly
  (PIB 16) to see which channel fired and which way.
  - **I16.3 rising**, C9 waiting (step 10N5 done, not stopped, NS12 in control): starts
    **OB20** with SFC32, delay = C9 class time + offset (1 mS resolution). Sets `C9_Armed`.
  - **I16.0 edge:** stores PIW 330 (C4 encoder) in DB40 (front or tail).
- **OB20:** sets steps 10N6 / 10N7 (M51.5 / M51.6), switches K47.5 OFF in the image and writes
  **PQB 47 directly** to the output card (rack 1 slot 7), so the drive gets the stop at once.
- **FC950 v1.4:** Timer 62 (NS12 time) does not stop C9 while OB20 is pending (`C9_Armed`). It
  stays the backup when no interrupt came. The K47.5 network is wrapped in SFC41 / SFC42, so
  OB20 can never land between reading M51.6 and writing K47.5.
- **FC932 v0.16:** at the B6.7 front / tail, it uses the OB40 counts (each used once). Without
  them it reads PIW 330 as before.
- The other bits of output byte 47 (pusher 2 ...) go out in the same direct write with their
  current image values. They would go out at the end of the scan anyway.
- The LAUER mode (M140.3 = 0) is unchanged: Timer 50, no interrupt stop.

## 6. Later on the same card (prepared, not coded)

**Plan (decided 2026-12-07):** phase 1 = C9 + C4 (this package). C10 width only when the blanking (DB31 / FC1208) goes live.


| Input | Signal | Use |
|---|---|---|
| I 16.1 | B7.4 | C7 flipper stop (timed stop -> OB35 scheduler) |
| I 16.2 | B8.2 | C8 turntable belt positioning (timed stop -> OB35 scheduler) |
| I 16.4 / 16.5 | B10.5 / B10.6 | C10 width during the transfer (FC1210, NS12 + blanking) - **with the blanking** |
| **I 17.0** | **B10.4** | **next phase:** C10 collating stop (step 11N4, B10.4 falling -> C10 belt A48.0 off at once) + exact width at B10.4 (`Packet_Width_Frac_C10`, decides "C10 full"; today read with ACT_CNTV4, up to ~100 mS old; FM350 ch4 is NOT in the direct area -> use the C10 encoder ch5 **PIW 334** latched by OB40 at both B10.4 edges, width = difference) |
| I 16.6 / 16.7 | P11.5 / P13.1 | loader lift SLOW proxes: purpose = the lift is surely at SLOW speed before it reaches the stop prox P11.4 / P13.2 (never again fast onto the stop). Plan: OB40 on the falling edge (NOT prox = reached), lift moving up to that level -> step 16N4 (M75.3) set + fast A50.2 OFF / slow A50.3 ON written directly (PQB 50); FC974 fast / slow networks between SFC41 / SFC42. + alarm "LOADER FAST AT STOP PROX" (no wire needed) |
| I 17.1...17.7 | | free |

## 7. Still needed from you
The **C9 drive deceleration time** and **stop mode**. After this package the drive's own stop
is the biggest remaining scatter.
