# Evidence and implementation boundaries

## Source inventory

| Layer | What was checked | What this establishes |
|---|---|---|
| Remeha Smart Service 4.4.8, build 50017, arm64-v8a | Supplied XAPK and extracted DEX, Java facade, JNI bridge and two native libraries | Which operations exist in this build |
| DeviceConfiguration.xml and branded device configuration | Protocol 1, manufacturer 11, controller codes 9 and 10 | Calenta profile candidates |
| PCU-03_P5.xml, version 1.8 | English text lookup, field expressions, selection lists, group offsets and supplied PCU03_P5.csv | Data representation. Group numbers alone do not enable writes |
| [Berry driver](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/tasmota/autoexec.be) | scan_read, request, consume, enqueue, dispatch, command_frame, compare_page, aux_receive and publish_changes | Actual framing, checksums, timings and state transitions used by the gateway |
| [HA protocol](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/custom_components/remeha_gateway/protocol.py) and [profile decoder](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/custom_components/remeha_gateway/ddr.py) | decode_status, decode_service, identify, read_value, validate | Scaling, sentinel values and supported controls |
| [HA MQTT client](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/custom_components/remeha_gateway/mqtt_calenta.py) | Gateway.snapshot, change, result and service_report | Application messages and readback policy |

XAPK SHA-256 for reproducibility is `0fc6f479963318480aa6494e15706a69469a552e6fbb60883bfa8b34e9c252aa`. The technical archive’s DEX, two native libraries and device configuration index matched the extracted app files byte for byte. The archive alone did not establish the full wire frames. The serial examples come from the working gateway implementation. The APK, binaries, customer telemetry, private keys and original archive are not distributed here.

## Android call chain

The decompiled facade in `nl.remeha.service_tool_async.ServiceToolLib` passes calls into `ServiceToolLibJNI`. The native bridge is `libservicetoollib.so`. The state machines reside in `libservice_tool_async.so`. In the supplied arm64 analysis GetStateFactory at 0x61b62c selects the DDR branch for index 1 at 0x61b668 with a DDRStateFactory reference at 0x8c0bf8. Addresses are build-specific. They are not register numbers or wire opcodes.

| App surface | Meaning | Gateway equivalent or limit |
|---|---|---|
| connectAsync(String) | Set up the app transport | Open UART once or connect to the broker |
| discoverBoilerAsync(String) | Start asynchronous appliance discovery | DDRSendingDiscoveryRequest exists. The ESP instead reads identity directly. MQTT discovery advertises an already recognized device |
| identifyBoilerAsync(String) | Determine device attributes | DDRSendingIdentificationRequest and block 16. Validate controller code and parameter type |
| loadDeviceConfigurationAsync, retrieveDeviceConfigurationAsync | Select or obtain versioned configuration | Local profile maps. Re-evaluate the selection if identity changes |
| clearDeviceConfigurationAsync | Manage application configuration cache | No boiler reset implied |
| readAsync(String) | Start a read job | DDRSendingTrendingRequest, DDRSendingStatusRequest, DDRSendingParametersRequest and DDRSendingCountersRequest |
| readAsync for historical data | Separate temporary blockings from lockouts | DDRSendingBlockingsRequest and DDRSendingLockingsRequest |
| writeAsync(String) | Native write entry point | DDRSendingParametersDataModel exists. Use only [[Transactions]] for the supported gateway path |
| commandAsync(String) | Generic app command dispatch | Native reset, service code and dF/dU names exist. No verified general-purpose gateway mapping |
| prepareUpdateFirmwareAsync, prepareSystemForUpdateFirmwareAsync, updateFirmwareAsync, finalizeUpdateFirmwareAsync | App-wide update workflow | No verified DDR firmware-update contract for this controller |
| abortTask, disconnectAsync | Cancel local asynchronous work or disconnect | Stop submitting work and release local resources. Disconnection does not undo a change already sent |

The string arguments belong to the app’s native API. Their full serialization and callbacks have not been independently established for every device. Do not transmit Java names or JSON app arguments on UART. A native symbol is evidence of code presence, not of a supported service on the connected boiler.

## Reproducing the mapping

1. On a local authorized app copy, identify the protocol and controller using the device configuration index. Extract the matching nested profile ZIP. Do not choose the newest profile just because it exists.
2. Within each configurations group, resolve present.name.nr and unit.nr against the matching language file. Read function.byte, bit, invert and expression. For choices, use inline selections or resolve the node-ref to a named list. Keep the underlying numeric code as the stable value.
3. Compare field offsets with the supplied CSV. For PCU-03 P5 this yields 104 parameters, 52 sample entries, four overlapping status entries, two lists of 14 event fields, 11 counters and 34 identification entries across several groups.
4. Compare the app ranges with both the firmware permits map and HA validation. Publish only their tested intersection as writable. New profiles need independent identity, byte order, range, enum and readback tests.

## Home Assistant and local UI

Home Assistant matches discovery on `tele/+/remeha_gateway`. Use a separate config entry and topic per gateway. The dashboard strategy `custom:remeha-gateway-ketel` accepts an entry ID. Its analytics combine local historical samples and an optional household gas meter. The serial payload does not contain a per-boiler household gas reading.

The ESP provides the local settings page at `/calenta`, live view at `/calenta-live`, service report at `/calenta-service` and diagnostic JSON at `/calenta.json`. These legacy path names remain in the generic gateway. The browser uses its own privilege-checked state and save routes. Those routes are UI details. For clients use the signed MQTT contract. Do not publish diagnostic JSON without redacting identities, sessions, journal records and settings.
