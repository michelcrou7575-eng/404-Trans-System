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
