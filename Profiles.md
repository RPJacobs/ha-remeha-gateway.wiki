# Profiles and supported user controls

The profile key uses two decimal integers from identification offsets 0 and 7. A matching name on the casing is insufficient. Verify the full eight-byte identity again after a restart. The Calenta 40L reference uses key `10-5` and bytes 1–2 equal to `19 01` in hex. Other profiles are static mappings, not claims of hardware testing.

## Choosing a decoder

In [ddr.py](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/custom_components/remeha_gateway/ddr.py), MODELS[key] contains family, model, sample indexes and parameter indexes. Each index selects one BANK row. Interpret the row as label, offset, bit (−1 for a number), invert, width, signed, scale, unit, parameter number and group. Bits use LSB zero. Numbers are little-endian. Treat −32768 as missing before scaling. For controls, MAPS[key][item] points into DEFS. Require an integer within bounds and check the enum key if present. Unknown combinations stay offline for control.

| Key | Family | Model | Samples | Parameters | Controls |
| --- | --- | --- | --- | --- | --- |
| 11-1 | cMix | Cmix_P1 | 72 | 23 | 0 |
| 11-2 | cMix | Cmix_P2 | 72 | 27 | 0 |
| 8-1 | Gas210 Eco Pro | PCU-01_P1 | 37 | 49 | 4 |
| 8-2 | Gas210 Eco Pro | PCU-01_P2 | 37 | 48 | 4 |
| 9-1 | Calenta | PCU-02_P1 | 52 | 98 | 8 |
| 9-2 | Calenta | PCU-02_P2 | 51 | 100 | 8 |
| 10-1 | Calenta | PCU-03_P1 | 52 | 104 | 8 |
| 10-3 | Calenta | PCU-03_P3 | 52 | 104 | 8 |
| 10-4 | Calenta | PCU-03_P4 | 52 | 105 | 8 |
| 10-5 | Calenta | PCU-03_P5 | 52 | 104 | 8 |
| 12-1 | Quinta Pro | PCU-04_P1 | 50 | 76 | 8 |
| 12-2 | Quinta Pro | PCU-04_P2 | 50 | 81 | 8 |
| 12-3 | Quinta Pro | PCU-04_P3 | 53 | 79 | 8 |
| 13-1 | Tzerra | PCU-05_P1 | 62 | 97 | 5 |
| 13-2 | Tzerra | PCU-05_P2 | 62 | 97 | 5 |
| 15-1 | Gas 310 Eco Pro | PCU-06_P1 | 44 | 66 | 5 |
| 192-1 | Calora Tower | PCU-192_P1 | 56 | 109 | 8 |
| 192-2 | Calora Tower | PCU-192_P2 | 56 | 110 | 8 |
| 193-1 | PCU-193 | PCU-193_P1 | 44 | 64 | 8 |
| 193-2 | PCU-193 | PCU-193_P2 | 45 | 65 | 8 |
| 194-1 | PCU-194 | PCU-194_P1 | 44 | 61 | 3 |
| 194-3 | PCU-194 | PCU-194_P3 | 44 | 70 | 6 |
| 194-4 | PCU-194 | PCU-194_P4 | 44 | 72 | 6 |
| 195-1 | PCU-195 | PCU-195_P1 | 25 | 63 | 3 |
| 195-2 | PCU-195 | PCU-195_P2 | 25 | 64 | 3 |

## All 148 profile and control combinations

Use only the row for the exact key. Pn maps to offset n−1 for these controls. Values are decimal raw integers. For example, P2 on 8-1 controls a pump timer whereas P2 on 10-5 controls hot water temperature. A missing row means read-only. Labels use the English app dictionary where available.

| Key | Item | Meaning | Allowed | Choices or unit |
| --- | --- | --- | --- | --- |
| 8-1 | P1 | T flow set point | 20…90 | °C |
| 8-1 | P2 | Pump post run CH | 1…99 | Min |
| 8-1 | P3 | Boiler control | 0…1 | 0=Heating off, 1=Heating on |
| 8-1 | P4 | Display mode | 0…2 | 0=Simple, 1=Extended, 2=Automatic |
| 8-2 | P1 | T flow set point | 20…90 | °C |
| 8-2 | P2 | Pump post run CH | 1…99 | Min |
| 8-2 | P3 | Boiler control | 0…1 | 0=Heating off, 1=Heating on |
| 8-2 | P4 | Display mode | 1…3 | 1=Simple, 2=Extended, 3=Automatic |
| 9-1 | P1 | T flow set point | 20…90 | °C |
| 9-1 | P2 | DHW set point | 60…65 | °C |
| 9-1 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 9-1 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 9-1 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 9-1 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 9-1 | P7 | Pump post run CH | 1…99 | Min |
| 9-1 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 9-2 | P1 | T flow set point | 20…90 | °C |
| 9-2 | P2 | DHW set point | 60…65 | °C |
| 9-2 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 9-2 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 9-2 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 9-2 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 9-2 | P7 | Pump post run CH | 1…99 | Min |
| 9-2 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 10-1 | P1 | T flow set point | 20…90 | °C |
| 10-1 | P2 | DHW set point | 60…65 | °C |
| 10-1 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 10-1 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 10-1 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 10-1 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 10-1 | P7 | Pump post run CH | 1…99 | Min |
| 10-1 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 10-3 | P1 | T flow set point | 20…90 | °C |
| 10-3 | P2 | DHW set point | 60…65 | °C |
| 10-3 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 10-3 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 10-3 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 10-3 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 10-3 | P7 | Pump post run CH | 1…99 | Min |
| 10-3 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 10-4 | P1 | T flow set point | 20…90 | °C |
| 10-4 | P2 | DHW set point | 60…65 | °C |
| 10-4 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 10-4 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 10-4 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 10-4 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 10-4 | P7 | Pump post run CH | 1…99 | Min |
| 10-4 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 10-5 | P1 | T flow set point | 20…90 | °C |
| 10-5 | P2 | DHW set point | 60…65 | °C |
| 10-5 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 10-5 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 10-5 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 10-5 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 10-5 | P7 | Pump post run CH | 1…99 | Min |
| 10-5 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 12-1 | P1 | T flow set point | 20…90 | °C |
| 12-1 | P2 | DHW set point | 60…65 | °C |
| 12-1 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 12-1 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 12-1 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 12-1 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 12-1 | P7 | Pump post run CH | 1…99 | Min |
| 12-1 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 12-2 | P1 | T flow set point | 20…90 | °C |
| 12-2 | P2 | DHW set point | 60…65 | °C |
| 12-2 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 12-2 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 12-2 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 12-2 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 12-2 | P7 | Pump post run CH | 1…99 | Min |
| 12-2 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 12-3 | P1 | T flow set point | 20…90 | °C |
| 12-3 | P2 | DHW set point | 60…65 | °C |
| 12-3 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 12-3 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 12-3 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 12-3 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 12-3 | P7 | Pump post run CH | 1…99 | Min |
| 12-3 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 13-1 | P1 | T flow set point | 20…90 | °C |
| 13-1 | P2 | DHW set point | 60…65 | °C |
| 13-1 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 13-1 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 13-1 | P5 | Pump post run CH | 1…99 | Min |
| 13-2 | P1 | T flow set point | 20…90 | °C |
| 13-2 | P2 | DHW set point | 60…65 | °C |
| 13-2 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 13-2 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 13-2 | P5 | Pump post run CH | 1…99 | Min |
| 15-1 | P1 | T flow set point | 20…90 | °C |
| 15-1 | P2 | Pump post run CH | 1…99 | Min |
| 15-1 | P3 | Boiler control | 0…1 | 0=Heating off, 1=Heating on |
| 15-1 | P4 | Display mode | 0…2 | 0=Simple, 1=Extended, 2=Automatic |
| 15-1 | P5 | Display brightness | 0…1 | 0=Low, 1=High |
| 192-1 | P1 | T flow set point | 20…90 | °C |
| 192-1 | P2 | DHW set point | 60…65 | °C |
| 192-1 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 192-1 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 192-1 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 192-1 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 192-1 | P7 | Pump post run CH | 1…99 | Min |
| 192-1 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 192-2 | P1 | T flow set point | 20…90 | °C |
| 192-2 | P2 | DHW set point | 60…65 | °C |
| 192-2 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 192-2 | P4 | Comfort DHW | 0…2 | 0=Always on, 1=Always off, 2=Controller |
| 192-2 | P5 | Anticipation | 0…1 | 0=no, 1=yes |
| 192-2 | P6 | Display mode | 0…3 | 0=Simple, 1=Extended, 2=Automatic, 3=Auto + Key Lock |
| 192-2 | P7 | Pump post run CH | 1…99 | Min |
| 192-2 | P8 | Display brightness | 0…1 | 0=Low, 1=High |
| 193-1 | P1 | T flow set point | 20…90 | °C |
| 193-1 | P2 | DHW set point | 60…65 | °C |
| 193-1 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 193-1 | P4 | Display mode | 0…2 | 0=Simple, 1=Extended, 2=Automatic |
| 193-1 | P5 | Pump post run CH | 1…99 | Min |
| 193-1 | P6 | Post pump time DHW | 0…99 | sec |
| 193-1 | P7 | Display brightness | 0…1 | 0=Low, 1=High |
| 193-1 | P8 | Anticipation | 0…1 | 0=no, 1=yes |
| 193-2 | P1 | T flow set point | 20…90 | °C |
| 193-2 | P2 | DHW set point | 60…65 | °C |
| 193-2 | P3 | Boiler controls | 0…3 | 0=Heating off, DHW off, 1=Heating on, DHW on, 2=Heating on, DHW off, 3=Heating off, DHW on |
| 193-2 | P4 | Display mode | 0…2 | 0=Simple, 1=Extended, 2=Automatic |
| 193-2 | P5 | Pump post run CH | 1…99 | Min |
| 193-2 | P6 | Post pump time DHW | 0…99 | sec |
| 193-2 | P7 | Display brightness | 0…1 | 0=Low, 1=High |
| 193-2 | P8 | Anticipation | 0…1 | 0=no, 1=yes |
| 194-1 | P4 | Display mode | 0…2 | 0=Simple, 1=Extended, 2=Automatic |
| 194-1 | P7 | Display brightness | 0…1 | 0=Low, 1=High |
| 194-1 | P8 | Setting cooling | 22…30 | °C |
| 194-3 | P4 | Display mode | 0…2 | 0=Simple, 1=Extended, 2=Automatic |
| 194-3 | P7 | Display brightness | 0…1 | 0=Low, 1=High |
| 194-3 | P8 | Setting cooling | 22…30 | °C |
| 194-3 | P12 | Cost low tariff | 1…250 | cts |
| 194-3 | P13 | Cost high tariff | 1…250 | cts |
| 194-3 | P14 | Cost gas.oil | 1…250 | cts |
| 194-4 | P4 | Display mode | 0…2 | 0=Simple, 1=Extended, 2=Automatic |
| 194-4 | P7 | Display brightness | 0…1 | 0=Low, 1=High |
| 194-4 | P8 | Setting cooling | 22…30 | °C |
| 194-4 | P12 | Cost low tariff | 1…250 | cts |
| 194-4 | P13 | Cost high tariff | 1…250 | cts |
| 194-4 | P14 | Cost gas.oil | 1…250 | cts |
| 195-1 | P4 | Pricing information | 0…1 | 0=Use the time programs, 1=Used Tariff Information (HC=0) |
| 195-1 | P5 | Backlight time | 0…240 | sec |
| 195-1 | P6 | SUM/WIN | 0…1 | 0=Manual, 1=AUTO |
| 195-2 | P4 | Pricing information | 0…2 | 0=Use the time programs, 1=Used Tariff Information (HC=0), 2=Peak/OffPeak |
| 195-2 | P5 | Backlight time | 0…240 | sec |
| 195-2 | P6 | SUM/WIN | 0…1 | 0=Manual, 1=AUTO |
