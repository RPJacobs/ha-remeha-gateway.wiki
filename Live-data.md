# PCU-03 P5 · decoding live data

Take the 64 bytes at frame[7:71]. A is the byte at the listed offset, B the next. A.0 + B.1 denotes A + 256 × B. Apply signed conversion before scaling. Bit zero is the least significant bit. For active-low fields invert the extracted bit only. The highest mapped byte is 57. Unused payload bytes still participate in the frame CRC.

Example: bytes `94 11 0C FE` give flow 45 °C and return −5 °C. The temperature difference is 50 K. A pressure byte of 0x11 at sample offset 49 is 1.7 bar. Use null for signed word −32768, cylinder raw −3200, pressure 255 and requested power above 100. Do not blanket-convert every FF to null.

The four status fields at 40–43 are also listed in the app’s status group. Read them once. The HA burner indicator uses operating states 3 and 4. The flame sensor uses bit 2 at offset 37. Heat demand, operating mode and actual flame detection answer different questions.

| Payload offset | Frame byte | Field | Decode | Unit | XML limits or lookup |
| --- | --- | --- | --- | --- | --- |
| 0 | 7 | Flow temp. | sgn(A.0 + B.1) x 0.01 | °C | -25…150 |
| 2 | 9 | Return temp. | sgn(A.0 + B.1) x 0.01 | °C | -25…150 |
| 4 | 11 | DHW-in temp. | sgn(A.0 + B.1) x 0.01 | °C | -25…150 |
| 6 | 13 | Outside temp. | sgn(A.0 + B.1) x 0.01 | °C | -60…60 |
| 8 | 15 | Calorifier temp. | sgn(A.0 + B.1) x 0.01 | °C | -25…150 |
| 12 | 19 | Boiler Control temp. | sgn(A.0 + B.1) x 0.01 | °C | -25…125 |
| 14 | 21 | Room temp. | sgn(A.0 + B.1) x 0.01 | °C | -25…125 |
| 16 | 23 | CH Setpoint | sgn(A.0 + B.1) x 0.01 | °C | 0…100 |
| 18 | 25 | DHW Setpoint | sgn(A.0 + B.1) x 0.01 | °C | 0…100 |
| 20 | 27 | Room temp setpoint | sgn(A.0 + B.1) x 0.01 | °C | 0…100 |
| 22 | 29 | Fanspeed setpoint | A.0 + B.1 | Rpm | 0…10000 |
| 24 | 31 | Fan speed | A.0 + B.1 | Rpm | 0…10000 |
| 26 | 33 | Ionisation current | A x 0.1 | uA | 0…13 |
| 27 | 34 | Internal setpoint | sgn(A.0 + B.1) x 0.01 | °C | 0…100 |
| 29 | 36 | Available power | A | % | 0…100 |
| 30 | 37 | Pump | A | % | 0…100 |
| 32 | 39 | Required output | A | % | 0…100 |
| 33 | 40 | Actual power | A | % | 0…100 |
| 36 bit 1 | 43 | Mod. heat demand | active high | — | no.yes.code |
| 36 bit 2 | 43 | On/off heat demand | active high | — | no.yes.code |
| 36 bit 7 | 43 | DHW heat demand | active high | — | no.yes.code |
| 36 bit 4 | 43 | DHW eco | active low | — | no.yes.code |
| 36 bit 0 | 43 | Mod. controller | active high | — | no.yes.code |
| 36 bit 3 | 43 | Frost protection | active high | — | no.yes.code |
| 36 bit 5 | 43 | DHW blocking | active high | — | no.yes.code |
| 36 bit 6 | 43 | Anti Legionella | active high | — | no.yes.code |
| 37 bit 2 | 44 | Ionisation | active high | — | no.yes.code |
| 37 bit 0 | 44 | Shut down input | active low | — | open.closed.code |
| 37 bit 1 | 44 | Release input | active low | — | open.closed.code |
| 37 bit 3 | 44 | Flow switch | active high | — | open.closed.code |
| 37 bit 5 | 44 | Min gas pressure | active high | — | open.closed.code |
| 37 bit 6 | 44 | CH enable | active high | — | no.yes.code |
| 37 bit 7 | 44 | DHW enable | active high | — | no.yes.code |
| 38 bit 2 | 45 | Ignition | active high | — | off.on.code |
| 38 bit 0 | 45 | Gas valve | active low | — | closed.open.code |
| 38 bit 3 | 45 | Three way valve | active high | — | 0=CH, 1=DHW |
| 38 bit 4 | 45 | Ext. 3-way valve | active high | — | open.closed.code |
| 38 bit 6 | 45 | External gas valve | active high | — | open.closed.code |
| 39 bit 0 | 46 | Pump | active high | — | off.on.code |
| 39 bit 1 | 46 | Calorifier pump | active high | — | open.closed.code |
| 39 bit 2 | 46 | Ext. CH pump | active high | — | off.on.code |
| 39 bit 4 | 46 | Status report | active high | — | open.closed.code |
| 39 bit 7 | 46 | OT Smart power | active high | — | off.on.code |
| 40 | 47 | State | A | — | status.code |
| 41 | 48 | Lockout E | A | — | failure.code |
| 42 | 49 | Blocking b | A | — | error.code |
| 43 | 50 | Sub-State | A | — | substatus.code |
| 49 | 56 | Hydr pressure | A x 0.1 | bar | 0…10 |
| 50 bit 1 | 57 | HRU active | active high | — | open.closed.code |
| 51 | 58 | Control temp. | sgn(A.0 + B.1) x 0.01 | °C | 0…100 |
| 53 | 60 | DHW Flow | sgn(A.0 + B.1) x 0.01 | l/min | 0…25 |
| 56 | 63 | Solar. Temp. | sgn(A.0 + B.1) x 0.01 | °C | -25…150 |

See [[Codes]] and [[Serial-DDR]].

## Snapshot and delta field names

The reference gateway publishes these names on the status topic as values change. Numeric indices in this table refer to the **full 74-byte frame**, including STX. The equivalent sample offset is the index minus seven. The expressions follow the Python HA decoder. Here temperature(i) reads a signed little-endian word at frame index i and divides by 100 after filtering the missing values described above. flow and return_temperature are the decoded values at 7 and 9.

| Key | Reference expression |
|---|---|
| `flow_temperature` | `flow` |
| `return_temperature` | `return_temperature` |
| `temperature_difference` | `round(flow - return_temperature, 2) if flow is not None and return_temperature is not None else None` |
| `dhw_inlet_temperature` | `temperature(11)` |
| `outdoor_temperature` | `temperature(13)` |
| `cylinder_temperature` | `temperature(15, -3200)` |
| `boiler_temperature` | `temperature(19)` |
| `room_temperature` | `temperature(21)` |
| `ch_setpoint` | `temperature(23)` |
| `dhw_setpoint` | `temperature(25)` |
| `room_setpoint` | `temperature(27)` |
| `fan_setpoint` | `struct.unpack_from('<H', frame, 29)[0]` |
| `fan_speed` | `struct.unpack_from('<H', frame, 31)[0]` |
| `ionisation_current` | `frame[33] / 10` |
| `internal_setpoint` | `temperature(34)` |
| `available_power` | `frame[36]` |
| `pump_speed` | `frame[37]` |
| `requested_power` | `frame[39] if frame[39] <= 100 else None` |
| `modulating_demand` | `frame[43] & 2 != 0` |
| `ignition_active` | `frame[45] & 4 != 0` |
| `gas_valve_open` | `frame[45] & 1 == 0` |
| `pump_running` | `frame[46] & 1 != 0` |
| `dhw_eco` | `frame[43] & 16 == 0` |
| `modulating_controller` | `frame[43] & 1 != 0` |
| `frost_protection` | `frame[43] & 8 != 0` |
| `dhw_blocked` | `frame[43] & 32 != 0` |
| `legionella_cycle` | `frame[43] & 64 != 0` |
| `blocking_contact` | `frame[44] & 1 == 0` |
| `release_contact` | `frame[44] & 2 == 0` |
| `tap_contact` | `frame[44] & 8 != 0` |
| `gas_pressure_contact` | `frame[44] & 32 != 0` |
| `ch_enabled` | `frame[44] & 64 != 0` |
| `dhw_enabled` | `frame[44] & 128 != 0` |
| `external_diverter_contact` | `frame[45] & 16 != 0` |
| `external_gas_contact` | `frame[45] & 64 != 0` |
| `cylinder_pump_contact` | `frame[46] & 2 != 0` |
| `external_ch_pump` | `frame[46] & 4 != 0` |
| `status_contact` | `frame[46] & 16 != 0` |
| `ot_smart_power` | `frame[46] & 128 != 0` |
| `hru_contact` | `frame[57] & 2 != 0` |
| `burner_power` | `frame[40]` |
| `ch_demand` | `bool(frame[43] & 4)` |
| `dhw_demand` | `bool(frame[43] & 128)` |
| `burner` | `frame[47] in (3, 4)` |
| `flame_detected` | `bool(frame[44] & 4)` |
| `three_way_valve` | `'dhw' if frame[45] & 8 else 'ch'` |
| `status_code` | `frame[47]` |
| `lockout_code` | `frame[48]` |
| `blocking_code` | `frame[49]` |
| `substatus_code` | `frame[50]` |
| `pressure` | `None if frame[56] == 255 else frame[56] / 10` |
| `control_temperature` | `temperature(58)` |
| `dhw_flow_rate` | `temperature(60)` |
| `solar_temperature` | `temperature(63)` |
