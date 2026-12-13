# PCU-03 P5 · parameter directory

Use this page for controller code 10 and parameter type 5 only. All offsets are zero-based in the **combined 128-byte image**. For offset i, read block 20 + floor(i/16) in decimal and select payload byte i modulo 16. The CRC bytes at offsets 62–63 and 126–127 are never settings. Keep all unlisted bytes unchanged.

## User controls

Only the eight entries below are supported for changes on this profile. Use the raw integer in MQTT, including for dropdowns. CH means central heating and DHW means domestic hot water.

| ID | Byte | Gateway values | Meaning |
|---|---:|---|---|
| P1 | 0 | 20…90 °C | Maximum CH flow temperature, independent of the current heat demand |
| P2 | 1 | 60…65 °C | DHW target. The XML spans 40…65, but this gateway narrows it |
| P3 | 2 | 0, 1, 2, 3 | Both off, both on, CH only, DHW only, respectively |
| P4 | 3 | 0, 1, 2 | Comfort always on, off, controller-managed |
| P5 | 4 | 0, 1 | On/off thermostat anticipation disabled or enabled |
| P6 | 5 | 0…3 | Simple, detailed, automatic, automatic with key lock |
| P7 | 6 | 1…99 min | CH pump overrun. 99 means continuous. The XML also lists zero |
| P8 | 7 | 0, 1 | Display backlight low or high |

## XML field map

The group numbers denote user (1), installer (2), specialist (3) and factory (4) metadata. Groups 2–4 are **read-only in the gateway**. Limits and choices below describe the app profile. They do not establish device permission, suitable commissioning values or factory defaults. A is the byte at the listed offset. sgn(A) is signed two’s complement. Expressions apply before display formatting. Some labels are abbreviated in the app.

| P | Group | Offset | Field | Decode | Unit | XML limits or choices |
| --- | --- | --- | --- | --- | --- | --- |
| P1 | 1 | 0 | T flow set point | A | °C | 20…90 |
| P2 | 1 | 1 | DHW set point | A | °C | 40…65 |
| P3 | 1 | 2 | Boiler controls | A | — | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| P4 | 1 | 3 | Comfort DHW | A | — | 0=Always on, 1=Always off, 2=Controller |
| P5 | 1 | 4 | Anticipation | A | — | 0=no, 1=yes |
| P6 | 1 | 5 | Display mode | A | — | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| P7 | 1 | 6 | Pump post run CH | A | Min | 0…99 |
| P8 | 1 | 7 | Display brightness | A | — | 0=Low, 1=High |
| P17 | 2 | 16 | Full load HTG | A x 100 | Rpm | 1000…9000 |
| P18 | 2 | 17 | Full load DHW | A x 100 | Rpm | 1000…9000 |
| P19 | 2 | 18 | Partload HTG/DHW | A x 100 | Rpm | 1000…5000 |
| P20 | 2 | 19 | Offset partload | A | Rpm | 0…99 |
| P21 | 2 | 20 | Start load | A x 100 | Rpm | 1000…5000 |
| P22 | 2 | 21 | Min waterpressure | A x 0.1 | bar | 0…3 |
| P23 | 2 | 22 | Max Flow system | A | °C | 20…90 |
| P25 | 2 | 24 | Footpoint T outside | A | °C | 0…30 |
| P26 | 2 | 25 | Footpoint Tflow | A | °C | 0…90 |
| P27 | 2 | 26 | Clima p outside temp | sgn(A) | °C | -30…0 |
| P28 | 2 | 27 | Pump CH min | A | *10% | 2…10 |
| P29 | 2 | 28 | Pump CH max | A | *10% | 2…10 |
| P30 | 2 | 29 | Temp frostprot. | sgn(A) | °C | -30…0 |
| P31 | 2 | 30 | Anti Legionella | A | — | 0=no, 1=yes, 2=Controller |
| P32 | 2 | 31 | Setpoint raise DHW | A | °C | 0…20 |
| P33 | 2 | 32 | Hystereses calorif. | A | °C | 2…15 |
| P34 | 2 | 33 | Ext. 3-way valve standby | A | — | 0=CH, 1=DHW |
| P35 | 2 | 34 | Boiler type: | A | — | 0=Combi, 1=Solo (+boiler), 2=Comfort Column |
| P36 | 2 | 35 | Blocking input | A | — | 0=CH enable, 1=Blocking without frostprot., 2=Blocking with frostprot., 3=Locking with frostprot. |
| P37 | 2 | 36 | Release input | A | — | 0=DHW enable, 1=Burner Release |
| P38 | 2 | 37 | Release wait time | A | sec | 0…255 |
| P39 | 2 | 38 | Fluegas valve time | A | sec | 0…255 |
| P40 | 2 | 39 | Status report | A | — | 0=Operation signal, 1=failure signal |
| P41 | 2 | 40 | Min. gas pressure | A | — | 0=no, 1=yes |
| P42 | 2 | 41 | HRU active | A | — | 0=no, 1=yes |
| P43 | 2 | 42 | Mains L-N detection | A | — | 0=no, 1=yes |
| P44 | 2 | 43 | Service notification | A | — | 0=Off, 1=ABC, 2=Custom |
| P45 | 2 | 44 | Service hours | A | x100h | 1…255 |
| P46 | 2 | 45 | Service burning | A | x100h | 1…255 |
| P47 | 2 | 46 | Factor avg flow | A | sec | 1…255 |
| P59 | 3 | 58 | DHW-in gradient | A | .01C/s | 1…200 |
| P60 | 3 | 59 | dT pomp offset | A | °C | 0…100 |
| P61 | 3 | 60 | Offset control temp | sgn(A) | /10°C | -100…100 |
| P62 | 3 | 61 | DHW Flow at RPM min | A x 0.1 | l/min | 0…5 |
| P65 | 3 | 64 | De-airation cycles | A | — | 0…10 |
| P66 | 3 | 65 | Gradiënt dTMax 1 | A | .01C/s | 1…200 |
| P67 | 3 | 66 | Gradiënt dTMax 2 | A | .01C/s | 1…200 |
| P68 | 3 | 67 | Gradiënt dTMax 3 | A | .01C/s | 1…200 |
| P69 | 3 | 68 | dT(Flow,Return) | A | °C | 0…60 |
| P70 | 3 | 69 | Startpoint modul. | A | °C | 10…40 |
| P71 | 3 | 70 | Pump dTset CH | A | °C | 0…40 |
| P72 | 3 | 71 | Pump CH start | A | % | 0…100 |
| P73 | 3 | 72 | Hysterese CH | A | °C | 1…10 |
| P74 | 3 | 73 | Stabilization time | A | sec | 10…180 |
| P75 | 3 | 74 | Min. burner  off | A | Min | 1…15 |
| P76 | 3 | 75 | Max. burner off | A | Min | 3…15 |
| P77 | 3 | 76 | Max. fanspeed CH | A x 100 | Rpm | 1000…9000 |
| P78 | 3 | 77 | Max. fanspeed DHW | A x 100 | Rpm | 1000…9000 |
| P79 | 3 | 78 | Pump dTset DHW | A | °C | 5…40 |
| P80 | 3 | 79 | Pump DHW min | A | % | 0…100 |
| P81 | 3 | 80 | Pump DHW max | A | % | 0…100 |
| P82 | 3 | 81 | Pump DHW start | A | % | 0…100 |
| P83 | 3 | 82 | Warm up interval CH | A | Min | 0…255 |
| P84 | 3 | 83 | Warm up interval | A | Min | 0…255 |
| P85 | 3 | 84 | Hysterese warming up | A | °C | 0…20 |
| P86 | 3 | 85 | Offset warming up | sgn(A) | °C | -30…20 |
| P87 | 3 | 86 | DHW start raise | A |    | 0…30 |
| P88 | 3 | 87 | Hystereses DHW | A | °C | 1…10 |
| P89 | 3 | 88 | Offset DHW | A | °C | 0…20 |
| P90 | 3 | 89 | Offset pl heat exch | A | °C | 0…20 |
| P91 | 3 | 90 | %Tf/Tr DHW pump 20% | A | % | 0…100 |
| P92 | 3 | 91 | %Tf/Tr DHW pump 100% | A | % | 0…100 |
| P93 | 3 | 92 | Delay pump DHW | A | /10 sec | 0…100 |
| P94 | 3 | 93 | Post pump time DHW | A | sec | 1…99 |
| P95 | 3 | 94 | K-Factor DHW | A | /sec | 1…255 |
| P96 | 3 | 95 | Min DHW flow | A x 0.1 | l/min | 0…10 |
| P97 | 3 | 96 | DHW sensor | A | — | 0=DHW Flow sensor, 1=DHW Flow switch |
| P98 | 3 | 97 | Flowdetection time | A | — | 0…255 |
| P99 | 3 | 98 | DHW stabilisation | A | /10 sec | 0…255 |
| P100 | 3 | 99 | DHW gradiënt | A | .01C/s | 1…200 |
| P101 | 3 | 100 | DHW Booster off | A | °C | 0…99 |
| P102 | 3 | 101 | P DHW start | A | — | 0…200 |
| P103 | 3 | 102 | P DHW FFWD | A | — | 0…200 |
| P104 | 3 | 103 | P DHW flowchanges | A | — | 0…200 |
| P105 | 3 | 104 | Offset calorifier | A | °C | 0…10 |
| P106 | 3 | 105 | Start DHW pump | sgn(A) | °C | -20…20 |
| P107 | 3 | 106 | Post pump time DHW | A | sec | 1…255 |
| P108 | 4 | 107 | Prepurge time | A | sec | 0…255 |
| P109 | 4 | 108 | Postpurge time | A | sec | 0…255 |
| P110 | 4 | 109 | Max. Flow temp. | A | °C | 0…110 |
| P111 | 4 | 110 | Pulses fan | A | /sec | 1…10 |
| P112 | 4 | 111 | P factor fan | A | — | 0…100 |
| P113 | 4 | 112 | I factor fan | A | — | 1…200 |
| P114 | 4 | 113 | P factor CH | A | — | 0…100 |
| P115 | 4 | 114 | I factor CH | A | — | 1…200 |
| P116 | 4 | 115 | P factor CH down | A | — | 0…100 |
| P117 | 4 | 116 | I factor CH down | A | — | 1…200 |
| P118 | 4 | 117 | P factor DHW | A | — | 0…100 |
| P119 | 4 | 118 | I factor DHW | A | — | 1…200 |
| P120 | 4 | 119 | I factor pump CH | A | — | 1…200 |
| P121 | 4 | 120 | I factor pump DHW | A | — | 1…200 |
| P122 | 4 | 121 | RPM at 0KW | A | — | 0…255 |
| P123 | 4 | 122 | KW at 10000 RPM | A | — | 0…255 |
| P124 | 4 | 123 | Display LED red | A | — | 0…255 |
| P125 | 4 | 124 | Display LED blue | A | — | 0…255 |
| P126 | 4 | 125 | Display LED green | A | — | 0…255 |
