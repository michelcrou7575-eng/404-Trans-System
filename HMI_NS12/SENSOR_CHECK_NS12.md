# Sensor Check - foul switching counters (NS12)

FC3 v0.2 / FC9 v0.4 / DB3 v0.4, called from OB1 v1.6 (2026-12-05). Measurement only:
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
| Sensor with the highest counter | `DB0003_DBW00210` | **Word Lamp**, 59 labels (value 0...58, see "Worst sensor" below) |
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

## Proxes (round numbers 1...24 on the main screen) - v0.4

Counted: the prox signal LEAVING its target for less than 500 mS while the part stays in
position (loose target, wrong gap, cable). Passing a target while moving is NOT counted.

| Prox | Input | Place | n | Counter | Alarm bit | Note |
|---|---|---|---|---|---|---|
| 1 | P4.0 | Elevator Bottom | 35 | `DB0003_DBW00224` | `DB0003_DBX00364.00` |  |
| 2 | P4.1 | Elevator Slow Bottom | 36 | `DB0003_DBW00230` | `DB0003_DBX00364.01` |  |
| 3 | P4.2 | Elevator Slow Top | 37 | `DB0003_DBW00236` | `DB0003_DBX00364.02` |  |
| 4 | P4.3 | Elevator Top | 38 | `DB0003_DBW00242` | `DB0003_DBX00364.03` |  |
| 5 | P4.4 | Pusher 1 Home | 39 | `DB0003_DBW00248` | `DB0003_DBX00364.04` |  |
| 6 | P4.5 | Pusher 1 Limit | 40 | `DB0003_DBW00254` | `DB0003_DBX00364.05` |  |
| 7 | P8.0 | Flipper Fingers Right | 41 | `DB0003_DBW00260` | `DB0003_DBX00364.06` |  |
| 8 | P8.1 | Flipper Fingers Left | 42 | `DB0003_DBW00266` | `DB0003_DBX00364.07` |  |
| 9 | P8.5 | Turntable Infeed Slow | 43 | `DB0003_DBW00272` | `DB0003_DBX00365.00` |  |
| 10 | P8.6 | Turntable Infeed Stop | 44 | `DB0003_DBW00278` | `DB0003_DBX00365.01` |  |
| 11 | P9.2 | Turntable Exit Slow | 45 | `DB0003_DBW00284` | `DB0003_DBX00365.02` |  |
| 12 | P9.3 | Turntable Exit Stop | 46 | `DB0003_DBW00290` | `DB0003_DBX00365.03` |  |
| 13 | P10.0 | Pusher 2 Retracted | 47 | `DB0003_DBW00296` | `DB0003_DBX00365.04` |  |
| 14 | P10.1 | Pusher 2 Extended | 48 | `DB0003_DBW00302` | `DB0003_DBX00365.05` |  |
| 15 | P15.0 | Pivot High | 49 | `DB0003_DBW00308` | `DB0003_DBX00365.06` | 1 = at target, inverted in FC9 |
| 16 | P15.1 | Pivot Low | 50 | `DB0003_DBW00314` | `DB0003_DBX00365.07` | 1 = at target, inverted in FC9 |
| 17 | P13.2 | Loader High Level Stop | 51 | `DB0003_DBW00320` | `DB0003_DBX00366.00` |  |
| 18 | P13.1 | Loader High Level Slow | 52 | `DB0003_DBW00326` | `DB0003_DBX00366.01` |  |
| 19 | P11.4 | Loader Low Level Stop | 53 | `DB0003_DBW00332` | `DB0003_DBX00366.02` |  |
| 20 | P11.5 | Loader Low Level Slow | 54 | `DB0003_DBW00338` | `DB0003_DBX00366.03` |  |
| 21 | P11.6 | Loader Bottom Slow | 55 | `DB0003_DBW00344` | `DB0003_DBX00366.04` |  |
| 22 | P11.7 | Loader Bottom Stop | 56 | `DB0003_DBW00350` | `DB0003_DBX00366.05` |  |
| 23 | P12.0 | Fingers Retracted | 57 | `DB0003_DBW00356` | `DB0003_DBX00366.06` | 1 = at target, inverted in FC9 |
| 24 | P12.1 | Fingers Extended | 58 | `DB0003_DBW00362` | `DB0003_DBX00366.07` | 1 = at target, inverted in FC9 |

## "Worst sensor" display (DB3.DBW210) - Word Lamp labels
Object: **Word Lamp**, address `SERIALA:DB0003_DBW00210`, 59 states (value 0...58), one
label per state (copy the texts below). Colour: 0 grey, 1...34 yellow (or red).

| Value | Label | Colour |
|---|---|---|
| 0 | (none) | grey |
| 1 | ELEV B5.1 - ELEVATOR PLATFORM INFEED | yellow |
| 2 | ELEV B5.2 - ELEVATOR PLATFORM LIMIT | yellow |
| 3 | LB1 B5.4 - C1 EXIT | yellow |
| 4 | LB2 B5.5 - C2 INFEED | yellow |
| 5 | LB3 B6.0 - C2 PRESENCE | yellow |
| 6 | LB4 B6.1 - C2 EXIT | yellow |
| 7 | LB5 B6.2 - C3 INFEED | yellow |
| 8 | LB6 B6.4 - C3 EXIT | yellow |
| 9 | LB7 B6.7 - C4 INFEED | yellow |
| 10 | LB8 B7.0 - C4 EXIT | yellow |
| 11 | LB9 B7.1 - C5 EXIT | yellow |
| 12 | LB10 B7.2 - C6 SLOW | yellow |
| 13 | LB11 B7.3 - C6 EXIT | yellow |
| 14 | LB12 B7.4 - FLIPPER INFEED | yellow |
| 15 | LB13 B8.2 - FLIPPER EXIT | yellow |
| 16 | LB14 B9.6 - C9 INFEED | yellow |
| 17 | LB15 B9.7 - C9 PACKET | yellow |
| 18 | LB16 B10.3 - C10 START | yellow |
| 19 | LB17 B10.4 - C10 INFEED | yellow |
| 20 | LB18 B10.5 - C10 FULL | yellow |
| 21 | LB19 B10.6 - C10 EXIT | yellow |
| 22 | LB20 B10.7 - C11 EXIT | yellow |
| 23 | LB21 B11.0 - C12 EXIT | yellow |
| 24 | LB22 B11.1 - C13 SLOW | yellow |
| 25 | LB24 B12.3 - FINGERS DELIVERY | yellow |
| 26 | LB25 B13.0 - LOADER EMPTY | yellow |
| 27 | LB26 B15.4 - C21 EXIT | yellow |
| 28 | LB27 B15.5 - C22 EXIT | yellow |
| 29 | LB28 B15.6 - C23 SLOW | yellow |
| 30 | LB29 B15.7 - C23 EXIT | yellow |
| 31 | LB30 B35.2 - C0 INFEED | yellow |
| 32 | LB31 B35.3 - C0 EXIT | yellow |
| 33 | LB32 B35.4 - C0 LENGTH | yellow |
| 34 | LB23 B11.2 - C13 EXIT | yellow |
| 35 | PROX1 P4.0 - ELEVATOR BOTTOM | yellow |
| 36 | PROX2 P4.1 - ELEVATOR SLOW BOTTOM | yellow |
| 37 | PROX3 P4.2 - ELEVATOR SLOW TOP | yellow |
| 38 | PROX4 P4.3 - ELEVATOR TOP | yellow |
| 39 | PROX5 P4.4 - PUSHER 1 HOME | yellow |
| 40 | PROX6 P4.5 - PUSHER 1 LIMIT | yellow |
| 41 | PROX7 P8.0 - FLIPPER FINGERS RIGHT | yellow |
| 42 | PROX8 P8.1 - FLIPPER FINGERS LEFT | yellow |
| 43 | PROX9 P8.5 - TURNTABLE INFEED SLOW | yellow |
| 44 | PROX10 P8.6 - TURNTABLE INFEED STOP | yellow |
| 45 | PROX11 P9.2 - TURNTABLE EXIT SLOW | yellow |
| 46 | PROX12 P9.3 - TURNTABLE EXIT STOP | yellow |
| 47 | PROX13 P10.0 - PUSHER 2 RETRACTED | yellow |
| 48 | PROX14 P10.1 - PUSHER 2 EXTENDED | yellow |
| 49 | PROX15 P15.0 - PIVOT HIGH | yellow |
| 50 | PROX16 P15.1 - PIVOT LOW | yellow |
| 51 | PROX17 P13.2 - LOADER HIGH LEVEL STOP | yellow |
| 52 | PROX18 P13.1 - LOADER HIGH LEVEL SLOW | yellow |
| 53 | PROX19 P11.4 - LOADER LOW LEVEL STOP | yellow |
| 54 | PROX20 P11.5 - LOADER LOW LEVEL SLOW | yellow |
| 55 | PROX21 P11.6 - LOADER BOTTOM SLOW | yellow |
| 56 | PROX22 P11.7 - LOADER BOTTOM STOP | yellow |
| 57 | PROX23 P12.0 - FINGERS RETRACTED | yellow |
| 58 | PROX24 P12.1 - FINGERS EXTENDED | yellow |

## Alarms
`alarms/Alarm_SensorCheck_DB3_DB13_1.6.csv` (CX-Designer Alarm/Event import): 1 summary
`SENSOR FLICKER - SEE SENSOR CHECK` (DB13 1.6, opens the alarm bar) + 34 light barriers
`FLICKER LBnn Bx.y - PLACE` (e.g. `FLICKER LB12 B7.4 - FLIPPER INFEED`) + 24 proxes
`FLICKER PROXnn Px.y - PLACE` (e.g. `FLICKER PROX19 P11.4 - LOADER LOW LEVEL STOP`). A sensor alarm comes
when its counter reaches the limit (DBW212) and goes with CLEAR COUNTERS.

## How to use
1. Press CLEAR COUNTERS at the start of a shift.
2. After some production: a sensor with a counter far above the others has dust,
   bad alignment or a loose cable. Clean / check it, clear, compare the next day.
3. A few counts on a sensor where packets touch or bounce (pusher, turntable) is normal.

## Screen example
`screens/SENSOR_CHECK_mockup.png` (800 x 600). Small grey text = addresses (W = counter DBW,
X = alarm DBX in DB3), only to help building it, not to draw on the NS12.

## Screen 11 "Sensor Monitor" (built 2026-12-05) - to correct
- Prox 7 is **P8.0** (flipper fingers right), the screen says P8.7.
- LB23 text shows boxes: retype **B11.2** (font / character problem).
- Header: **ALARM LIMIT** (screen says ALRAM). Its field = numeric INPUT on `DB0003_DBW00212`.
- Empty box on the right = WORST SENSOR: Word Lamp on `DB0003_DBW00210`, 59 labels (above).
