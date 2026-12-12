# NS12 main screen blinking - analysis 2026-12-12

Source: CX-Designer print LINK_508_HMI_261212.rtf (screen 0 "Main", 567 objects).
Object table (draw order, type, ID, X Y W H, comment, addresses, flicker):
`MAIN_SCREEN_0_OBJECTS_2026-12-12.txt`.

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

2. **Conveyor status Word Lamps (colour words DB12.DBW30 ... DBW120) with many objects
   on top.** When a lamp changes colour (motor start / stop), the NS12 redraws it and
   every object overlapping it in front: 102 of 181 lamps have 3 or more objects on top.
   Worst:

| Lamp | Comment | Address | Objects on top |
|---|---|---|---|
| PLW0007 | SLAT CONVEYOR 3 STATUS (194 x 50) | DB12.DBW44 | 53 |
| PLW0075 | SLAT CONVEYOR 3 STATUS | DB12.DBW44 | 25 |
| PLW0160 | CONVEYOR 12 STATUS | DB12.DBW68 | 23 |
| PLW0017 | CONVEYOR 7 STATUS | DB12.DBW52 | 23 |
| PLW0026 | SLAT CONVEYOR 3 STATUS | DB12.DBW44 | 20 |
| PLW0023 / PLW0065 | CONVEYOR 1 STATUS | DB12.DBW36 | 20 / 15 |
| PLW0021 | LIFT STATUS | DB12.DBW40 | 20 |
| PLW0020 | CONVEYOR 4 STATUS | DB12.DBW46 | 20 |
| PLW0304 / PLW0005 | TURN TABLE BELT STATUS | DB12.DBW120 / 56 | 17 / 11 |
| PLW0022 | CONVEYOR 2 BELT STATUS | DB12.DBW38 | 17 |
| PLW0014 | (C9) | DB12.DBW60 | 16 |

   Fix (per lamp): make it smaller so only the belt is coloured, or move the
   objects on top (numbers, LB circles, packet count displays) beside it. Simple test:
   delete Rectangle[0307] first, then watch; then the slat C3 lamps.

3. The PLC rewrites the colour words every 100 mS (HMI COMMS) but the NS12 only
   redraws when a value CHANGES: the redraws follow the machine activity, as seen.

## Refresh speed (graphics timing)

Link: NS12 serial port A -> Helmholz SSW7-HMI (700-751-9VK21) -> MPI 187.5 kbit/s.
CX-Designer Host Setting today: SIMATIC S7-300, 3964(R), **38400**, NS MPI 1, PLC MPI 2.
The SSW7-HMI RS232 side supports 4.8 ... 115.2 kbit/s (speed follows the panel).
Test order: 1) delete Rectangle[0307]; 2) Comm. Speed 115200 (fallback 57600, then
38400), short shielded RS232 cable; 3) optional: one compact DB12 block for the Main
screen + a 100 mS poll counter (PLC side, HMI COMMS).
