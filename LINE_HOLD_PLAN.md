# LINE HOLD - upstream transfers held when a conveyor has a problem

2026-12-10 - user request + choices:

- **Behaviour:** finish, then hold. Never START a transfer into a conveyor that has a
  problem; a transfer already running into it pauses at once (that conveyor can not
  take the packet). Everything further upstream fills up and waits through the
  existing step handshakes. Resumes by itself when the problem is gone.
- **Triggers:** manual Disable switch (DB1), VFD / motor fault, conveyor fault /
  timeout, service mode.
- **Pivot C10:** HOLD (no automatic re-routing to the other level).

## Principle

One central block computes, every scan, one **OK bit per station** (new DB45
"LINE HOLD DB", new FC "LINE HOLD"). Each upstream FC gets the OK bit of the
conveyor it feeds in two places:

1. the step that STARTS the transfer (no new transfer), and
2. its VFD release during the transfer (running transfer pauses).

The OK bits also go to the NS12 (which station is holding and why).

## Found in the PLC (ALL261210)

- Handshakes exist: C11 -> C12 starts only when C12 is filling (M63.1, not M63.2),
  C12 -> C13 only when C13 is filling (M67.1, not M67.2), C10 transfers only when
  C11 / C21 call it (M59.1 / M79.1).
- **Gap:** the transfer itself (C12 release M63.3 / not M63.4, C10 release M55.5 /
  not M55.6, ...) has NO downstream check. If the downstream conveyor is disabled
  or faults during the transfer, the upstream keeps pushing into a stopped conveyor.
- Disabling C11 / C21 resets its own steps (MW59 / MW79); C12 / C13 do not.
- Service mode of conveyor N already sets the Disable of N-1 (one step up), C2 ... C11 / C21.

## Station OK bits (phase 1 = delivery end)

| Station | OK when |
|---|---|
| C11 | M58.0 power enable (includes Conveyor_11_Disable) AND NOT M4.2 (VFD U48.3) AND NOT low-level service |
| C12 | M62.0 AND NOT M4.3 (VFD U48.6) AND NOT low-level service |
| C13 | M66.0 AND NOT M4.4 (VFD U49.0) AND NOT M66.7 (C13 fault) AND NOT low-level service |
| C21 / C22 / C23 | M78.0 / M82.0 / M86.0, NOT M4.5 / M4.6 / M4.7, C23 NOT M86.7, NOT high-level service |
| Loader | M70.0 feeder power AND M74.0 lift ready AND NOT Loader_Lift_disable AND NOT Loader_Fingers_disable AND NOT M7.0 / M7.1 / M7.2 |

Low-level service = ALL_SERVICE_ENABLE_SW AND CONVEYOR_11_SERVICE_SW AND SERVICE_SW_2_STATUS
(the same switches FC958 / FC962 / FC966 use). High level: CONVEYOR_21_SERVICE_SW.

## Hand-overs to change (phase 1)

| From -> to | Block | Start step | Release during transfer |
|---|---|---|---|
| C10 -> C11 / C21 | FC954 | 11N6 (M55.5) + C11_OK / C21_OK by pivot position | A48.0 transfer branch |
| C11 -> C12 | FC958 | 12N4 (M59.3) + C12_OK | A48.3 transfer branch |
| C12 -> C13 | FC962 | 13N4 (M63.3) + C13_OK | A48.6 transfer branch |
| C21 -> C22 | FC978 | 22N4 + C22_OK | transfer branch |
| C22 -> C23 | FC982 | 23N4 + C23_OK | transfer branch |
| C13 / C23 -> loader | FC966 / FC986 | 14N5 / 24N5 + Loader_OK | delivery branch (already has fingers ready) |

## Phase 2 (later): C0 ... C9

Each hand-over there is different (elevator, collators C3 / C4, flipper C7,
turntable C8, pusher 2 C9): analysed one by one before writing.

## Timeouts (phase 1 area, checked in ALL261210)

Rule: a HOLD must never create a timeout fault or a step reset by itself.

| Timer | Block | Condition (start) | Does | During a hold |
|---|---|---|---|---|
| T55 transfer max 20 s | FC954 C10 | M55.5 AND A48.0 | ends the transfer (11N7) | paused (belt off), restarts on resume |
| T57 conveyor 30 s | FC954 | M55.1 AND A48.0 | resets C10 steps | paused |
| T109 master 1 min | FC954 | A48.0 | resets C10 steps + clearing | paused |
| T116 exit stuck 3 s | FC954 | B10.6 ON | C10 FAULT M54.7, only while the pivot moves | not concerned (pivot does not move during a transfer) |
| **T54 infeed 6 s** | FC954 | M55.2 AND NOT M55.3 (collating) | **C10 FAULT M54.7** | not concerned in phase 1 (C9 -> C10 is phase 2) - **must get the hold in phase 2** |
| T59 / T79 30 s (transfer part) | FC958 / FC978 | M59.3 .. AND A48.3 | ends the transfer | paused |
| **T59 / T79 30 s (filling part)** | FC958 / FC978 | M59.1 AND NOT M59.2 (no motor condition) | resets C11 / C21 steps | **NOT paused**: C11 waiting for a held C10 resets every 30 s -> add "AND C10 not holding" |
| T63 / T83 30 s (transfer part) | FC962 / FC982 | M63.3 .. AND A48.6 | ends the transfer | paused |
| **T63 / T83 30 s (filling part)** | FC962 / FC982 | M63.1 AND NOT M63.2 | resets C12 / C22 steps | **NOT paused** -> add "AND C11 not holding" |
| T66 / T86 30 s | FC966 / FC986 | filling AND A49.0 | resets steps | paused |
| T67 / T87 empty 3 s | FC966 / FC986 | delivery AND B11.2 AND A49.0 | **C13 / C23 FAULT** M66.7 / M86.7 | paused |
| T69 / T89 3 s | FC966 / FC986 | run-on AND A49.0 | next delivery | paused |
| T70 fingers belt 6 s | FC970 | M71.3 AND A51.1 | resets fingers steps | paused |

So: the timers that count while a motor runs pause by themselves (the hold switches
the motor off). Only the "waiting while filling" timers (T59 / T63 / T79 / T83
filling part, T54 in phase 2) need the hold added.

## Phase 1 written 2026-12-11 (ALL261211_LINE_HOLD.AWL)

DB45 "LINE HOLD DB" (NS12: `DB0045_DBX00003.0x`):

| Bit | Meaning |
|---|---|
| DBX0.0 | **Enable** (0 = no effect at all) |
| DBX0.1 / 0.2 / 0.3 | service low / high / loader |
| DBX1.0 ... 1.6 | OK: C11, C12, C13, C21, C22, C23, Loader |
| DBX2.0 ... 2.7 | GO: C10->C11, C10->C21, C11->C12, C12->C13, C21->C22, C22->C23, C13->loader, C23->loader |
| **DBX3.0 ... 3.7** | **HOLD for the NS12**: C10 (C11), C10 (C21), C11, C12, C21, C22, C13 (loader), C23 (loader) |

## v0.2 2026-12-11: service OFF resets the Disables

FC1230 v0.2: falling edge of the SERVICE 1 / 2 / 3 button (HMI_DB.SERVICE_SW_x_STATUS,
edge memories DB45.DBX0.4 / 0.5 / 0.6) resets all Disable switches (DB1) of that
screen. Also when the PLC switches the service off itself (FC1100, 10 s on the main
screen). Independent of DB45.DBX0.0.


## v0.3 (2026-12-12) - FC1230

Test: SERVICE 2 ON (sections C11 / C21 selected) and no Disable -> all OK FALSE, C10 ... C22 held. User: "Service 2 ON, with No Disabled should not stop anything!". The service sections are removed from the OK bits; a station is held only by its Disable (power), VFD fault, C13 / C23 fault or loader not ready. DB45.DBX0.1 / 0.2 / 0.3 still written, info only.

## FC958 / FC978 v0.3 (2026-12-12) - RESYNC loop fix

Test: C10 manual trigger with no packet never stopped (T109 reset every 20 s). Cause: C11 TimeOut T59 reset the steps, the v0.2 RESYNC (C10 transfering here + not filling) re-armed the filling at once, C10 11N6 restarted the transfer after every T55. Fix: RESYNC only with a request latched when C11 / C21 is Disabled during a C10 transfer there (DB45.DBX1.7 C11 / DBX0.7 C21, spare bits). Expected now: as before line hold, the C10 test stops after about 40 s (T55 + T59).

## v1.2 / v0.4 (2026-12-12) - pause on OK, not GO

After FC958 v0.3: C10 stuck (would not service run). The transfer motor paused on GO = next OK + next filling. C11 T59 reset C11 during the C10 transfer -> GO FALSE -> C10 paused forever with M55.5 set (T55 counts only with the belt), and C11 12N2 needs C10 not transfering -> deadlock. Same risk C11->C12, C12->C13, C21->C22, C22->C23. Fix: the running transfer pauses only while the next conveyor is NOT OK (DB45.DBX1.0 / 1.3 for C10, 1.1, 1.2, 1.4, 1.5); start still needs GO. Behaviour after a timeout = as before line hold.

## PHASE 2 (C0 ... C9) - analysis 2026-12-12 (GO given), NO code yet

### Finding: C4 ... C9 already hold natively (pull handshake)
Every sender waits in a "ready to deliver" step until the RECEIVER is in its
"waiting for a packet" step. A Disable resets the receiver's steps, so it never
becomes ready -> the sender waits with its motor off, and its timeouts are reset
while waiting (they count only while filling / transfering with the motor on).

| Hand-over | Sender waits at | Needs receiver step | Sender timeout while waiting |
|---|---|---|---|
| C4 -> C5 | M31.5 full (5N6) | C5 filling M35.1 & /M35.2 (5N7) | none (T32 counts in M31.6 only) |
| C5 -> C6 | M35.2 end reached | C6 filling M39.1 & /M39.2 (6N4) | none (T35 only filling / transfer + belt) |
| C6 -> C7 | M39.3 in position | C7 runs in M43.2 & /M43.3 (7N5) | none (T40 only while filling) |
| C7 -> C8 | M43.7 flip done | C8 home M47.2 & /M47.3 (8N9) | none (T41 only belt on) |
| C8 -> C9 | M47.7 at delivery | C9 run M51.2 & /M51.3 (9N9) | none (T48 only in M48.0) |
| C9 -> C10 | M51.6 in position | C10 M55.0 & /M55.1 & /M55.5 (10N8) | none |

Steps reset by the Disable: C4, C5, C6, C7, C9. NOT reset (frozen): C8 (power
M46.3 gates every step, 9N0 reset needs M46.3) and C10 (Disable stops the belt only).
-> C8 Disabled while waiting at home (M47.2, its usual idle step) still looks
READY: C7 delivers onto the stopped turntable, T44 4 s ends C7 -> packet half
across. So the user's example (disable C8) is NOT clean today.
C5 / C6 / C7 Disabled: clean (steps reset, sender waits).

### Gaps to code (phase 2)
1. Disable DURING a hand-over: the sender keeps pushing on a stopped receiver
   until its exit timeout (C4 T32 20 s, C5 T35 30 s, C6 T38 5 s / T39 5 s,
   C7 T44 4 s, C8 T48 5 s, C9 T51 5 s) then resets -> packet half across.
   Fix (as phase 1): running transfer motor + its timeout pause while the
   receiver is NOT OK.
1b. Receiver "ready" must also need receiver OK: C7 8N9 needs C8 OK (C8 frozen
   ready), C9 10N8 needs C10 OK.
2. C10 Disabled: Conveyor_10_Disable only stops the belt, C10 steps stay "ready"
   -> C9 pushes onto a stopped C10 -> T54 infeed 6 s fault. Fix: pusher 2 FWD
   (10N8) needs C10 OK; T54 paused while C10 not OK.
3. NS12 HOLD signs C4 ... C9 (DB45 new bytes).
4. C0 ... C3 (Service 1: pusher 0, elevator, pusher 1, C1, C2, C3 slat): not read
   yet. Existing "Freeze_Sequence_1 / 2" (catwalk light curtains) already freezes
   motors + soft timers there: reuse the same idea.
5. C5 auto re-sync (M37.2, 13 s run) must not run into a C6 that is not OK.

### Step A (no code): user test
Disable C8 with packets flowing, watch C7 ... C3: which one faults / times out.
Then code only what is needed.

### Phase 2 C4 ... C10 - coded 2026-12-12 (row 7w)
DB45 v0.3 (DBB4 OK C5 ... C10, DBB5 HOLD C4 ... C9), FC1230 v0.4, FC932 v1.8,
FC934 v0.3, FC938 v0.2, FC942 v1.6, FC948 v0.9, FC950 v1.5, FC954 v1.3.
Start of each hand-over needs receiver OK; running transfer pauses while receiver
NOT OK (as phase 1 v0.4). No resync in phase 2: a Disable in the middle of a
hand-over resets the receiver steps (C5, C6, C7, C9), on re-enable the sender
finishes by its own exit timeout as before line hold. C8 / C10 keep their steps
(frozen) and simply continue. C0 ... C3 (Service 1) still to do.
