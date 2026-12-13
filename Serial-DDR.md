# DDR on the serial line

This describes the [Berry implementation in 1.3.0](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/tasmota/autoexec.be). If Tasmota is installed, let it own the port and use [[MQTT]]. A second serial master can consume a reply intended for the first one.

## Transport and boundaries

The reference UART runs at **9600 baud, 8 data bits, no parity, one stop bit**, RX GPIO16 and TX GPIO17. See the [photographs and wiring](https://github.com/RPJacobs/ha-remeha-gateway#solder-the-esp32-cable). Connector geometry alone establishes neither voltage nor pinout.

All octets in code spans in the following table are hexadecimal. Sizes are decimal. STX is 02 and ETX is 03. The final three bytes are the two CRC bytes and ETX. Only one request may be outstanding. Match the precise reply header, command, address, size and checksum before dispatching it.

| Operation | Request before CRC and ETX | Expected response before payload | Payload | Total reply |
|---|---|---|---:|---:|
| Status | `02 FE 01 05 08 02 01` | `02 01 FE 06 48 02 01` | 64 | 74 |
| Block read | `02 FE 00 05 08 10 aa` | `02 00 FE 06 18 10 aa` | 16 | 26 |
| Control acknowledgement | See [[Transactions]] | `02 00 FE 06 08 cc aa` | 0 | 10 |

For the known frames, byte 4 equals total bytes minus two. Bytes 1–2 swap on reply and byte 3 changes from 05 to 06. Preserve these observed values. Do not infer a general addressing scheme. The parser accepts raw bytes, including embedded 02 or 03. A serial read may return only part of the frame. Buffer up to the expected length rather than splitting on ETX. Reject extra bytes, bad headers, stale input and late replies. Discard the partial transaction before resynchronizing.

## CRC and fixed test vectors

Use initial value FFFF, reflected polynomial A001, eight right shifts per byte, no final XOR and low byte first. Cover the body from byte 1 through the last payload or address byte. In Python the checked slice is `f[1:-3]`. CRC-16/MODBUS describes only the checksum algorithm. This protocol has its own framing.

| Read | Complete packet including CRC |
|---|---|
| Status | `02 FE 01 05 08 02 01 69 AB 03` |
| Identity | `02 FE 00 05 08 10 10 98 C7 03` |
| First parameter block | `02 FE 00 05 08 10 14 99 04 03` |
| Last parameter block | `02 FE 00 05 08 10 1B D9 00 03` |
| Counter block 1 | `02 FE 00 05 08 10 1C 98 C2 03` |
| Counter block 2 | `02 FE 00 05 08 10 1D 59 02 03` |

## Startup and scheduling

1. After UART startup the reference driver waits 2.5 seconds and reads block 16 decimal. Its discovery timeout is 1.3 seconds. On failure it backs off 10 seconds. A valid reply has 26 bytes.
2. Extract payload `f[7:23]`. Take its first eight bytes as the identity token. Convert payload[0] and payload[7] separately to decimal and join with a hyphen. For example, 0A and 05 select 10-5. Do not interpret that token as a unique serial number. See [[Profiles]].
3. For a known profile, request status approximately once per second. Take `f[7:71]` as the sample. Decode only fields listed for this profile. See [[Live-data]].
4. Schedule a page read after startup and then about every five minutes. Interleave status polls between background blocks. A foreground transaction takes priority. A skipped sample during a write is not evidence that the burner stopped.
5. The Berry loop runs every 100 ms. Normal replies time out after 2 seconds and background service reads after 450 ms. The nominal delay between page reads is 150 ms. Actual dispatch is quantized by the scheduler. After ordinary read failure the driver delays the next poll by 5 seconds and the next page scan by 30 seconds.

## Address map

| Decimal | Hex | Role |
|---|---|---|
| 16 | 10 | Identity, versions and history counts |
| 20–23 | 14–17 | Parameter page A, four 16-byte segments |
| 24–27 | 18–1B | Parameter page B, four 16-byte segments |
| 28–29 | 1C–1D | Counters, 16 + 6 useful bytes |
| 32–47 | 20–2F | Blocking history |
| 48–63 | 30–3F | Lockout history |

Concatenate eight parameter payloads in ascending order. Verify **two independent inner checksums** in addition to the eight frame checksums. Compare CRC of bytes 0–61 with 62–63 and CRC of bytes 64–125 with 126–127. Each page contains 62 data bytes. A partially read image must never replace the last complete pair.

See [[Python-examples]] for runnable frame validation and [[Service-data]] for counter endianness.
