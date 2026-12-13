# Service data · counters and event history

The extended service reader runs for the reference Calenta signature. After the first healthy parameter backup it schedules a read roughly every 900 seconds. A change to the live lockout or blocking code requests an earlier refresh after about 8 seconds. Foreground operations and status polls take priority. Do not mix partially refreshed records with older counters.

## Block plan

Block numbers in this paragraph are decimal. Read 16 and verify its first eight bytes against the current identity. Use the first 11 bytes as `id`. Concatenate all 16 data bytes of block 28 with the first six of block 29 as `counts`. For blockings read up to 16 slots from 32, for lockouts up to 16 from 48. Each slot contains 16 bytes. The two counts come from id[8] and id[9]. For a count n read exactly min(n,16) records in physical order. To display newest first, select (n−1−i) mod 16 for i from zero through min(n,16)−1. For example, n=18 starts with slots 1, 0, 15, 14.

The MQTT service object wraps a data object containing hex strings `id`, `counts` and arrays of hex strings `b`, `e`. Check the session and revision against the corresponding snapshot. Reject missing slots, all-FF counter blocks and all-FF records. A total count in the identity can exceed the number of records retained.

## Counter block

Each number is an unsigned **big-endian** word. Decode the 22-byte concatenation using `struct.unpack(">11H", counts)` in Python. Apply the multiplier once. The counters have coarse resolution. A drop can indicate rollover or a device change. Do not report a negative usage delta or assume a reset.

| Offset | Field | Decode |
| --- | --- | --- |
| 0 | Hours run pump CH+DHW | (A.1 + B.0) x 2 |
| 2 | Hours run 3-way valve DHW | (A.1 + B.0) x 2 |
| 4 | Hours run CH+DHW | (A.1 + B.0) x 2 |
| 6 | Hours run DHW | (A.1 + B.0) x 1 |
| 8 | Power supply available hrs | (A.1 + B.0) x 2 |
| 10 | Pump starts CH+DHW | (A.1 + B.0) x 8 |
| 12 | Number of 3way valve cycles  | (A.1 + B.0) x 8 |
| 14 | Burner starts DHW | (A.1 + B.0) x 8 |
| 16 | Total Burner starts CH+DHW | (A.1 + B.0) x 8 |
| 18 | Failed burner starts | (A.1 + B.0) x 1 |
| 20 | Number of flame loss | (A.1 + B.0) x 1 |

## One blocking or lockout record

Both formats use the following layout. The first byte indexes a different [[Codes]] table for each record type. Report 0x80 as unavailable for signed one-byte temperatures. The reference decoder also treats outside value 0xB9 and pressure 0xFF as unavailable. Two-byte record fields are big-endian. Operating hours are relative to the appliance, not a calendar timestamp.

| Offset | Field | Decode | Unit |
| --- | --- | --- | --- |
| 0 | Error code | A | — |
| 1 | Number | A | — |
| 2 | Operating hours | (A.1 + B.0) x 2 | Hrs |
| 4 | State | A | — |
| 5 | Sub-State | A | — |
| 6 | Flow temp. | sgn(A) | °C |
| 7 | Return temp. | sgn(A) | °C |
| 8 | Calorifier temp. | sgn(A) | °C |
| 9 | Outside temp. | sgn(A) | °C |
| 10 | Internal setpoint | sgn(A) | °C |
| 11 | Ionisation current | A x 0.1 | uA |
| 12 | Fan speed | A.1 + B.0 | Rpm |
| 14 | Hydr pressure | A x 0.1 | bar |
| 15 | Actual power | A | % |

## Synthetic record

`05 02 00 64 03 01 2D 21 38 FB 32 58 0B B8 12 28` means code 5, count 2, 200 operating hours, status 3, substatus 1, flow 45 °C, return 33 °C, cylinder 56 °C, outside −5 °C, internal target 50 °C, 8.8 µA, 3000 rpm, 1.8 bar and 40% power. This is a decoder test, not a real fault report.

## Identification metadata

The XML lists multiple groups with overlapping offsets. Offsets below are local to the app group. Only the leading 11 bytes of group 1 are used for service data here. Never read a serial number from a 16-byte reply at offset 32. The additional group layouts do not imply a known block address.

| Group | Offset | Field | XML decoder |
| --- | --- | --- | --- |
| 1 | 48 | Boiler name | field |
| 1 | 1 | dF-code | A |
| 1 | 2 | dU-code | A |
| 1 | 32 | Serial number | field |
| 1 | 5 | Software version | field |
| 1 | 6 | Parameter version | field |
| 1 | 7 | Parameter type | A |
| 1 | 10 | Next Service code | A |
| 2 | 0 | Device type | A |
| 2 | 11 | Serial number | field |
| 2 | 1 | Software version | field |
| 2 | 2 | Parameter version | field |
| 2 | 3 | Parameter type | A |
| 2 | 4 | Operating hours | (A.1 + B.0) x 2 |
| 2 | 6 | Connected SU type | A |
| 2 | 7 | Connected PSU type | A |
| 2 | 8 | Last blocking code | A |
| 2 | 9 | Last locking code | A |
| 2 | 10 | — | A |
| 3 | 0 | Device type | A |
| 3 | 11 | Serial number | field |
| 3 | 1 | Software version | field |
| 3 | 2 | Parameter version | field |
| 3 | 3 | Parameter type | A |
| 3 | 4 | Operating hours | (A.1 + B.0) x 8 |
| 3 | 6 | Connected PCU type | A |
| 3 | 7 | Connected PSU type | A |
| 3 | 8 | Last blocking code | A |
| 3 | 9 | Last locking code | A |
| 3 | 10 | Last internal error | A |
| 4 | 0 | Device type | A |
| 4 | 11 | Serial number | field |
| 4 | 1 | Software version | field |
| 4 | 4 | Operating hours | (A.1 + B.0) x 8 |
