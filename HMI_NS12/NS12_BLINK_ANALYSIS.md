# NS12 main screen blinking - analysis 2026-12-12

Source: CX-Designer print LINK_508_HMI_261212.rtf (screen 0 "Main", 567 objects).
Object tables (draw order, type, ID, X Y W H, comment, addresses, flicker):
`MAIN_SCREEN_0_OBJECTS_2026-12-12.txt` (screen 0 only, corrected 2026-12-13),
`SCREEN_1_OBJECTS_2026-12-12.txt`, `SCREEN_2_OBJECTS_2026-12-12.txt`.

Symptom (slow motion): screen goes black, elements re-appear one by one, then stable.
More often with more activity (sensors, motors, colours). NOT the MPI load (late
values never blank the screen), NOT DB3 (FC9 not called, DB3 static, read only on
the Sensor Check screen).

## Findings

1. **Rectangle[0307]: full screen (800 x 600 at -1 / -1), filled colour 246 (= the
   screen background colour), Flicker "Use the flicker common setting", Flicker No. 8.**
   Every functional object of the main screen lies on top of it. If flicker No. 8 is
   active, each flicker redraws the whole screen and all objects on top, in order =
   black then objects one by one. It is useless (same colour as the screen
   background). Fix: delete it, or set Flicker Type = "Set a flicker setting for each
   screen" / Flicker Speed (None). Check also Common Setting > Flicker No. 8.
   (Screen 2: Polygon[0083] / [0084] use common flicker No. 5.)

2. **Conveyor status Word Lamps with objects on top** (CORRECTED 2026-12-13: the first
   table mixed Main screen 0 and Service screen 1 - object IDs repeat per screen).
   Main screen 0 only (304 objects, 31 Word Lamps):

| Lamp | Comment | Address | Objects on top |
|---|---|---|---|
| PLW0007 | SLAT CONVEYOR 3 STATUS (194 x 50) | DB12.DBW44 | 21 |
| PLW0021 | LIFT STATUS | DB12.DBW40 | 11 |
| PLW0014 | (C9) | DB12.DBW60 | 11 |
| PLW0022 | CONVEYOR 2 BELT STATUS | DB12.DBW38 | 9 |
| PLW0023 | CONVEYOR 1 STATUS | DB12.DBW36 | 8 |
| PLW0017 | CONVEYOR 7 STATUS | DB12.DBW52 | 7 |
| PLW0005 | TURN TABLE BELT STATUS | DB12.DBW56 | 7 |
| PLW0223 | CONVEYOR 0 STATUS | DB12.DBW30 | 6 |
| PLW0020 | CONVEYOR 4 STATUS | DB12.DBW46 | 5 |

   Only ONE lamp per conveyor on screen 0 for C3 (PLW0007). PLW0075 (C3) is on Service
   screen 1, PLW0026 is on screen 3 (Loader). Same address used twice or more on
   screen 0: DBW42 (C2 rollers, 6 lamps), DBW32 (elevator, 2), DBW56 (C8, 2) - normal.

3. The PLC rewrites the colour words every 100 mS (HMI COMMS) but the NS12 only
   redraws when a value CHANGES: the redraws follow the machine activity, as seen.

## Refresh speed (graphics timing)

Link: NS12 serial port A -> Helmholz SSW7-HMI (700-751-9VK21) -> MPI 187.5 kbit/s.
CX-Designer Host Setting today: SIMATIC S7-300, 3964(R), **38400**, NS MPI 1, PLC MPI 2.
The SSW7-HMI RS232 side supports 4.8 ... 115.2 kbit/s (speed follows the panel).
Test order: 1) delete Rectangle[0307]; 2) Comm. Speed 115200 (fallback 57600, then
38400), short shielded RS232 cable; 3) optional: one compact DB12 block for the Main
screen + a 100 mS poll counter (PLC side, HMI COMMS).

## 2026-12-13 user corrections (Caption export)
Deleted: the hidden Multifunction objects "Call Screen 0...4" on screens 0, 1, 3, 4
(MF0308 / MF0311...0314 etc.). They switched the NS12 screen on a rising edge of
DB12.DBX131.0...131.4 (HMI_DB.SCREEN_CALL_0...4), which the PLC (GENERAL FAULTS)
writes = fault registers 2 / 3+4 / 5. Each fault edge = a screen switch = full redraw
(black, then objects one by one) -> possibly a second blinking cause, now gone. The
NS12 no longer jumps to a section screen on a fault. Also deleted: Loader screen lamps
PLW0110...0113 (C2 / C3 / lift leftovers). Command buttons PBC renumbered.
Check: every screen change must still write the screen No. to DB12.DBW152
(HMI COMMS draws only the graphics of the displayed screen + INIT button).

## 2026-12-14 Comm speed / blink triggers
- SSW7-HMI: 57600 would not connect (back to 38400); **115200 now running** (user, 2026-12-14).
- Blink triggers seen: Main screen when Pusher 1 reaches out (DB12.DBX18.5 ON: pusher reverses,
  ELEVATOR_PACKET_ON resets, C1 starts - many objects stacked at X 27...105 / Y 150...320) and
  Main / Service 2 when the turntable gets home (DB12.DBX17.0 shows / hides the turntable
  objects: Main PLW0005 PL0241 PL0245 PL0246 <-> PLW0243 PL0244 PL0277 (PL0277 = duplicate of
  PL0244); Service 2 PLW0207 PL0206 PL0209 PL0210 <-> PLW0208 PL0194).
- Staggering the DB12 writes by PLC scans does not help (one scan ~20 mS << one NS12 poll);
  fix the overlaps instead: delete Rectangle[0307], PLW0309, PB0051, PL0277, keep numerals
  beside the lamps. Poll period = jump of DB12.DBW174 per refresh x 100 mS.
