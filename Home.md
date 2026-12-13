# Remeha Gateway · developer guide

Build a local client for [Remeha Gateway 1.3.0](https://github.com/RPJacobs/ha-remeha-gateway/releases/tag/v1.3.0). The ESP32 owns the DDR serial port. A Home Assistant integration or another authorized client exchanges MQTT messages with it. An internet connection and the Android app are unnecessary during normal operation.

**Start here for a new client.** Subscribe to the snapshot and result topics, send `sync`, then validate a complete snapshot before decoding it. Run the offline examples first. Use a signed preview before asking the operator to commit one setting. Confirm the final state by reading it back.

| Goal | Guide |
|---|---|
| Find a gateway and receive changes | [[MQTT]] |
| Run a decoder, signed preview and offline tests | [[Python-examples]] |
| Select the right controller and permitted settings | [[Profiles]] |
| Implement the UART reader and CRC | [[Serial-DDR]] |
| Decode temperatures, demand, flame and pressure | [[Live-data]] |
| Understand all 104 PCU-03 P5 parameter definitions | [[Parameters]] |
| Follow a change from baseline to verified storage | [[Transactions]] |
| Read service counters, blocking and lockout history | [[Service-data]] |
| Translate raw status, substatus and fault codes | [[Codes]] |
| Trace the Android app, firmware and HA source | [[Evidence]] |

## What control means

For the Calenta 40L reference with PCU-03 P5, the gateway supports changing P1–P8. These include the maximum heating flow temperature, domestic hot water target, heating and hot water operating mode, comfort behaviour, thermostat anticipation, display mode, pump overrun and brightness. An upper temperature limit does not create heat demand. A measured flame or valve state is an observation, not an actuator command.

This guide covers all implemented controls. It does **not** claim unrestricted factory or installer control. The presence of 104 fields, 128 bytes or a native command symbol does not authorize or verify 104 writes. The driver exposes no supported remote command to force ignition, override protective functions, reset safety lockouts, rewrite appliance identity or install boiler firmware. Do not treat missing operations as successful no-ops.

## Validation scope

The connected reference is one Calenta 40L. Other model entries are based on configuration analysis and simulation. The examples here use synthetic fixtures. A successful offline test proves encoding and validation only. It cannot certify hardware compatibility or that a particular boiler accepted a change.

[Hardware photos and setup](https://github.com/RPJacobs/ha-remeha-gateway#solder-the-esp32-cable) · [Nederlandse installatie](https://github.com/RPJacobs/ha-remeha-gateway/blob/main/README.nl.md) · [Deutsche Installation](https://github.com/RPJacobs/ha-remeha-gateway/blob/main/README.de.md)
