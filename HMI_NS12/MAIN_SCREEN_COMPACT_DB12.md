# NS12 Main screen - compact DB12 block (HMI COMMS FC1200 v0.7)

Goal: the Main screen reads only DB12 (+ DB13 alarm bar), fewer MPI requests.
The PLC copies every 100 mS (no DB12 reload, spare addresses only).

## Re-point these Main screen objects (CX-Designer, Display address only)

| Object | Comment | Old address | NEW address |
|---|---|---|---|
| PL0249 | Disable - Pusher 0 | DB0001_DBX00020.00 | `DB0012_DBX00176.00` |
| PL0256 | Disable - Elevator | DB0001_DBX00020.01 | `DB0012_DBX00176.01` |
| PL0260 | Disable - Pusher 1 | DB0001_DBX00020.02 | `DB0012_DBX00176.02` |
| PL0263 | Disable - Conveyor 1 | DB0001_DBX00020.03 | `DB0012_DBX00176.03` |
| PL0261 | Disable - Conveyor 2 | DB0001_DBX00020.04 | `DB0012_DBX00176.04` |
| PL0262 | Disable - Conveyor 3 | DB0001_DBX00020.05 | `DB0012_DBX00176.05` |
| PL0267 | Disable - Conveyor 4 | DB0001_DBX00020.06 | `DB0012_DBX00176.06` |
| PL0259 | (address field) | DB0030_DBW00020 | `DB0012_DBW00134` |
| LBL0142 | label | DB0015_DBW00000 | `DB0012_DBW00148` |

The ON/OFF Disable switches keep their WRITE address DB0001_DBX000xx.x (a write is
sent only when pressed).

## All copies (for new DISABLED / HOLD signs on any screen)

| DB12 | Copy of | Content |
|---|---|---|
| DBX176.0 ... 176.7 | DB1.DBX20.0 ... 20.7 | Disable Pusher 0, Elevator, Pusher 1, C1, C2, C3, C4, C5 |
| DBX177.0 ... 177.7 | DB1.DBX21.0 ... 21.7 | Disable C6, C7, C8, C9, Pusher 2, C10, Pivot, C11 |
| DBX178.0 ... 178.6 | DB1.DBX22.0 ... 22.6 | Disable C12, C13, C21, C22, C23, Loader lift, Loader fingers |
| DBX132.0 ... 132.7 | DB45.DBX3.0 ... 3.7 | HOLD C10 (C11), C10 (C21), C11, C12, C21, C22, C13, C23 |
| DBX133.0 ... 133.5 | DB45.DBX5.0 ... 5.5 | HOLD C4, C5, C6, C7, C8, C9 |
| DBW134 | DB30.DBW20 | C10 packet width mm |
| DBW148 | DB15.DBW0 | Packet position DB first word |
| **DBW174** | counter | **POLL counter** +1 every 100 mS (0 ... 9999) |

## Poll counter test
Put a Numeral Display on `DB0012_DBW00174` (UINT, 4 digits). Watch the jumps: a jump
of 3 = the NS12 reads this screen every ~300 mS. Compare before / after 115200.

## Conveyor colours HOLD / DISABLED (HMI COMMS FC1200 v0.8)

Every conveyor colour word now also carries the line state:
**7 = HOLD (orange)**, **8 = DISABLED (black)**. Priority: fault 5 > DISABLED > HOLD > as before.
In CX-Designer, on every Word Lamp below: **Color8 (Value7) = orange, Color9 (Value8) = black.**
The separate interdiction / HOLD signs are then optional.

| Colour word | Address | Conveyor | DISABLED from | HOLD from |
|---|---|---|---|---|
| ELEVATOR_COLOR_WORD | DB0012_DBW00032 | Elevator | DB1.DBX20.1 | - |
| CONV_1_COLOR_WORD | DB0012_DBW00036 | C1 | DB1.DBX20.3 | - |
| CONV_2_BELT_COLOR_WORD | DB0012_DBW00038 | C2 belt | DB1.DBX20.4 | - |
| LIFT_ROLLER_2_COLOR_WORD | DB0012_DBW00040 | C2 lift | DB1.DBX20.4 | - |
| CONV_2_ROLLER_COLOR_WORD | DB0012_DBW00042 | C2 rollers | DB1.DBX20.4 | - |
| CONV_3_COLOR_WORD | DB0012_DBW00044 | C3 slat | DB1.DBX20.5 | - |
| CONV_4_COLOR_WORD | DB0012_DBW00046 | C4 | DB1.DBX20.6 | DB45.DBX5.0 |
| CONV_5_COLOR_WORD | DB0012_DBW00048 | C5 | DB1.DBX20.7 | DB45.DBX5.1 |
| CONV_6_COLOR_WORD | DB0012_DBW00050 | C6 | DB1.DBX21.0 | DB45.DBX5.2 |
| CONV_7_COLOR_WORD | DB0012_DBW00052 | C7 flipper belt | DB1.DBX21.1 | DB45.DBX5.3 |
| CONV_8_COLOR_WORD | DB0012_DBW00056 | C8 turntable belt | DB1.DBX21.2 | DB45.DBX5.4 |
| CONV_9_COLOR_WORD | DB0012_DBW00060 | C9 | DB1.DBX21.3 | DB45.DBX5.5 |
| CONV_10_COLOR_WORD | DB0012_DBW00064 | C10 | DB1.DBX21.5 | DB45.DBX3.0 or 3.1 |
| CONV_11_COLOR_WORD | DB0012_DBW00066 | C11 | DB1.DBX21.7 | DB45.DBX3.2 |
| CONV_12_COLOR_WORD | DB0012_DBW00068 | C12 | DB1.DBX22.0 | DB45.DBX3.3 |
| CONV_13_COLOR_WORD | DB0012_DBW00070 | C13 | DB1.DBX22.1 | DB45.DBX3.6 |
| CONV_21_COLOR_WORD | DB0012_DBW00072 | C21 | DB1.DBX22.2 | DB45.DBX3.4 |
| CONV_22_COLOR_WORD | DB0012_DBW00074 | C22 | DB1.DBX22.3 | DB45.DBX3.5 |
| CONV_23_COLOR_WORD | DB0012_DBW00076 | C23 | DB1.DBX22.4 | DB45.DBX3.7 |
| LOADER_LIFT_COLOR_WORD | DB0012_DBW00078 | Loader lift | DB1.DBX22.5 | - |

C0 (DBW30) unchanged (no C0 Disable). Pushers / flipper turn / turntable turn have no
colour word on the NS12: keep their own sign if wanted.
