# How a user setting reaches the boiler

A change is an optimistic transaction over two complete pages. The public interface accepts one allowed integer per request. Choose the exact [[Profiles]] entry. For the Calenta reference this means P1–P8. The underlying page transfer also carries unrelated bytes. Preserve every one of them.

## Before submitting

Read a fresh full snapshot and match gateway ID, device ID, model and session. Verify both page CRCs, record the old integer and show it to the user. Acquire a per-gateway lock. If any value changed since display, fetch again and ask for a new decision. Do not treat concurrent edits as independent.

1. Prepare `preview` using [[MQTT]] and the expected value. This validates the request against the cached image and permissions. It does not write or reserve the boiler.
2. After confirmation obtain current state again. Recheck the entire baseline. Make a separate `change` with a fresh request ID and signature. A preview signature cannot authorize a change.
3. Wait for a matching signed result and verify the full readback. A broker PUBACK, a queued event and a serial ACK each describe a different layer. None proves persistence.

## On-device transaction

The following is a trace guide to [dispatch, command_frame, ack and compare_page](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/tasmota/autoexec.be#L308). Address and command bytes below are hex. Only the gateway should conduct this sequence while it owns the port.

| Stage | Required action | Exit condition |
|---|---|---|
| Prepare | Copy the first 62 bytes. Replace the one allowed raw byte. Recalculate CRC A. Append the original 64-byte page B | Complete before and target images distinct |
| Journal | Persist the started record and verify it by rereading | No pending job or backup error |
| before1, before2 | Confirm identity at block 0x10. Read 0x14–0x1B twice | Each complete image equals the original. Check expiry before entering |
| enter | Control body `FE 00 05 08 08 0C` | Exact 10-byte ACK for 08 / 0C |
| write | For each of 0x14–0x17, body `FE 00 05 18 11 aa` followed by the corresponding 16 bytes of target A, including its CRC in the fourth segment | Wait for matching 11 / aa ACK after every segment. Never send page B |
| after1, after2 | Read all eight blocks twice | Both images equal all 128 target bytes |
| exit | Control body `FE 00 05 08 1F 0C` | Exact ACK for 1F / 0C |
| final | Read all eight blocks once more after exit | Both CRCs and the full target match |
| Commit | Save, reread and compare the backup, finish the journal | Only then report applied |

Wrap each body using [[Serial-DDR]]. The inner page CRC covers the page data, the outer frame CRC covers each individual body. The implementation waits nominally 250 ms following an ACK and 200 ms between complete comparison stages. The active change deadline is 45 seconds. The queued change must still be within its 25-second start window at the second baseline check.

## Handling failures

The first transmitted data segment makes the outcome uncertain. If a failure occurs in service mode the driver attempts a controlled exit after 300 ms with a 3-second deadline. Failure to confirm exit is reported as `exit_unconfirmed:…`. There is no automatic rollback. A partially applied image cannot be repaired by replaying the old request.

The journal at `/ca-tx-pending` contains a started record and a CRC32 integrity check. On restart a pending or corrupted journal locks the driver. The verified image is stored in `/calenta.hex` and an earlier valid image can be in `/calenta-prev.hex`. These files contain appliance data. Restrict access. Never publish them or delete a pending marker as a recovery shortcut.

If the final state is uncertain, stop writes. Record the request ID, phase, issue time and error. Check appliance status locally. Reconcile only from independent fresh, verified reads if available. A mismatch, a blocked journal or an unconfirmed service exit requires service review before further control. A read timeout alone does not establish that no change occurred.

## Concurrency

The queue holds up to four waiting jobs. The driver tracks the most recent 16 completed client/ID pairs and checks duplicates in active and queued work. This is not durable exactly-once delivery. Use one outstanding change per appliance, coordinate all clients and never retain or automatically replay control messages.
