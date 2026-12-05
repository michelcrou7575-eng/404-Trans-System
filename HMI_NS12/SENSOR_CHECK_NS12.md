# Sensor Check - foul switching counters (NS12)

FC3 v0.2 / FC9 v0.2 / DB3 v0.2, called from OB1 v1.6 (2026-12-05). Measurement only:
nothing on the machine changes.

A counter goes +1 each time its light barrier is ON for **less than 500 mS** (dust,
flicker, reflection, loose cable). A real packet blocks the beam much longer. ON for
10 s or more (packet standing) is never counted. Counters stop at 32767.

## NS12 objects (service page)

| Object | Address | Type |
|---|---|---|
| CLEAR COUNTERS button (momentary, PLC resets it) | `SERIALA:DB0003_DBX00204.00` | BOOL |
| Total of all counters | `SERIALA:DB0003_DBW00206` | INT, 5 digits |
| Highest counter | `SERIALA:DB0003_DBW00208` | INT, 5 digits |
| Sensor with the highest counter (1...34, 0 = none) | `SERIALA:DB0003_DBW00210` | INT -> text list below |

## Counters (Word_Result of sensor n = DBW 6 x n - 2)

| n | Sensor | Counter address | Symbol | Note |
|---|---|---|---|---|
| 1 | B5.1 | `SERIALA:DB0003_DBW00004` | ELEVATOR - PLATFORM INFEED SENS    POS.2 |  |
| 2 | B5.2 | `SERIALA:DB0003_DBW00010` | ELEVATOR - PLATFORM LIMIT SENS    POS.2 | only while K42.6 OFF |
| 3 | B5.4 | `SERIALA:DB0003_DBW00016` | CONVEYOR 1 - EXIT SENS    POS.3 |  |
| 4 | B5.5 | `SERIALA:DB0003_DBW00022` | ANGLE CONVEYOR 2 INFEED SENS     POS.4 |  |
| 5 | B6.0 | `SERIALA:DB0003_DBW00028` | ANGLE CONVEYOR 2 ROLLER - CENTER ABOVE SENS    POS.4 |  |
| 6 | B6.1 | `SERIALA:DB0003_DBW00034` | ANGLE CONVEYOR 2 ROLLER - EXIT SENS      POS.4 |  |
| 7 | B6.2 | `SERIALA:DB0003_DBW00040` | SLAT CONVEYOR 3 - INFEED SENS    POS.5 |  |
| 8 | B6.4 | `SERIALA:DB0003_DBW00046` | SLAT CONVEYOR 3 - EXIT SENS    POS.5 |  |
| 9 | B6.7 | `SERIALA:DB0003_DBW00052` | COLLATOR CONVEYOR 4 - INFEED SENS    POS.6 |  |
| 10 | B7.0 | `SERIALA:DB0003_DBW00058` | COLLATOR CONVEYOR 4 - EXIT SENS    POS.6 |  |
| 11 | B7.1 | `SERIALA:DB0003_DBW00064` | LINK CONVEYOR 5 - EXIT SENS    POS.7 |  |
| 12 | B7.2 | `SERIALA:DB0003_DBW00070` | DELIVERY CONVEYOR 6 - REACHING SENS    POS.8 |  |
| 13 | B7.3 | `SERIALA:DB0003_DBW00076` | DELIVERY CONVEYOR 6 - EXIT SENS    POS.8 |  |
| 14 | B7.4 | `SERIALA:DB0003_DBW00082` | FLIPPER - INFEED SENS    POS.8 |  |
| 15 | B8.2 | `SERIALA:DB0003_DBW00088` | FLIPPER STATION EXIT SENS     POS.9 |  |
| 16 | B9.6 | `SERIALA:DB0003_DBW00094` | PUSHER ROLLER CONVEYOR 9 INFEED SENS      POS.11 |  |
| 17 | B9.7 | `SERIALA:DB0003_DBW00100` | PUSHER ROLLER CONVEYOR 9 PACKET EDGE SENS      POS.11 | only while K47.7 OFF |
| 18 | B10.3 | `SERIALA:DB0003_DBW00106` | PUSHER EXTENDED - PACKET SENS      POS.11 |  |
| 19 | B10.4 | `SERIALA:DB0003_DBW00112` | PIVOT CONVEYOR 10 - INFEED SENS    POS.12 |  |
| 20 | B10.5 | `SERIALA:DB0003_DBW00118` | PIVOT CONVEYOR 10 - FULL SENS    POS.12 |  |
| 21 | B10.6 | `SERIALA:DB0003_DBW00124` | PIVOT CONVEYOR 10 - EXIT MONITOR SENS    POS.12 |  |
| 22 | B10.7 | `SERIALA:DB0003_DBW00130` | CONVEYOR 11 - EXIT SENS    POS.13 L |  |
| 23 | B11.0 | `SERIALA:DB0003_DBW00136` | CONVEYOR 12 - EXIT SENS    POS.14 L |  |
| 24 | B11.1 | `SERIALA:DB0003_DBW00142` | CONVEYOR 13 - SLOW SENS    POS.15 L |  |
| 25 | B12.3 | `SERIALA:DB0003_DBW00148` | LOADER FINGERS  - PACKET AT DELIVERY POSITION     POS.16 |  |
| 26 | B13.0 | `SERIALA:DB0003_DBW00154` | FEEDER - EMPTY SENS      POS.17 |  |
| 27 | B15.4 | `SERIALA:DB0003_DBW00160` | CONVEYOR 21 - EXIT SENS     POS.13 H |  |
| 28 | B15.5 | `SERIALA:DB0003_DBW00166` | CONVEYOR 22 - EXIT SENS     POS.14 H |  |
| 29 | B15.6 | `SERIALA:DB0003_DBW00172` | CONVEYOR 23 - SLOW SENS     POS.15 H |  |
| 30 | B15.7 | `SERIALA:DB0003_DBW00178` | CONVEYOR 23 - EXIT SENS |  |
| 31 | B35.2 | `SERIALA:DB0003_DBW00184` | INK 508 - PACKET INFEED / HEIGHT SENS (B72.0) |  |
| 32 | B35.3 | `SERIALA:DB0003_DBW00190` | ONVEYOR 0 - PACKET INFEED SENS(B72.1) | only while K62.3 ON |
| 33 | B35.4 | `SERIALA:DB0003_DBW00196` | ONVEYOR 0 - PACKET LENGTH SENS(B72.2) | only while K62.3 ON |
| 34 | B11.2 | `SERIALA:DB0003_DBW00202` | CONVEYOR 13 - EXIT SENS |  |

## How to use
1. Press CLEAR COUNTERS at the start of a shift.
2. After some production: a sensor with a counter far above the others has dust,
   bad alignment or a loose cable. Clean / check it, clear, compare the next day.
3. A few counts on a sensor where packets touch or bounce (pusher, turntable) is normal.
