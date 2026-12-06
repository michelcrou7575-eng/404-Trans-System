# Sensor Check - foul switching counters (NS12)

FC3 v0.2 / FC9 v0.6 / DB3 v0.6, called from OB1 v1.6 (2026-12-05). Measurement only:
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
| WORST SENSOR name (text written by the PLC) | `DB0003_DBW00370` | **String Display**, 38 characters |
| Worst sensor number (if wanted) | `DB0003_DBW00210` | Numeral Display, 0...58 |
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

## "Worst sensor" display - String Display (v0.5)
The NS12 Word Lamp has only 10 states, so the PLC writes the NAME itself: FC9 copies the
text of the worst sensor into DB3 `Worst_Text`. On the NS12: **String Display**, address
`SERIALA:DB0003_DBW00370`, **38 characters**, display only. (DBB368/369 = Siemens STRING
header, not displayed.) If the letters come out swapped in pairs ("BL21 7B..."), change the
project's string byte order (Project Properties, storing type of string) - tell me.

Texts (DB3 T00...T58, value = Worst_Sensor):

| Value | Text |
|---|---|
| 0 | (none) |
| 1 | ELEV B5.1 - ELEVATOR PLATFORM INFEED |
| 2 | ELEV B5.2 - ELEVATOR PLATFORM LIMIT |
| 3 | LB1 B5.4 - C1 EXIT |
| 4 | LB2 B5.5 - C2 INFEED |
| 5 | LB3 B6.0 - C2 PRESENCE |
| 6 | LB4 B6.1 - C2 EXIT |
| 7 | LB5 B6.2 - C3 INFEED |
| 8 | LB6 B6.4 - C3 EXIT |
| 9 | LB7 B6.7 - C4 INFEED |
| 10 | LB8 B7.0 - C4 EXIT |
| 11 | LB9 B7.1 - C5 EXIT |
| 12 | LB10 B7.2 - C6 SLOW |
| 13 | LB11 B7.3 - C6 EXIT |
| 14 | LB12 B7.4 - FLIPPER INFEED |
| 15 | LB13 B8.2 - FLIPPER EXIT |
| 16 | LB14 B9.6 - C9 INFEED |
| 17 | LB15 B9.7 - C9 PACKET |
| 18 | LB16 B10.3 - C10 START |
| 19 | LB17 B10.4 - C10 INFEED |
| 20 | LB18 B10.5 - C10 FULL |
| 21 | LB19 B10.6 - C10 EXIT |
| 22 | LB20 B10.7 - C11 EXIT |
| 23 | LB21 B11.0 - C12 EXIT |
| 24 | LB22 B11.1 - C13 SLOW |
| 25 | LB24 B12.3 - FINGERS DELIVERY |
| 26 | LB25 B13.0 - LOADER EMPTY |
| 27 | LB26 B15.4 - C21 EXIT |
| 28 | LB27 B15.5 - C22 EXIT |
| 29 | LB28 B15.6 - C23 SLOW |
| 30 | LB29 B15.7 - C23 EXIT |
| 31 | LB30 B35.2 - C0 INFEED |
| 32 | LB31 B35.3 - C0 EXIT |
| 33 | LB32 B35.4 - C0 LENGTH |
| 34 | LB23 B11.2 - C13 EXIT |
| 35 | PROX1 P4.0 - ELEVATOR BOTTOM |
| 36 | PROX2 P4.1 - ELEVATOR SLOW BOTTOM |
| 37 | PROX3 P4.2 - ELEVATOR SLOW TOP |
| 38 | PROX4 P4.3 - ELEVATOR TOP |
| 39 | PROX5 P4.4 - PUSHER 1 HOME |
| 40 | PROX6 P4.5 - PUSHER 1 LIMIT |
| 41 | PROX7 P8.0 - FLIPPER FINGERS RIGHT |
| 42 | PROX8 P8.1 - FLIPPER FINGERS LEFT |
| 43 | PROX9 P8.5 - TURNTABLE INFEED SLOW |
| 44 | PROX10 P8.6 - TURNTABLE INFEED STOP |
| 45 | PROX11 P9.2 - TURNTABLE EXIT SLOW |
| 46 | PROX12 P9.3 - TURNTABLE EXIT STOP |
| 47 | PROX13 P10.0 - PUSHER 2 RETRACTED |
| 48 | PROX14 P10.1 - PUSHER 2 EXTENDED |
| 49 | PROX15 P15.0 - PIVOT HIGH |
| 50 | PROX16 P15.1 - PIVOT LOW |
| 51 | PROX17 P13.2 - LOADER HIGH LEVEL STOP |
| 52 | PROX18 P13.1 - LOADER HIGH LEVEL SLOW |
| 53 | PROX19 P11.4 - LOADER LOW LEVEL STOP |
| 54 | PROX20 P11.5 - LOADER LOW LEVEL SLOW |
| 55 | PROX21 P11.6 - LOADER BOTTOM SLOW |
| 56 | PROX22 P11.7 - LOADER BOTTOM STOP |
| 57 | PROX23 P12.0 - FINGERS RETRACTED |
| 58 | PROX24 P12.1 - FINGERS EXTENDED |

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
- Empty box on the right = WORST SENSOR: **String Display** on `DB0003_DBW00370`, 38 characters (above).

## String Table (optional)
`StringTable_SensorCheck_0-58.csv`: CX-Designer String Table import (same format as the export: UTF-16, columns "No","Type0", rows 0...9999). Strings 0...58 = worst sensor texts (0 = (NONE)). Importing REPLACES the whole table: export yours first if you already use strings. Not needed for the String Display on DBW370 (the PLC writes the text).

## Worst sensor with BIT LAMPS (v0.6)
DB3 `Worst_Flag[0...58]`: only ONE bit ON = the worst sensor (bit 0 = none / all counters 0).
Bit n = `DB0003_DBX(2768 + n DIV 8).(n MOD 8)`.

Two ways:
- **Row highlight**: per row one Bit Lamp (e.g. orange frame or flicker ON) on its Worst_Flag bit
  -> the worst row lights on the table itself.
- **Stacked lamps**: 58 Bit Lamps on top of each other in the WORST SENSOR box, each with its
  sensor name as ON label and NO OFF colour/label (transparent) -> only the worst one shows.

| n | Sensor | Worst_Flag bit |
|---|---|---|
| 0 | (none) | `DB0003_DBX02768.00` |
| 1 | ELEV B5.1 - ELEVATOR PLATFORM INFEED | `DB0003_DBX02768.01` |
| 2 | ELEV B5.2 - ELEVATOR PLATFORM LIMIT | `DB0003_DBX02768.02` |
| 3 | LB1 B5.4 - C1 EXIT | `DB0003_DBX02768.03` |
| 4 | LB2 B5.5 - C2 INFEED | `DB0003_DBX02768.04` |
| 5 | LB3 B6.0 - C2 PRESENCE | `DB0003_DBX02768.05` |
| 6 | LB4 B6.1 - C2 EXIT | `DB0003_DBX02768.06` |
| 7 | LB5 B6.2 - C3 INFEED | `DB0003_DBX02768.07` |
| 8 | LB6 B6.4 - C3 EXIT | `DB0003_DBX02769.00` |
| 9 | LB7 B6.7 - C4 INFEED | `DB0003_DBX02769.01` |
| 10 | LB8 B7.0 - C4 EXIT | `DB0003_DBX02769.02` |
| 11 | LB9 B7.1 - C5 EXIT | `DB0003_DBX02769.03` |
| 12 | LB10 B7.2 - C6 SLOW | `DB0003_DBX02769.04` |
| 13 | LB11 B7.3 - C6 EXIT | `DB0003_DBX02769.05` |
| 14 | LB12 B7.4 - FLIPPER INFEED | `DB0003_DBX02769.06` |
| 15 | LB13 B8.2 - FLIPPER EXIT | `DB0003_DBX02769.07` |
| 16 | LB14 B9.6 - C9 INFEED | `DB0003_DBX02770.00` |
| 17 | LB15 B9.7 - C9 PACKET | `DB0003_DBX02770.01` |
| 18 | LB16 B10.3 - C10 START | `DB0003_DBX02770.02` |
| 19 | LB17 B10.4 - C10 INFEED | `DB0003_DBX02770.03` |
| 20 | LB18 B10.5 - C10 FULL | `DB0003_DBX02770.04` |
| 21 | LB19 B10.6 - C10 EXIT | `DB0003_DBX02770.05` |
| 22 | LB20 B10.7 - C11 EXIT | `DB0003_DBX02770.06` |
| 23 | LB21 B11.0 - C12 EXIT | `DB0003_DBX02770.07` |
| 24 | LB22 B11.1 - C13 SLOW | `DB0003_DBX02771.00` |
| 25 | LB24 B12.3 - FINGERS DELIVERY | `DB0003_DBX02771.01` |
| 26 | LB25 B13.0 - LOADER EMPTY | `DB0003_DBX02771.02` |
| 27 | LB26 B15.4 - C21 EXIT | `DB0003_DBX02771.03` |
| 28 | LB27 B15.5 - C22 EXIT | `DB0003_DBX02771.04` |
| 29 | LB28 B15.6 - C23 SLOW | `DB0003_DBX02771.05` |
| 30 | LB29 B15.7 - C23 EXIT | `DB0003_DBX02771.06` |
| 31 | LB30 B35.2 - C0 INFEED | `DB0003_DBX02771.07` |
| 32 | LB31 B35.3 - C0 EXIT | `DB0003_DBX02772.00` |
| 33 | LB32 B35.4 - C0 LENGTH | `DB0003_DBX02772.01` |
| 34 | LB23 B11.2 - C13 EXIT | `DB0003_DBX02772.02` |
| 35 | PROX1 P4.0 - ELEVATOR BOTTOM | `DB0003_DBX02772.03` |
| 36 | PROX2 P4.1 - ELEVATOR SLOW BOTTOM | `DB0003_DBX02772.04` |
| 37 | PROX3 P4.2 - ELEVATOR SLOW TOP | `DB0003_DBX02772.05` |
| 38 | PROX4 P4.3 - ELEVATOR TOP | `DB0003_DBX02772.06` |
| 39 | PROX5 P4.4 - PUSHER 1 HOME | `DB0003_DBX02772.07` |
| 40 | PROX6 P4.5 - PUSHER 1 LIMIT | `DB0003_DBX02773.00` |
| 41 | PROX7 P8.0 - FLIPPER FINGERS RIGHT | `DB0003_DBX02773.01` |
| 42 | PROX8 P8.1 - FLIPPER FINGERS LEFT | `DB0003_DBX02773.02` |
| 43 | PROX9 P8.5 - TURNTABLE INFEED SLOW | `DB0003_DBX02773.03` |
| 44 | PROX10 P8.6 - TURNTABLE INFEED STOP | `DB0003_DBX02773.04` |
| 45 | PROX11 P9.2 - TURNTABLE EXIT SLOW | `DB0003_DBX02773.05` |
| 46 | PROX12 P9.3 - TURNTABLE EXIT STOP | `DB0003_DBX02773.06` |
| 47 | PROX13 P10.0 - PUSHER 2 RETRACTED | `DB0003_DBX02773.07` |
| 48 | PROX14 P10.1 - PUSHER 2 EXTENDED | `DB0003_DBX02774.00` |
| 49 | PROX15 P15.0 - PIVOT HIGH | `DB0003_DBX02774.01` |
| 50 | PROX16 P15.1 - PIVOT LOW | `DB0003_DBX02774.02` |
| 51 | PROX17 P13.2 - LOADER HIGH LEVEL STOP | `DB0003_DBX02774.03` |
| 52 | PROX18 P13.1 - LOADER HIGH LEVEL SLOW | `DB0003_DBX02774.04` |
| 53 | PROX19 P11.4 - LOADER LOW LEVEL STOP | `DB0003_DBX02774.05` |
| 54 | PROX20 P11.5 - LOADER LOW LEVEL SLOW | `DB0003_DBX02774.06` |
| 55 | PROX21 P11.6 - LOADER BOTTOM SLOW | `DB0003_DBX02774.07` |
| 56 | PROX22 P11.7 - LOADER BOTTOM STOP | `DB0003_DBX02775.00` |
| 57 | PROX23 P12.0 - FINGERS RETRACTED | `DB0003_DBX02775.01` |
| 58 | PROX24 P12.1 - FINGERS EXTENDED | `DB0003_DBX02775.02` |

## Screen 11 - address per row (screen order)
All with `SERIALA:`. Bit Lamp (circle) = alarm, Numeral Display = counter.

| Row | Sensor | Circle = ALARM lamp | Counter (99999) | Worst highlight (optional) |
|---|---|---|---|---|
| A | B5.1 | `DB0003_DBX00214.00` | `DB0003_DBW00004` | `DB0003_DBX02768.01` |
| B | B5.2 | `DB0003_DBX00214.01` | `DB0003_DBW00010` | `DB0003_DBX02768.02` |
| 1 | B5.4 | `DB0003_DBX00214.02` | `DB0003_DBW00016` | `DB0003_DBX02768.03` |
| 2 | B5.5 | `DB0003_DBX00214.03` | `DB0003_DBW00022` | `DB0003_DBX02768.04` |
| 3 | B6.0 | `DB0003_DBX00214.04` | `DB0003_DBW00028` | `DB0003_DBX02768.05` |
| 4 | B6.1 | `DB0003_DBX00214.05` | `DB0003_DBW00034` | `DB0003_DBX02768.06` |
| 5 | B6.2 | `DB0003_DBX00214.06` | `DB0003_DBW00040` | `DB0003_DBX02768.07` |
| 6 | B6.4 | `DB0003_DBX00214.07` | `DB0003_DBW00046` | `DB0003_DBX02769.00` |
| 7 | B6.7 | `DB0003_DBX00215.00` | `DB0003_DBW00052` | `DB0003_DBX02769.01` |
| 8 | B7.0 | `DB0003_DBX00215.01` | `DB0003_DBW00058` | `DB0003_DBX02769.02` |
| 9 | B7.1 | `DB0003_DBX00215.02` | `DB0003_DBW00064` | `DB0003_DBX02769.03` |
| 10 | B7.2 | `DB0003_DBX00215.03` | `DB0003_DBW00070` | `DB0003_DBX02769.04` |
| 11 | B7.3 | `DB0003_DBX00215.04` | `DB0003_DBW00076` | `DB0003_DBX02769.05` |
| 12 | B7.4 | `DB0003_DBX00215.05` | `DB0003_DBW00082` | `DB0003_DBX02769.06` |
| 13 | B8.2 | `DB0003_DBX00215.06` | `DB0003_DBW00088` | `DB0003_DBX02769.07` |
| 14 | B9.6 | `DB0003_DBX00215.07` | `DB0003_DBW00094` | `DB0003_DBX02770.00` |
| 15 | B9.7 | `DB0003_DBX00216.00` | `DB0003_DBW00100` | `DB0003_DBX02770.01` |
| 16 | B10.3 | `DB0003_DBX00216.01` | `DB0003_DBW00106` | `DB0003_DBX02770.02` |
| 17 | B10.4 | `DB0003_DBX00216.02` | `DB0003_DBW00112` | `DB0003_DBX02770.03` |
| 18 | B10.5 | `DB0003_DBX00216.03` | `DB0003_DBW00118` | `DB0003_DBX02770.04` |
| 19 | B10.6 | `DB0003_DBX00216.04` | `DB0003_DBW00124` | `DB0003_DBX02770.05` |
| 20 | B10.7 | `DB0003_DBX00216.05` | `DB0003_DBW00130` | `DB0003_DBX02770.06` |
| 21 | B11.0 | `DB0003_DBX00216.06` | `DB0003_DBW00136` | `DB0003_DBX02770.07` |
| 22 | B11.1 | `DB0003_DBX00216.07` | `DB0003_DBW00142` | `DB0003_DBX02771.00` |
| 23 | B11.2 | `DB0003_DBX00218.01` | `DB0003_DBW00202` | `DB0003_DBX02772.02` |
| 24 | B12.3 | `DB0003_DBX00217.00` | `DB0003_DBW00148` | `DB0003_DBX02771.01` |
| 25 | B13.0 | `DB0003_DBX00217.01` | `DB0003_DBW00154` | `DB0003_DBX02771.02` |
| 26 | B15.4 | `DB0003_DBX00217.02` | `DB0003_DBW00160` | `DB0003_DBX02771.03` |
| 27 | B15.5 | `DB0003_DBX00217.03` | `DB0003_DBW00166` | `DB0003_DBX02771.04` |
| 28 | B15.6 | `DB0003_DBX00217.04` | `DB0003_DBW00172` | `DB0003_DBX02771.05` |
| 29 | B15.7 | `DB0003_DBX00217.05` | `DB0003_DBW00178` | `DB0003_DBX02771.06` |
| 30 | B35.2 | `DB0003_DBX00217.06` | `DB0003_DBW00184` | `DB0003_DBX02771.07` |
| 31 | B35.3 | `DB0003_DBX00217.07` | `DB0003_DBW00190` | `DB0003_DBX02772.00` |
| 32 | B35.4 | `DB0003_DBX00218.00` | `DB0003_DBW00196` | `DB0003_DBX02772.01` |
| (1) | P4.0 | `DB0003_DBX00364.00` | `DB0003_DBW00224` | `DB0003_DBX02772.03` |
| (2) | P4.1 | `DB0003_DBX00364.01` | `DB0003_DBW00230` | `DB0003_DBX02772.04` |
| (3) | P4.2 | `DB0003_DBX00364.02` | `DB0003_DBW00236` | `DB0003_DBX02772.05` |
| (4) | P4.3 | `DB0003_DBX00364.03` | `DB0003_DBW00242` | `DB0003_DBX02772.06` |
| (5) | P4.4 | `DB0003_DBX00364.04` | `DB0003_DBW00248` | `DB0003_DBX02772.07` |
| (6) | P4.5 | `DB0003_DBX00364.05` | `DB0003_DBW00254` | `DB0003_DBX02773.00` |
| (7) | P8.0 | `DB0003_DBX00364.06` | `DB0003_DBW00260` | `DB0003_DBX02773.01` |
| (8) | P8.1 | `DB0003_DBX00364.07` | `DB0003_DBW00266` | `DB0003_DBX02773.02` |
| (9) | P8.5 | `DB0003_DBX00365.00` | `DB0003_DBW00272` | `DB0003_DBX02773.03` |
| (10) | P8.6 | `DB0003_DBX00365.01` | `DB0003_DBW00278` | `DB0003_DBX02773.04` |
| (11) | P9.2 | `DB0003_DBX00365.02` | `DB0003_DBW00284` | `DB0003_DBX02773.05` |
| (12) | P9.3 | `DB0003_DBX00365.03` | `DB0003_DBW00290` | `DB0003_DBX02773.06` |
| (13) | P10.0 | `DB0003_DBX00365.04` | `DB0003_DBW00296` | `DB0003_DBX02773.07` |
| (14) | P10.1 | `DB0003_DBX00365.05` | `DB0003_DBW00302` | `DB0003_DBX02774.00` |
| (15) | P15.0 | `DB0003_DBX00365.06` | `DB0003_DBW00308` | `DB0003_DBX02774.01` |
| (16) | P15.1 | `DB0003_DBX00365.07` | `DB0003_DBW00314` | `DB0003_DBX02774.02` |
| (17) | P13.2 | `DB0003_DBX00366.00` | `DB0003_DBW00320` | `DB0003_DBX02774.03` |
| (18) | P13.1 | `DB0003_DBX00366.01` | `DB0003_DBW00326` | `DB0003_DBX02774.04` |
| (19) | P11.4 | `DB0003_DBX00366.02` | `DB0003_DBW00332` | `DB0003_DBX02774.05` |
| (20) | P11.5 | `DB0003_DBX00366.03` | `DB0003_DBW00338` | `DB0003_DBX02774.06` |
| (21) | P11.6 | `DB0003_DBX00366.04` | `DB0003_DBW00344` | `DB0003_DBX02774.07` |
| (22) | P11.7 | `DB0003_DBX00366.05` | `DB0003_DBW00350` | `DB0003_DBX02775.00` |
| (23) | P12.0 | `DB0003_DBX00366.06` | `DB0003_DBW00356` | `DB0003_DBX02775.01` |
| (24) | P12.1 | `DB0003_DBX00366.07` | `DB0003_DBW00362` | `DB0003_DBX02775.02` |

## Test plan (2026-12-06)
Prepare: PLC FC3 v0.2 -> DB3 v0.6 -> FC9 v0.6 -> OB1 v1.6 (last). NS12: screen 11 + alarm CSV
(Alarm_SensorCheck_DB3_DB13_1.6.csv) transferred. Tests with **control voltage OFF** (M0.3 = 0):
the counters run, nothing on the machine moves when a sensor is waved.
1. Start: all counters 0, TOTAL 0, HIGHEST 0, WORST SENSOR "-", ALARM LIMIT 20. Set the limit to **3**.
2. Short pulse: wave a hand fast through LB12 (B7.4) -> counter 1, TOTAL 1, WORST "LB12 B7.4 - FLIPPER INFEED".
3. Long pulse: block LB12 for 2 s -> NO count.
4. 3rd short pulse on LB12 -> circle ON, NS12 alarms "FLICKER LB12 B7.4 - FLIPPER INFEED" + "SENSOR FLICKER - SEE SENSOR CHECK", alarm bar.
5. Prox (NOT type, e.g. (19) P11.4 when the lift is NOT at level low): hold a metal piece on it 2 s,
   pull it away < 0.5 s, put it back -> counter (19) +1. A short touch only (metal < 0.5 s) -> NO count.
6. Inverted prox (15) P15.0 / (16) P15.1 / (23) P12.0 / (24) P12.1: same, the count is on the short LOSS of metal.
7. WORST text: letters in the right order? Nothing odd after the name?
8. CLEAR COUNTERS -> all 0, circles OFF, alarms gone, WORST "-".
9. Set ALARM LIMIT back to **20**. Not testable with control OFF: B5.2 (only K42.6 OFF), B9.7 (only K47.7 OFF),
   B35.3 / B35.4 (only K62.3 ON) - they count in production.
10. Scan time: OB1 cycle (DB17 profiler) before / after OB1 v1.6 - expect + < 1 mS.
