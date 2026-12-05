# Sensor Check - foul switching counters (NS12)

FC3 v0.2 / FC9 v0.3 / DB3 v0.3, called from OB1 v1.6 (2026-12-05). Measurement only:
nothing on the machine changes.

A counter goes +1 each time its light barrier is ON for **less than 500 mS** (dust,
flicker, reflection, loose cable). A real packet blocks the beam much longer. ON for
10 s or more (packet standing) is never counted. Counters stop at 32767.

**LB numbers = the green numbers on the NS12 main screen** (HMI_DB LIGHT_BARRIER_n_STATUS).
B5.1 / B5.2 (elevator platform) have no LB number on the screen.

## NS12 objects (all `SERIALA:`)

| Object | Address | Type |
|---|---|---|
| CLEAR COUNTERS button (momentary, PLC resets it) | `DB0003_DBX00204.00` | BOOL |
| Total of all counters | `DB0003_DBW00206` | INT, 5 digits |
| Highest counter | `DB0003_DBW00208` | INT, 5 digits |
| Sensor with the highest counter | `DB0003_DBW00210` | INT 1...34 (column "n" below), 0 = none |
| Alarm limit (counts, 0 = no alarm) | `DB0003_DBW00212` | INT, numeric INPUT, default 20 |
| Summary alarm (alarm bar) | `DB0013_DBX00001.06` | BOOL |

## Sensors (in LB order)

n = position in DB3 (used by "Sensor with the highest counter").

| LB | Sensor | Place | n | Counter | Alarm bit | Note |
|---|---|---|---|---|---|---|
| LB1 | B5.4 | C1 Exit | 3 | `DB0003_DBW00016` | `DB0003_DBX00214.02` |  |
| LB2 | B5.5 | C2 Infeed | 4 | `DB0003_DBW00022` | `DB0003_DBX00214.03` |  |
| LB3 | B6.0 | C2 Presence | 5 | `DB0003_DBW00028` | `DB0003_DBX00214.04` |  |
| LB4 | B6.1 | C2 Exit | 6 | `DB0003_DBW00034` | `DB0003_DBX00214.05` |  |
| LB5 | B6.2 | C3 Infeed | 7 | `DB0003_DBW00040` | `DB0003_DBX00214.06` |  |
| LB6 | B6.4 | C3 Exit | 8 | `DB0003_DBW00046` | `DB0003_DBX00214.07` |  |
| LB7 | B6.7 | C4 Infeed | 9 | `DB0003_DBW00052` | `DB0003_DBX00215.00` |  |
| LB8 | B7.0 | C4 Exit | 10 | `DB0003_DBW00058` | `DB0003_DBX00215.01` |  |
| LB9 | B7.1 | C5 Exit | 11 | `DB0003_DBW00064` | `DB0003_DBX00215.02` |  |
| LB10 | B7.2 | C6 Slow | 12 | `DB0003_DBW00070` | `DB0003_DBX00215.03` |  |
| LB11 | B7.3 | C6 Exit | 13 | `DB0003_DBW00076` | `DB0003_DBX00215.04` |  |
| LB12 | B7.4 | Flipper Infeed | 14 | `DB0003_DBW00082` | `DB0003_DBX00215.05` |  |
| LB13 | B8.2 | Flipper Exit | 15 | `DB0003_DBW00088` | `DB0003_DBX00215.06` |  |
| LB14 | B9.6 | C9 Infeed | 16 | `DB0003_DBW00094` | `DB0003_DBX00215.07` |  |
| LB15 | B9.7 | C9 Packet | 17 | `DB0003_DBW00100` | `DB0003_DBX00216.00` | counted only while K47.7 OFF |
| LB16 | B10.3 | C10 Start | 18 | `DB0003_DBW00106` | `DB0003_DBX00216.01` |  |
| LB17 | B10.4 | C10 Infeed | 19 | `DB0003_DBW00112` | `DB0003_DBX00216.02` |  |
| LB18 | B10.5 | C10 Full | 20 | `DB0003_DBW00118` | `DB0003_DBX00216.03` |  |
| LB19 | B10.6 | C10 Exit | 21 | `DB0003_DBW00124` | `DB0003_DBX00216.04` |  |
| LB20 | B10.7 | C11 Exit | 22 | `DB0003_DBW00130` | `DB0003_DBX00216.05` |  |
| LB21 | B11.0 | C12 Exit | 23 | `DB0003_DBW00136` | `DB0003_DBX00216.06` |  |
| LB22 | B11.1 | C13 Slow | 24 | `DB0003_DBW00142` | `DB0003_DBX00216.07` |  |
| LB23 | B11.2 | C13 Exit | 34 | `DB0003_DBW00202` | `DB0003_DBX00218.01` |  |
| LB24 | B12.3 | Fingers Delivery | 25 | `DB0003_DBW00148` | `DB0003_DBX00217.00` |  |
| LB25 | B13.0 | Loader Empty | 26 | `DB0003_DBW00154` | `DB0003_DBX00217.01` |  |
| LB26 | B15.4 | C21 Exit | 27 | `DB0003_DBW00160` | `DB0003_DBX00217.02` |  |
| LB27 | B15.5 | C22 Exit | 28 | `DB0003_DBW00166` | `DB0003_DBX00217.03` |  |
| LB28 | B15.6 | C23 Slow | 29 | `DB0003_DBW00172` | `DB0003_DBX00217.04` |  |
| LB29 | B15.7 | C23 Exit | 30 | `DB0003_DBW00178` | `DB0003_DBX00217.05` |  |
| LB30 | B35.2 | C0 Infeed | 31 | `DB0003_DBW00184` | `DB0003_DBX00217.06` |  |
| LB31 | B35.3 | C0 Exit | 32 | `DB0003_DBW00190` | `DB0003_DBX00217.07` | counted only while K62.3 ON |
| LB32 | B35.4 | C0 Length | 33 | `DB0003_DBW00196` | `DB0003_DBX00218.00` | counted only while K62.3 ON |
| ELEV | B5.1 | Elevator Platform Infeed | 1 | `DB0003_DBW00004` | `DB0003_DBX00214.00` |  |
| ELEV | B5.2 | Elevator Platform Limit | 2 | `DB0003_DBW00010` | `DB0003_DBX00214.01` | counted only while K42.6 OFF |

## Alarms
`alarms/Alarm_SensorCheck_DB3_DB13_1.6.csv` (CX-Designer Alarm/Event import): 1 summary
`SENSOR FLICKER - SEE SENSOR CHECK` (DB13 1.6, opens the alarm bar) + 34 per sensor, text
`FLICKER LBnn Bx.y - PLACE` (e.g. `FLICKER LB12 B7.4 - FLIPPER INFEED`). A sensor alarm comes
when its counter reaches the limit (DBW212) and goes with CLEAR COUNTERS.

## How to use
1. Press CLEAR COUNTERS at the start of a shift.
2. After some production: a sensor with a counter far above the others has dust,
   bad alignment or a loose cable. Clean / check it, clear, compare the next day.
3. A few counts on a sensor where packets touch or bounce (pusher, turntable) is normal.

## Screen example
`screens/SENSOR_CHECK_mockup.png` (800 x 600). Small grey text = addresses (W = counter DBW,
X = alarm DBX in DB3), only to help building it, not to draw on the NS12.
