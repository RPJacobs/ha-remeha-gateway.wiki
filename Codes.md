# PCU-03 P5 · status and event dictionaries

Keep unknown codes as numbers. The same number has different meanings across tables. Use status and substatus together. Check the current flags before interpreting a historical event. These labels follow the English language file of Smart Service 4.4.8.

The XML uses 999 as a lookup fallback. It cannot appear in a one-byte field. A value of 255 has its own meaning in the event dictionaries.

## Status · sample 40

| Code | Meaning |
| --- | --- |
| 0 | Standby |
| 1 | Boiler start |
| 2 | Burner start |
| 3 | Burning CH |
| 4 | Burning DHW |
| 5 | Burner stop |
| 6 | Boiler stop |
| 7 | - |
| 8 | Controlled stop |
| 9 | Blocking mode |
| 10 | Locking mode |
| 11 | Chimney mode L |
| 12 | Chimney mode h |
| 13 | Chimney mode H |
| 14 | - |
| 15 | Manual-heatdemand |
| 16 | Boiler-frost-protection |
| 17 | De-airation |
| 999 | Unknown State |

## Substatus · sample 43

| Code | Meaning |
| --- | --- |
| 0 | Standby |
| 1 | Anti-cycling |
| 2 | Open hydraulic valve |
| 3 | Pump start |
| 4 | Wait for burner start |
| 10 | Open external gas valve |
| 11 | Fan to fluegasvalve speed |
| 12 | Open fluegasvalve |
| 13 | Pre-purge |
| 14 | Wait for release |
| 15 | Burner start |
| 16 | VPS test |
| 17 | Pre-ignition |
| 18 | Ignition |
| 19 | Flame check |
| 20 | Interpurge |
| 30 | Normal internal setpoint |
| 31 | Limited internal setpoint |
| 32 | Normal power control |
| 33 | Gradient control level 1 |
| 34 | Gradient control level 2 |
| 35 | Gradient control level 3 |
| 36 | Flame protection |
| 37 | Stabilization time |
| 38 | Cold start |
| 39 | Limited power Tfg  |
| 40 | Burner stop |
| 41 | Post purge |
| 42 | Fan to fluegasvalve speed |
| 43 | Close fluegasvalve |
| 44 | Stop fan |
| 45 | Close external gas valve |
| 60 | Pump post running |
| 61 | Pump stop |
| 62 | Close hydraulic valve |
| 63 | Start anti-cycle timer |
| 999 | Unknown Sub-State |
| 255 | Reset wait time |

## Lockout E · sample 41

| Code | Meaning |
| --- | --- |
| 0 | PSU not connected (Locking 0) |
| 1 | SU parameter fault (Locking 1) |
| 2 | 02:T Flow closed |
| 3 | 03:T Flow open |
| 4 | 04:T Flow < min. |
| 5 | 05:T Flow > max. |
| 6 | T Return closed (Locking 6) |
| 7 | T Return open (Locking 7) |
| 8 | T Return < min. (Locking 8) |
| 9 | T Return > max. (Locking 9) |
| 10 | dT(Flow,Return) > max. |
| 11 | dT(Return,Flow) > max. |
| 12 | STB activated (Locking 12) |
| 14 | 5x Unsuccessful start (Locking 14) |
| 16 | False flame (Locking 16) |
| 17 | SU Gasvalve driver error (Locking 17) |
| 34 | Fan out of control range (Locking 34) |
| 35 | Return over Flow temp. (Locking 35) |
| 36 | 5x Flame loss (Locking 36) |
| 37 | SU communication (Locking 37) |
| 38 | SCU-S communication (Locking 38) |
| 39 | BL input as lockout (Locking 39) |
| 40 | - (Locking 40) |
| 999 | Unknown locking code |
| 255 | No locking |

## Blocking b · sample 42

| Code | Meaning |
| --- | --- |
| 0 | PCU parameter fault (Blocking 0) |
| 1 | T Flow > max.(Blocking 1) |
| 2 | dT/s Flow > max. (Blocking 2) |
| 7 | dT(Flow,Return) > max.(Blocking 7) |
| 8 | No release signal(Blocking 8) |
| 9 | L-N swept(Blocking 9) |
| 10 | Blocking signal ex frost(Blocking 10) |
| 11 | Blocking signal inc frost(Blocking 11) |
| 13 | SCU communication(Blocking 13) |
| 14 | Min. water pressure(Blocking 14) |
| 15 | Min. gas pressure(Blocking 15) |
| 16 | Ident. SU mismatch(Blocking 16) |
| 17 | Ident. dF/dU table error(Blocking 17) |
| 18 | Ident. PSU mismatch(Blocking 18) |
| 19 | Ident. dF/dU needed(Blocking 19) |
| 20 | Identification running(Blocking 20) |
| 21 | SU communications lost(Blocking 21) |
| 22 | Flame lost(Blocking 22) |
| 25 | Internal SU error(Blocking 25) |
| 26 | Calorifier sensor error(Blocking 26) |
| 27 | DHW in sensor error(Blocking 27) |
| 999 | Unknown blocking code |
| 255 | No blocking |
