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
