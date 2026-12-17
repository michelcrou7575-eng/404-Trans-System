# NS12 alarm list (DB13 "HMI ALARMS", written by FC1220 v1.0)

Address format from the NS12 project: `SERIALA:DB0013_DBXbbbbb.ii`

| # | NS12 address | Group | Text | PLC condition |
|---|---|---|---|---|
| 1 | `SERIALA:DB0013_DBX00000.00` | General | Fuse fault | `A "M 0.4"` |
| 2 | `SERIALA:DB0013_DBX00000.01` | General | Motor protection tripped | `A "M 0.5"` |
| 3 | `SERIALA:DB0013_DBX00000.02` | General | Motor temperature fault | `A "M 0.6"` |
| 4 | `SERIALA:DB0013_DBX00000.03` | General | Compressed air below 5 bar | `A "M 0.7"` |
| 5 | `SERIALA:DB0013_DBX00000.04` | E-Stop | E-STOP desk X120 (HMI box) | `A "M 1.0"` |
| 6 | `SERIALA:DB0013_DBX00000.05` | E-Stop | E-STOP desk X121 (feeder box) | `A "M 1.1"` |
| 7 | `SERIALA:DB0013_DBX00000.06` | E-Stop | E-STOP elevator station | `A "M 1.2"` |
| 8 | `SERIALA:DB0013_DBX00000.07` | E-Stop | E-STOP flipper station | `A "M 1.3"` |
| 9 | `SERIALA:DB0013_DBX00001.00` | Door | Door open - feeder | `A "M 1.5"` |
| 10 | `SERIALA:DB0013_DBX00001.01` | Door | Door open - elevator | `A "M 1.6"` |
| 11 | `SERIALA:DB0013_DBX00001.02` | Door | Door open - flipper | `A "M 1.7"` |
| 12 | `SERIALA:DB0013_DBX00002.00` | Conveyor | C2 angle conveyor fault | `A "M 22.7"` |
| 13 | `SERIALA:DB0013_DBX00002.01` | Conveyor | Elevator rollers (C0) fault | `A "M 30.1"` |
| 14 | `SERIALA:DB0013_DBX00002.02` | Conveyor | Elevator pusher fault | `A "M 30.2"` |
| 15 | `SERIALA:DB0013_DBX00002.03` | Conveyor | Elevator - packet not centered | `A "M 14.7"` |
| 16 | `SERIALA:DB0013_DBX00002.04` | Conveyor | C4 collator fault | `A "M 30.0"` |
| 17 | `SERIALA:DB0013_DBX00002.05` | Conveyor | C4 collator timeout stop | `A "M 30.7"` |
| 18 | `SERIALA:DB0013_DBX00002.06` | Conveyor | C4 infeed obstruction | `A "M 33.7"` |
| 19 | `SERIALA:DB0013_DBX00002.07` | Conveyor | C6 flipper delivery fault | `A "M 38.7"` |
| 20 | `SERIALA:DB0013_DBX00003.00` | Conveyor | Flipper flip obstructed | `A "M 42.7"` |
| 21 | `SERIALA:DB0013_DBX00003.01` | Conveyor | C10 pivot conveyor fault | `A "M 54.7"` |
| 22 | `SERIALA:DB0013_DBX00003.02` | Conveyor | Pivot timeout | `A "M 98.1"` |
| 23 | `SERIALA:DB0013_DBX00003.03` | Conveyor | Pivot / conveyor conflict | `A "M 98.2"` |
| 24 | `SERIALA:DB0013_DBX00003.04` | Conveyor | C13 delivery fault (low) | `A "M 66.7"` |
| 25 | `SERIALA:DB0013_DBX00003.05` | Conveyor | C23 delivery fault (high) | `A "M 86.7"` |
| 26 | `SERIALA:DB0013_DBX00004.00` | Drive | Drive U44.3 fault - C4 | `A "M 3.0"` |
| 27 | `SERIALA:DB0013_DBX00004.01` | Drive | Drive U45.0 fault - C5 | `A "M 3.1"` |
| 28 | `SERIALA:DB0013_DBX00004.02` | Drive | Drive U45.3 fault - C6 | `A "M 3.2"` |
| 29 | `SERIALA:DB0013_DBX00004.03` | Drive | Drive U45.6 fault - C7 flipper conveyor | `A "M 3.3"` |
| 30 | `SERIALA:DB0013_DBX00004.04` | Drive | Drive U46.0 fault - Flipper | `A "M 3.4"` |
| 31 | `SERIALA:DB0013_DBX00004.05` | Drive | Drive U46.4 fault - C8 turntable conveyor | `A "M 3.5"` |
| 32 | `SERIALA:DB0013_DBX00004.06` | Drive | Drive U47.0 fault - Turntable | `A "M 3.6"` |
| 33 | `SERIALA:DB0013_DBX00004.07` | Drive | Drive U47.5 fault - C9 pusher 2 conveyor | `A "M 3.7"` |
| 34 | `SERIALA:DB0013_DBX00005.00` | Drive | Drive U47.6 fault - Pusher 2 | `A "M 4.0"` |
| 35 | `SERIALA:DB0013_DBX00005.01` | Drive | Drive U48.0 fault - C10 | `A "M 4.1"` |
| 36 | `SERIALA:DB0013_DBX00005.02` | Drive | Drive U48.3 fault - C11 | `A "M 4.2"` |
| 37 | `SERIALA:DB0013_DBX00005.03` | Drive | Drive U48.6 fault - C12 | `A "M 4.3"` |
| 38 | `SERIALA:DB0013_DBX00005.04` | Drive | Drive U49.0 fault - C13 | `A "M 4.4"` |
| 39 | `SERIALA:DB0013_DBX00005.05` | Drive | Drive U53.2 fault - C21 | `A "M 4.5"` |
| 40 | `SERIALA:DB0013_DBX00005.06` | Drive | Drive U53.4 fault - C22 | `A "M 4.6"` |
| 41 | `SERIALA:DB0013_DBX00005.07` | Drive | Drive U54.0 fault - C23 | `A "M 4.7"` |
| 42 | `SERIALA:DB0013_DBX00006.00` | Sensor | Sensor Elevator platform infeed B5.1 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 5.1"` |
| 43 | `SERIALA:DB0013_DBX00006.01` | Sensor | Sensor Elevator platform limit B5.2 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 5.2"` |
| 44 | `SERIALA:DB0013_DBX00006.02` | Sensor | Sensor C1 exit B5.4 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 5.4"` |
| 45 | `SERIALA:DB0013_DBX00006.03` | Sensor | Sensor C2 infeed B5.5 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 5.5"` |
| 46 | `SERIALA:DB0013_DBX00006.04` | Sensor | Sensor C2 roller center B6.0 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 6.0"` |
| 47 | `SERIALA:DB0013_DBX00006.05` | Sensor | Sensor C4 infeed B6.7 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 6.7"` |
| 48 | `SERIALA:DB0013_DBX00006.06` | Sensor | Sensor C4 exit B7.0 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 7.0"` |
| 49 | `SERIALA:DB0013_DBX00006.07` | Sensor | Sensor C5 exit B7.1 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 7.1"` |
| 50 | `SERIALA:DB0013_DBX00007.00` | Sensor | Sensor C6 reaching B7.2 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 7.2"` |
| 51 | `SERIALA:DB0013_DBX00007.01` | Sensor | Sensor C6 exit B7.3 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 7.3"` |
| 52 | `SERIALA:DB0013_DBX00007.02` | Sensor | Sensor Flipper infeed B7.4 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 7.4"` |
| 53 | `SERIALA:DB0013_DBX00007.03` | Sensor | Sensor Flipper exit B8.2 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 8.2"` |
| 54 | `SERIALA:DB0013_DBX00007.04` | Sensor | Sensor C9 infeed B9.6 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 9.6"` |
| 55 | `SERIALA:DB0013_DBX00007.05` | Sensor | Sensor C9 packet edge B9.7 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 9.7"` |
| 56 | `SERIALA:DB0013_DBX00007.06` | Sensor | Sensor C10 infeed B10.4 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 10.4"` |
| 57 | `SERIALA:DB0013_DBX00007.07` | Sensor | Sensor C10 full B10.5 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 10.5"` |
| 58 | `SERIALA:DB0013_DBX00008.00` | Sensor | Sensor C11 exit B10.7 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 10.7"` |
| 59 | `SERIALA:DB0013_DBX00008.01` | Sensor | Sensor C12 exit B11.0 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 11.0"` |
| 60 | `SERIALA:DB0013_DBX00008.02` | Sensor | Sensor C13 slow B11.1 ON - line empty (packet left or dirty sensor) | `A #CUE A "B 11.1"` |
| 61 | `SERIALA:DB0013_DBX00008.03` | Sensor | Sensor C1 exit B5.4 OFF - line empty (check sensor / reflector) | `A #CUE AN "B 5.4"` |
| 62 | `SERIALA:DB0013_DBX00008.04` | Sensor | Sensor C9 packet edge B9.7 OFF - line empty (check sensor / reflector) | `A #CUE AN "B 9.7"` |
| 63 | `SERIALA:DB0013_DBX00009.00` | Status | Clearing (F4) active | `A "M 10.0"` |
| 64 | `SERIALA:DB0013_DBX00009.01` | Status | Packets present on C1-C2 / C7-C9 | `A "M 11.7"` |
| 65 | `SERIALA:DB0013_DBX00009.02` | Status | Control voltage OFF - press START | `AN "M 0.3" AN "M 0.2" AN "M 0.1"` |
| 66 | `SERIALA:DB0013_DBX00009.03` | Status | Start ready (10 s) | `A "M 0.2" AN "M 0.3"` |
| 67 | `SERIALA:DB0013_DBX00009.04` | Status | LOADER WAITS C13 - C11/C12/C13 DISABLED (FC1220 v1.2) | `A "M 73.6" AN "M 73.2"` AND C11/12/13 Disable |
| 73 | `SERIALA:DB0013_DBX00001.04` | General | FEEDER LIGHT CURTAIN INTERRUPTED (FC1220 v1.5) | AN E1.4 A M0.3, 1 s (T 25) |
| 72 | `SERIALA:DB0013_DBX00001.03` | General | TRANS-SYSTEM FULL - 2145 WAITS (FC1220 v1.4) | M16.1 AN M16.2 A M0.3, 10 s (T 22) |
| 69 | `SERIALA:DB0013_DBX00008.05` | Elevator | PUSHER 0 WAITS - PACKET ON ELEVATOR PLATFORM (FC1220 v1.3) | (M132.5 or M133.6) AND ELEVATOR_PACKET_ON AND pusher 0 home, 3 s |
| 70 | `SERIALA:DB0013_DBX00008.06` | Elevator | PUSHER 0 BLOCKED - ELEVATOR NOT AT BOTTOM (FC1220 v1.3) | (M132.5 or M133.6) AND P4.0 AND P35.6, 3 s |
| 71 | `SERIALA:DB0013_DBX00008.07` | Elevator | ELEVATOR WAITS - PUSHER 0 NOT CLEAR (FC1220 v1.3) | M15.7 AN M16.1 AND (DB12.DBX21.7 or K62.2), 3 s |
| 68 | `SERIALA:DB0013_DBX00009.05` | Status | LOADER WAITS C23 - C21/C22/C23 DISABLED (FC1220 v1.2) | `A "M 73.7" AN "M 73.4"` AND C21/22/23 Disable |
| 74 | `SERIALA:DB0013_DBX00003.06` | Loader | C13 WAITS - LOADER FINGERS NOT READY (FC1220 v1.6) | M67.3 AN M67.4 A M73.6 AN P11.4 AND fingers not ready, 3 s (T 26) |
| 75 | `SERIALA:DB0013_DBX00003.07` | Loader | C23 WAITS - LOADER FINGERS NOT READY (FC1220 v1.6) | M87.3 AN M87.4 A M73.7 AN P13.2 AND fingers not ready, 3 s (T 27) |
| 76 | `SERIALA:DB0013_DBX00001.05` | Loader | LOADER NOT IN AUTO - PRESS RESET AT FEEDER BOX (FC1220 v1.6) | S2.6 A M74.0 AN M74.2 AND (M67.3 or M87.3), 5 s (T 28) |
| 77 | `SERIALA:DB0013_DBX00001.06` | Sensor | SENSOR FLICKER - SEE SENSOR CHECK (FC9 v0.3) | any DB3 Alarm[n] |
| 78 | `SERIALA:DB0003_DBX00214.00` | Sensor | FLICKER ELEV B5.1 - ELEVATOR PLATFORM INFEED (FC9 v0.3) | DB3 counter B5.1 >= Alarm_Limit (DBW212, 20) |
| 79 | `SERIALA:DB0003_DBX00214.01` | Sensor | FLICKER ELEV B5.2 - ELEVATOR PLATFORM LIMIT (FC9 v0.3) | DB3 counter B5.2 >= Alarm_Limit (DBW212, 20) |
| 80 | `SERIALA:DB0003_DBX00214.02` | Sensor | FLICKER LB1 B5.4 - C1 EXIT (FC9 v0.3) | DB3 counter B5.4 >= Alarm_Limit (DBW212, 20) |
| 81 | `SERIALA:DB0003_DBX00214.03` | Sensor | FLICKER LB2 B5.5 - C2 INFEED (FC9 v0.3) | DB3 counter B5.5 >= Alarm_Limit (DBW212, 20) |
| 82 | `SERIALA:DB0003_DBX00214.04` | Sensor | FLICKER LB3 B6.0 - C2 PRESENCE (FC9 v0.3) | DB3 counter B6.0 >= Alarm_Limit (DBW212, 20) |
| 83 | `SERIALA:DB0003_DBX00214.05` | Sensor | FLICKER LB4 B6.1 - C2 EXIT (FC9 v0.3) | DB3 counter B6.1 >= Alarm_Limit (DBW212, 20) |
| 84 | `SERIALA:DB0003_DBX00214.06` | Sensor | FLICKER LB5 B6.2 - C3 INFEED (FC9 v0.3) | DB3 counter B6.2 >= Alarm_Limit (DBW212, 20) |
| 85 | `SERIALA:DB0003_DBX00214.07` | Sensor | FLICKER LB6 B6.4 - C3 EXIT (FC9 v0.3) | DB3 counter B6.4 >= Alarm_Limit (DBW212, 20) |
| 86 | `SERIALA:DB0003_DBX00215.00` | Sensor | FLICKER LB7 B6.7 - C4 INFEED (FC9 v0.3) | DB3 counter B6.7 >= Alarm_Limit (DBW212, 20) |
| 87 | `SERIALA:DB0003_DBX00215.01` | Sensor | FLICKER LB8 B7.0 - C4 EXIT (FC9 v0.3) | DB3 counter B7.0 >= Alarm_Limit (DBW212, 20) |
| 88 | `SERIALA:DB0003_DBX00215.02` | Sensor | FLICKER LB9 B7.1 - C5 EXIT (FC9 v0.3) | DB3 counter B7.1 >= Alarm_Limit (DBW212, 20) |
| 89 | `SERIALA:DB0003_DBX00215.03` | Sensor | FLICKER LB10 B7.2 - C6 SLOW (FC9 v0.3) | DB3 counter B7.2 >= Alarm_Limit (DBW212, 20) |
| 90 | `SERIALA:DB0003_DBX00215.04` | Sensor | FLICKER LB11 B7.3 - C6 EXIT (FC9 v0.3) | DB3 counter B7.3 >= Alarm_Limit (DBW212, 20) |
| 91 | `SERIALA:DB0003_DBX00215.05` | Sensor | FLICKER LB12 B7.4 - FLIPPER INFEED (FC9 v0.3) | DB3 counter B7.4 >= Alarm_Limit (DBW212, 20) |
| 92 | `SERIALA:DB0003_DBX00215.06` | Sensor | FLICKER LB13 B8.2 - FLIPPER EXIT (FC9 v0.3) | DB3 counter B8.2 >= Alarm_Limit (DBW212, 20) |
| 93 | `SERIALA:DB0003_DBX00215.07` | Sensor | FLICKER LB14 B9.6 - C9 INFEED (FC9 v0.3) | DB3 counter B9.6 >= Alarm_Limit (DBW212, 20) |
| 94 | `SERIALA:DB0003_DBX00216.00` | Sensor | FLICKER LB15 B9.7 - C9 PACKET (FC9 v0.3) | DB3 counter B9.7 >= Alarm_Limit (DBW212, 20) |
| 95 | `SERIALA:DB0003_DBX00216.01` | Sensor | FLICKER LB16 B10.3 - C10 START (FC9 v0.3) | DB3 counter B10.3 >= Alarm_Limit (DBW212, 20) |
| 96 | `SERIALA:DB0003_DBX00216.02` | Sensor | FLICKER LB17 B10.4 - C10 INFEED (FC9 v0.3) | DB3 counter B10.4 >= Alarm_Limit (DBW212, 20) |
| 97 | `SERIALA:DB0003_DBX00216.03` | Sensor | FLICKER LB18 B10.5 - C10 FULL (FC9 v0.3) | DB3 counter B10.5 >= Alarm_Limit (DBW212, 20) |
| 98 | `SERIALA:DB0003_DBX00216.04` | Sensor | FLICKER LB19 B10.6 - C10 EXIT (FC9 v0.3) | DB3 counter B10.6 >= Alarm_Limit (DBW212, 20) |
| 99 | `SERIALA:DB0003_DBX00216.05` | Sensor | FLICKER LB20 B10.7 - C11 EXIT (FC9 v0.3) | DB3 counter B10.7 >= Alarm_Limit (DBW212, 20) |
| 100 | `SERIALA:DB0003_DBX00216.06` | Sensor | FLICKER LB21 B11.0 - C12 EXIT (FC9 v0.3) | DB3 counter B11.0 >= Alarm_Limit (DBW212, 20) |
| 101 | `SERIALA:DB0003_DBX00216.07` | Sensor | FLICKER LB22 B11.1 - C13 SLOW (FC9 v0.3) | DB3 counter B11.1 >= Alarm_Limit (DBW212, 20) |
| 102 | `SERIALA:DB0003_DBX00217.00` | Sensor | FLICKER LB24 B12.3 - FINGERS DELIVERY (FC9 v0.3) | DB3 counter B12.3 >= Alarm_Limit (DBW212, 20) |
| 103 | `SERIALA:DB0003_DBX00217.01` | Sensor | FLICKER LB25 B13.0 - LOADER EMPTY (FC9 v0.3) | DB3 counter B13.0 >= Alarm_Limit (DBW212, 20) |
| 104 | `SERIALA:DB0003_DBX00217.02` | Sensor | FLICKER LB26 B15.4 - C21 EXIT (FC9 v0.3) | DB3 counter B15.4 >= Alarm_Limit (DBW212, 20) |
| 105 | `SERIALA:DB0003_DBX00217.03` | Sensor | FLICKER LB27 B15.5 - C22 EXIT (FC9 v0.3) | DB3 counter B15.5 >= Alarm_Limit (DBW212, 20) |
| 106 | `SERIALA:DB0003_DBX00217.04` | Sensor | FLICKER LB28 B15.6 - C23 SLOW (FC9 v0.3) | DB3 counter B15.6 >= Alarm_Limit (DBW212, 20) |
| 107 | `SERIALA:DB0003_DBX00217.05` | Sensor | FLICKER LB29 B15.7 - C23 EXIT (FC9 v0.3) | DB3 counter B15.7 >= Alarm_Limit (DBW212, 20) |
| 108 | `SERIALA:DB0003_DBX00217.06` | Sensor | FLICKER LB30 B35.2 - C0 INFEED (FC9 v0.3) | DB3 counter B35.2 >= Alarm_Limit (DBW212, 20) |
| 109 | `SERIALA:DB0003_DBX00217.07` | Sensor | FLICKER LB31 B35.3 - C0 EXIT (FC9 v0.3) | DB3 counter B35.3 >= Alarm_Limit (DBW212, 20) |
| 110 | `SERIALA:DB0003_DBX00218.00` | Sensor | FLICKER LB32 B35.4 - C0 LENGTH (FC9 v0.3) | DB3 counter B35.4 >= Alarm_Limit (DBW212, 20) |
| 111 | `SERIALA:DB0003_DBX00218.01` | Sensor | FLICKER LB23 B11.2 - C13 EXIT (FC9 v0.3) | DB3 counter B11.2 >= Alarm_Limit (DBW212, 20) |
| 112 | `SERIALA:DB0003_DBX00364.00` | Sensor | FLICKER PROX1 P4.0 - ELEVATOR BOTTOM (FC9 v0.4) | DB3 counter prox 1 >= Alarm_Limit |
| 113 | `SERIALA:DB0003_DBX00364.01` | Sensor | FLICKER PROX2 P4.1 - ELEVATOR SLOW BOTTOM (FC9 v0.4) | DB3 counter prox 2 >= Alarm_Limit |
| 114 | `SERIALA:DB0003_DBX00364.02` | Sensor | FLICKER PROX3 P4.2 - ELEVATOR SLOW TOP (FC9 v0.4) | DB3 counter prox 3 >= Alarm_Limit |
| 115 | `SERIALA:DB0003_DBX00364.03` | Sensor | FLICKER PROX4 P4.3 - ELEVATOR TOP (FC9 v0.4) | DB3 counter prox 4 >= Alarm_Limit |
| 116 | `SERIALA:DB0003_DBX00364.04` | Sensor | FLICKER PROX5 P4.4 - PUSHER 1 HOME (FC9 v0.4) | DB3 counter prox 5 >= Alarm_Limit |
| 117 | `SERIALA:DB0003_DBX00364.05` | Sensor | FLICKER PROX6 P4.5 - PUSHER 1 LIMIT (FC9 v0.4) | DB3 counter prox 6 >= Alarm_Limit |
| 118 | `SERIALA:DB0003_DBX00364.06` | Sensor | FLICKER PROX7 P8.0 - FLIPPER FINGERS RIGHT (FC9 v0.4) | DB3 counter prox 7 >= Alarm_Limit |
| 119 | `SERIALA:DB0003_DBX00364.07` | Sensor | FLICKER PROX8 P8.1 - FLIPPER FINGERS LEFT (FC9 v0.4) | DB3 counter prox 8 >= Alarm_Limit |
| 120 | `SERIALA:DB0003_DBX00365.00` | Sensor | FLICKER PROX9 P8.5 - TURNTABLE INFEED SLOW (FC9 v0.4) | DB3 counter prox 9 >= Alarm_Limit |
| 121 | `SERIALA:DB0003_DBX00365.01` | Sensor | FLICKER PROX10 P8.6 - TURNTABLE INFEED STOP (FC9 v0.4) | DB3 counter prox 10 >= Alarm_Limit |
| 122 | `SERIALA:DB0003_DBX00365.02` | Sensor | FLICKER PROX11 P9.2 - TURNTABLE EXIT SLOW (FC9 v0.4) | DB3 counter prox 11 >= Alarm_Limit |
| 123 | `SERIALA:DB0003_DBX00365.03` | Sensor | FLICKER PROX12 P9.3 - TURNTABLE EXIT STOP (FC9 v0.4) | DB3 counter prox 12 >= Alarm_Limit |
| 124 | `SERIALA:DB0003_DBX00365.04` | Sensor | FLICKER PROX13 P10.0 - PUSHER 2 RETRACTED (FC9 v0.4) | DB3 counter prox 13 >= Alarm_Limit |
| 125 | `SERIALA:DB0003_DBX00365.05` | Sensor | FLICKER PROX14 P10.1 - PUSHER 2 EXTENDED (FC9 v0.4) | DB3 counter prox 14 >= Alarm_Limit |
| 126 | `SERIALA:DB0003_DBX00365.06` | Sensor | FLICKER PROX15 P15.0 - PIVOT HIGH (FC9 v0.4) | DB3 counter prox 15 >= Alarm_Limit |
| 127 | `SERIALA:DB0003_DBX00365.07` | Sensor | FLICKER PROX16 P15.1 - PIVOT LOW (FC9 v0.4) | DB3 counter prox 16 >= Alarm_Limit |
| 128 | `SERIALA:DB0003_DBX00366.00` | Sensor | FLICKER PROX17 P13.2 - LOADER HIGH LEVEL STOP (FC9 v0.4) | DB3 counter prox 17 >= Alarm_Limit |
| 129 | `SERIALA:DB0003_DBX00366.01` | Sensor | FLICKER PROX18 P13.1 - LOADER HIGH LEVEL SLOW (FC9 v0.4) | DB3 counter prox 18 >= Alarm_Limit |
| 130 | `SERIALA:DB0003_DBX00366.02` | Sensor | FLICKER PROX19 P11.4 - LOADER LOW LEVEL STOP (FC9 v0.4) | DB3 counter prox 19 >= Alarm_Limit |
| 131 | `SERIALA:DB0003_DBX00366.03` | Sensor | FLICKER PROX20 P11.5 - LOADER LOW LEVEL SLOW (FC9 v0.4) | DB3 counter prox 20 >= Alarm_Limit |
| 132 | `SERIALA:DB0003_DBX00366.04` | Sensor | FLICKER PROX21 P11.6 - LOADER BOTTOM SLOW (FC9 v0.4) | DB3 counter prox 21 >= Alarm_Limit |
| 133 | `SERIALA:DB0003_DBX00366.05` | Sensor | FLICKER PROX22 P11.7 - LOADER BOTTOM STOP (FC9 v0.4) | DB3 counter prox 22 >= Alarm_Limit |
| 134 | `SERIALA:DB0003_DBX00366.06` | Sensor | FLICKER PROX23 P12.0 - FINGERS RETRACTED (FC9 v0.4) | DB3 counter prox 23 >= Alarm_Limit |
| 135 | `SERIALA:DB0003_DBX00366.07` | Sensor | FLICKER PROX24 P12.1 - FINGERS EXTENDED (FC9 v0.4) | DB3 counter prox 24 >= Alarm_Limit |

## Import file
`Alarm_DB13_66_v1.0.csv` (UTF-16, CRLF, same format as the CX-Designer export `Alarm_sample_1_row.csv`): all 66 alarms with the settings of the sample row (priority 1, high alarm, rising edge, history ON, no screen switch). Texts in capitals, max 46 characters. Sensor texts shortened: `B5.1 ON, LINE EMPTY - ELEVATOR PLATFORM INFEED`.


## Added 2026-12-03
`Alarm_DB13_add_9.4_9.5.csv`: alarms 67 / 68 only (same format), import in CX-Designer after the 66.
`Alarm_DB13_add_8.5_8.7.csv`: alarms 69 / 70 / 71 (same format).
`Alarm_DB13_add_1.3.csv`: alarm 72 (TS full).
`Alarm_DB13_add_1.4.csv`: alarm 73 (feeder light curtain).
`Alarm_DB13_add_3.6_3.7_1.5.csv`: alarms 74 / 75 / 76 (loader, FC1220 v1.6).
`Alarm_SensorCheck_DB3_DB13_1.6.csv`: alarms 77...135 (sensor check, FC9 v0.4 / DB3 v0.4): 1 summary in DB13 + 34 light barriers + 24 proxes in DB3.
| 136 | `SERIALA:DB0013_DBX00001.07` | Fault | PUSHER 2 NOT MOVING - CHECK CONTACTOR (FC950 v1.9 / FC1220 v1.9) | K47.6 ON 5 s (T35) AND P10.0 = 0 (still home) -> M50.2, reset M9.1 |
