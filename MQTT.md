# MQTT client contract · 1.3.0

Replace `T` with the exact Tasmota Topic, for example `boiler_1`. Each ESP32 needs a distinct topic and its own pairing. Do not share a topic between appliances of the same model. The Home Assistant discovery flow accepts 1–64 ASCII letters, digits, hyphens or underscores. Topics are case-sensitive. Use QoS 0 and retain=false. Subscribe before sending. Keep broker credentials, the administrator interface and telemetry private. Only authorized clients may publish to request topics. Only the gateway may publish its telemetry and results.

## Topic map

| Topic | Publisher | Contents |
|---|---|---|
| tele/T/remeha_gateway | ESP | Discovery, schema 1, every 60 s while identified and fresh |
| T/request | Client | Literal `sync` or compact JSON |
| tele/T/snapshot | ESP | Full state, deltas, challenge rotation and heartbeats |
| tele/T/status | ESP | Changed decoded measurements where supported |
| tele/T/raw | ESP | Mapped parameter values after a saved image change |
| tele/T/service | ESP | Extended counters and history with age, revision, session and error |
| tele/T/result | ESP | Job progress and terminal result |

A synthetic discovery message looks like this.

```json
{"schema":1,"topic":"boiler_1","gateway_id":"020000000001","profile":"10-5"}
```

The gateway ID derives from the ESP Wi-Fi MAC, uppercase without punctuation. Treat it as a device identifier, not authentication. Confirm the topic, ID and profile against the first full snapshot before enrolling. Reject retained messages. The session changes on restart.

## Minimal read-only smoke test

Open two terminals with your MQTT client configured for the correct private broker. Leave out any retain flag. The examples below use Mosquitto clients. Snapshot output can contain private identifiers and appliance settings.

```sh
mosquitto_sub -h "$BROKER" -t 'tele/boiler_1/snapshot' -t 'tele/boiler_1/result' -v -R
```

```sh
mosquitto_pub -h "$BROKER" -t 'boiler_1/request' -m sync
```

`sync` is four plain ASCII bytes. It requests a fresh publication of cached state, not a compulsory serial reread. The ESP rate-limits it to once per two seconds. Home Assistant discovery makes up to three attempts with a five-second wait. If the gateway has just started, the first full snapshot may lack pages.

## State reconstruction

Every snapshot carries model, family, device_id (eight bytes as hex), session, seq, age in seconds and blocked. Additional keys are conditional.

| Field | Handling |
|---|---|
| full | When true, replace the cache. Never merge across a new session |
| gateway_id, salt, ephemeral, rw | Full snapshots. DDR1 identifies this pairing scheme. rw is descriptive, not an access grant |
| frame | Complete 74-byte status packet in hex, present on change or full |
| pages | 256 hex characters if the complete image is available on full. Preserve case when signing |
| pages_age | Required on the current packet before using pages. Missing means invalidate write readiness |
| challenge | Ten random bytes in hex, refreshed on full or token change. Invalidate after change |
| service_age, service_rev | Match service data by session and revision, never just by topic |

A delta is valid only for the same session and seq equal to the previous seq plus one. Merge omitted stable fields from the previous validated snapshot. Reject a gap, clear the cache and request sync. Reject wrong identities, bad frame CRC, wrong page length or either bad page CRC. Keep reception time using a monotonic clock. Add elapsed time to each received age when deciding freshness. Use thresholds below 15 s for telemetry, below 12 s before submission, below 330 s for pages and below 1050 s for service data.

Status polling is approximately 1 Hz. Unchanged measurements need no new status message. Snapshot traffic can still occur after about six seconds of silence. Do not infer disconnection from silence on status or raw alone. During a write snapshots can pause until the transaction has finished.

## Operations

For a fresh status read or a double parameter reread publish one of these objects, replacing the example session with the actual current one and choosing a fresh positive integer ID.

```json
{"client":"reader","session":"111111111111111111111111","id":101,"op":"status"}
```

```json
{"client":"reader","session":"111111111111111111111111","id":102,"op":"verify"}
```

The terminal phases are status with data, or verified with reads=2 and two CRC strings. Request sync after verification to retrieve the image. These two operations do not require a change signature but still use the queue and journal. Do not send them at the telemetry polling rate.

## Pairing and command signatures

The HA pairing flow generates a P-256 private key. Keep it private. Only its 65-byte uncompressed SEC1 public point, encoded as 130 hex characters starting with 04, belongs in the root file `/remeha.pub` on the ESP. Restart after provisioning. One public key is provisioned at a time. Replacing it breaks the previous writer. For existing HA installations prefer the existing HA entity controls. A separate application should use a separately provisioned test gateway or route requests through HA.

1. Validate the full snapshot, selected device, current pages and current old value. The ESP generates a fresh P-256 key at boot. Derive a 32-byte ECDH shared secret from the paired private key and the snapshot’s ephemeral public point. Use the raw shared bytes directly as the HMAC key.
2. Use exactly eight JSON keys below. The client for the supported signed path is `ha`. The ID is a fresh positive integer up to 2147483645. Operation is preview or change. Use uppercase P and an integer value. The entire compact payload must fit within 300 bytes.
3. Revision is `pages[124:128] + pages[252:256]` using zero-based, end-exclusive indices on the hex string. It contains both page CRCs in their original wire order.
4. The signature is uppercase hex HMAC-SHA256 of the following ASCII text with literal vertical bars, no spaces, no trailing newline and the entire 256-character pages string. The placeholders below are replaced, without braces.

```text
ha|{session}|{challenge}|{id}|{op}|{item}|{value}|{pages}
```

```json
{"client":"ha","session":"<session>","id":103,"op":"preview","item":"P1","value":55,"revision":"<8 hex characters>","sig":"<64 hex characters>"}
```

This shows the shape only. Generate a real request using [[Python-examples]]. A preview does not authorize or reserve a subsequent operation. A challenge expires in about 60 seconds. Never log the secret or retain a command.

## Result validation

Match client, session, id, op, item and value. Verify event.sig with a constant-time comparison against uppercase HMAC-SHA256 of the original request signature, a literal vertical bar and the exact state. The signed value covers the phase, not arbitrary event fields. The result seq belongs to the journal, not the snapshot stream. Early rejections may have no signature, item or value. Never treat such a message as success.

| State | Client action |
|---|---|
| queued, started | Keep waiting |
| preview | Authenticated validation only |
| unchanged | No change needed. Read back if uncertain |
| applied | Require signed result and the exact new two-page image |
| denied, invalid, expired, expired_session, stale | Check permissions, profile and freshness. Rebuild only after a new decision |
| duplicate, busy, cancelled, unavailable, blocked | Stop and inspect queue, connection and journal |
| timeout, invalid_ack, mismatch, page_crc, backup_error, journal_io, deadline, exit_unconfirmed or unknown | Treat outcome as unresolved until verified |

The reference client waits up to 52 seconds for the result, then up to 12 seconds for matching pages. If the result was lost, synchronize and reconcile. Never blindly retry. See [[Transactions]] for the serial sequence.
