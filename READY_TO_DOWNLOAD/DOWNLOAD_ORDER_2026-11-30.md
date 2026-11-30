# Download order - 2026-11-30 (online, production running)

> **FC1300 v0.2 must NOT be used** (OB121 area length error DBW232). Use **v0.4** (v0.3 did not compile).

## In the PLC now (running OK since 2026-11-27) = rollback
DB1 v0.4, FC2 v0.2, FC932 v0.4, FC948 v0.1, FC1208 v1.1, FC1300 v0.1, FC970 v0.1, FC974 v0.1 (+ FC922 v0.1, FC955 v0.2, FC962 / FC982 v0.1).
FC970 / FC974 do not change.

## To load
| # | File | From -> To | What changes in production |
|---|---|---|---|
| A | `DB0001 - DB UTILITY v0.5 (C4 encoder check).AWL` | v0.4 -> v0.5 | **compile only** (names: DBD10 = C4_Last_Count) |
| 1 | `FC0002 - SETUP v0.4 (C4 encoder wheel).AWL` | v0.2 -> v0.4 | nothing (surface 800, no more LENGTH_CONST write) |
| 2 | `FC0932 - NEW C4 PIW v0.5 (encoder wheel + gate).AWL` | v0.4 -> v0.5 | nothing (clearing still 2000 pulses) |
| 3 | `FC1208 - HMI PACKET COUNTER NEW v1.2 (encoder wheel).AWL` | v1.1 -> v1.2 | nothing (MW202 same) |
| 4 | `FC0948 - NEW C8 - TURNTABLE v0.2 (encoder wheel).AWL` | v0.1 -> v0.2 | nothing (SCALER input same) |
| 5 | `FC1300 - FM350 COUNTERS v0.4 (C4 encoder check, DB50 fix).AWL` | v0.1 -> v0.4 | C4 stop fault M30.0 from the FM350 count, no more E 6.6 |

## Procedure
**0. Backup** - PLC > Upload Station into a **copy** of the project (keeps every block as it runs now). Archive it.

**1. Compile (offline, nothing goes to the PLC)** in this order, each with 0 errors:
A (DB1 v0.5) -> 1 (FC2) -> 2 (FC932) -> 3 (FC1208) -> 4 (FC948) -> 5 (FC1300 v0.4).
DB1 first: FC2 and FC1300 use its new name `C4_Last_Count`.

**2. Do NOT download DB1.** Same addresses, only a name and a type change on DBD10 (LENGTH_CONST was never read).
A DB1 download would reset its actual values (PPR, wheel, stop delay, NS12 disable bits).

**3. Download one block at a time** (SIMATIC Manager, select the block > PLC > Download, answer "Yes" to overwrite):

| Order | Block | Before | After (VAT) |
|---|---|---|---|
| 1 | **FC2 v0.4** | - | press nothing; at the next START, `"COLLATORS DB".Surface_Length_C4` stays **800** |
| 2 | **FC932 v0.5** | C4 not clearing (`M30.5` = 0) | `DB1.DBW0` 100, `DBW18` 6350, `DBW8` 1500; C4 length (`C4_Packet_Length_mm`) as before |
| 3 | **FC1208 v1.2** | - | `MW202` / NS12 packet length as before |
| 4 | **FC948 v0.2** | - | turntable run time `MW196` as before |
| 5 | **FC1300 v0.4** | **C4 stopped** and **`M30.0` = 0** (no C4 fault) | while C4 runs with gate 3 open (`DB2.DBX23.3`): `DB1.DBX5.7` C4_Moving blinks, `DB1.DBD10` follows `PIW 330`; **no false M30.0** over a few cycles |

FC2 goes before FC1300: FC2 v0.2 wrote 10.0 into DBD10 at each START, which FC1300 v0.2 now uses.

**4. Watch a few C4 cycles** (collating, transfer, clearing): no M30.0, lengths / counts as before.

## Rollback
Download the old block from the backup copy (step 0): FC2 v0.2, FC932 v0.4, FC948 v0.1, FC1208 v1.1, FC1300 v0.1.
FC1300 first if M30.0 trips for no reason.

## Then, encoder swap day
Fit the E6C2 (1000 P/R) on the 153.2 mm wheel, VAT `DB1.DBW0` = **1000**, `DB1.DBW18` = **4813**, press **START** once,
check one packet with a tape (adjust DBW18). Back to the old encoder = 100 / 6350.
