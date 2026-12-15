[⌂ Home](Home) · [Custom serial scripts](Custom-serial-scripts)

# Vehicle commands and ECU addressing

Use vehicle-command blocks when a script implements diagnostic commands handled by a simulated vehicle ECU. These blocks operate at the vehicle-command level rather than matching the complete ELM327 serial exchange.

## Receive vehicle commands or raw Receive?

Use **Receive vehicle commands** for OBD-II, KWP2000, CAN and other vehicle diagnostic payloads. The block reads the current ELM state and normalizes the incoming command before matching it. This includes handling common formatting differences such as spaces, line endings and CAN/ISO-TP framing.

Use **Receive** for raw adapter-level exchanges, such as `AT` commands, initialization messages, prompts or other serial text that is not a vehicle diagnostic payload.

For example, configure a vehicle command trigger as `010C` for the standard OBD-II engine-RPM request. Do not include an ELM prompt or CAN single-frame PCI byte in that configured command. The receive logic extracts the vehicle request payload before matching it, including when CAN automatic formatting is disabled and the scantool sends the PCI byte itself.

The block supports exact and regular-expression matching. It can contain several command triggers. Each trigger can be enabled or disabled, can have a button label, and can be assigned to an outgoing route.

## Routing several commands

For one configured command, connect the Receive vehicle commands block to the response path.

For multiple configured commands:

1. Add one command row for each request.
2. Create and connect an outgoing path for each response.
3. Assign each command row to the corresponding outgoing path in the block editor.
4. Make sure the command is enabled.

When multiple commands are configured, each matched command needs a target route. A command without an assigned route cannot select the intended response path. The editor uses the outgoing linked blocks as route targets.

The optional button label is useful when a script exposes command paths that can be enabled or disabled manually from the block's generated controls.

## Vehicle command responses

A **Vehicle command** block contains the response payload as hexadecimal bytes. Enter the ECU payload, not the ELM327 command that requested it.

For example, a positive response to OBD-II engine-RPM request `01 0C` can start with:

```text
41 0C 0F A0
```

The first byte is the positive response service (`41`), the next byte is the PID (`0C`), and the last two bytes contain the RPM value. OBD-II engine speed is decoded as `((A × 256) + B) / 4`; `0F A0` therefore represents 1000 rpm.

The emulator applies the selected ECU's response addressing and protocol handling. Do not add a CAN arbitration identifier or ISO-TP PCI byte to the vehicle-command payload unless the block's documented payload field explicitly asks for it. The ECU container is responsible for matching the configured diagnostic addressing context.

## ECU containers

An **ECU** block is a container for the blocks belonging to one simulated ECU. It provides these settings:

| Setting | Meaning |
|---|---|
| **Query addresses** | Address or address pattern accepted for incoming diagnostic requests. |
| **Response address** | Address used by the simulated ECU when responding. |
| **Protocols** | Diagnostic protocols for which this ECU is active. |
| **Wait for protocol** | When enabled, the ECU path waits if the scantool has not selected one of the configured protocols. This is enabled by default. |

Place the ECU's Start, Receive vehicle commands, Vehicle command and related blocks inside the ECU container. Keep unrelated ECU flows in separate ECU containers. ECU containers must not be nested inside other ECU containers.

### Typical address defaults

When addresses are left unspecified, the implementation can derive defaults from the selected protocol. The following are the current defaults in the application:

| Protocol family | Query address | Response address |
|---|---:|---:|
| SAE J1850 PWM, SAE J1850 VPW, ISO 9141-2 | `F1` | `6A` |
| KWP2000 (5-baud or fast init) | `F1` | `33` |
| CAN 11-bit | `7DF` | `7E8` |
| CAN 29-bit, non-J1939 | `18DB33F1` | `18DAF110` |
| J1939 | `18EAFFF9` | `18E8FF00` |

These are protocol defaults, not a guarantee that every vehicle uses those addresses. Use the addresses required by the vehicle or scantool when implementing a vehicle-specific ECU. Query-address patterns can use `?` as a wildcard for matching address nibbles.

### Examples

**Standard 11-bit OBD-II CAN**

- Protocol: ISO 15765-4, CAN 11-bit ID, 500 kBit/s (or another supported 11-bit CAN protocol).
- Query address: `7DF`.
- Response address: `7E8`.

**KWP2000 fast init**

- Protocol: ISO 14230-4 KWP2000 fast init.
- Query address: `F1`.
- Response address: `33`.

**Nissan Leaf example**

The included Nissan Leaf script uses an ECU container configured with query address `797`, response address `79A`, and CAN protocol values corresponding to the configured CAN variants. Its command paths include requests such as `221183` and `221103`.

## Protocol selection

The scantool's selected protocol must be compatible with the ECU container. For a test that targets a specific protocol, configure that protocol in the ECU block and in the scantool. Keep **Wait for protocol** enabled when the ECU should remain pending until the correct protocol is selected.

The available ELM protocol names are listed in **Settings → ELM327 → Protocol**. The protocol is separate from the transport: Bluetooth, BLE and Wi-Fi only carry the serial exchange.

## Troubleshooting vehicle-command matching

| Symptom | Check |
|---|---|
| Receive block does not match `010C` | Use Receive vehicle commands, not raw Receive, for a vehicle diagnostic payload. Check the command spelling and enabled state. |
| Request arrives on the wrong path | Check each trigger's target route and the links leaving the receive block. |
| ECU path remains waiting | Check the selected protocol and the ECU block's protocol list. |
| ECU does not respond with the expected address | Check query and response addresses against the scantool's active header and the vehicle protocol. |
| A script matches a request but the response is invalid | Check that the Vehicle command payload contains only the intended response bytes and valid hexadecimal pairs. |

For the block types and general graph editing workflow, see [Editor and block reference](Custom-serial-script-editor).
