# NS12 - Disable switches and DISABLED signs

2026-12-10. Source: DB1 "DB UTILITY" in ALL261210 (offsets computed from the DB declaration;
checked against known bits: Pivot_Disable DB1.DBX21.6, Loader_Lift_disable DB1.DBX22.5,
Loader_Fingers_disable DB1.DBX22.6).

One bit per conveyor = the switch AND the sign: the toggle switch writes the bit,
the DISABLED sign (bit lamp / text with display flag) reads the same bit.

| Station | DB1 symbol | Step 7 | CX-Designer |
|---|---|---|---|
| Pusher 0 | "DB UTILITY".Pusher_0_Disable | DB1.DBX20.0 | `DB0001_DBX00020.00` |
| Elevator | "DB UTILITY".Elevator_Disable | DB1.DBX20.1 | `DB0001_DBX00020.01` |
| Pusher 1 | "DB UTILITY".Pusher_1_Disable | DB1.DBX20.2 | `DB0001_DBX00020.02` |
| C1 belt | "DB UTILITY".Conveyor_1_Disable | DB1.DBX20.3 | `DB0001_DBX00020.03` |
| C2 angle | "DB UTILITY".Conveyor_2_Disable | DB1.DBX20.4 | `DB0001_DBX00020.04` |
| C3 slat | "DB UTILITY".Conveyor_3_Disable | DB1.DBX20.5 | `DB0001_DBX00020.05` |
| C4 collator | "DB UTILITY".Conveyor_4_Disable | DB1.DBX20.6 | `DB0001_DBX00020.06` |
| C5 link | "DB UTILITY".Conveyor_5_Disable | DB1.DBX20.7 | `DB0001_DBX00020.07` |
| C6 flip delivery | "DB UTILITY".Conveyor_6_Disable | DB1.DBX21.0 | `DB0001_DBX00021.00` |
| C7 flipper | "DB UTILITY".Conveyor_7_Disable | DB1.DBX21.1 | `DB0001_DBX00021.01` |
| C8 turntable | "DB UTILITY".Conveyor_8_Disable | DB1.DBX21.2 | `DB0001_DBX00021.02` |
| C9 pusher 2 conveyor | "DB UTILITY".Conveyor_9_Disable | DB1.DBX21.3 | `DB0001_DBX00021.03` |
| Pusher 2 | "DB UTILITY".Pusher_2_Disable | DB1.DBX21.4 | `DB0001_DBX00021.04` |
| C10 pivot conveyor | "DB UTILITY".Conveyor_10_Disable | DB1.DBX21.5 | `DB0001_DBX00021.05` |
| Pivot | "DB UTILITY".Pivot_Disable | DB1.DBX21.6 | `DB0001_DBX00021.06` |
| C11 | "DB UTILITY".Conveyor_11_Disable | DB1.DBX21.7 | `DB0001_DBX00021.07` |
| C12 | "DB UTILITY".Conveyor_12_Disable | DB1.DBX22.0 | `DB0001_DBX00022.00` |
| C13 | "DB UTILITY".Conveyor_13_Disable | DB1.DBX22.1 | `DB0001_DBX00022.01` |
| C21 | "DB UTILITY".Conveyor_21_Disable | DB1.DBX22.2 | `DB0001_DBX00022.02` |
| C22 | "DB UTILITY".Conveyor_22_Disable | DB1.DBX22.3 | `DB0001_DBX00022.03` |
| C23 | "DB UTILITY".Conveyor_23_Disable | DB1.DBX22.4 | `DB0001_DBX00022.04` |
| Loader lift | "DB UTILITY".Loader_Lift_disable | DB1.DBX22.5 | `DB0001_DBX00022.05` |
| Loader fingers | "DB UTILITY".Loader_Fingers_disable | DB1.DBX22.6 | `DB0001_DBX00022.06` |

Notes:
- The bits are kept through a CPU STOP / RUN (DB values), not through a DB1 reload.
- Service mode of a conveyor SETS the Disable bit of the conveyor just upstream and RESETS it when
  service ends (C2 ... C11 / C21 service networks). So a sign can also come on from service, and
  leaving service clears a Disable the operator had set on that upstream conveyor.
- Phase 1 LINE HOLD (DB45) will add a separate HOLD bit per station (upstream held because of a
  problem downstream): a second sign colour, addresses given when DB45 is written.
