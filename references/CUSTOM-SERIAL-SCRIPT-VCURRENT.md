# Custom Serial Script JSON Format — Version 1.0

This document is the authoring reference for files imported by the ELM327SimAndroid Custom Serial Script editor. It describes the JSON structure, every supported block type, expressions, execution semantics, and layout conventions needed to generate a script without reading the application source.

The format identifier is:

- Schema: `autodiag/sim/elm327/serialscript`
- Version: numeric `1.0`

Generate the schema above and the JSON number `1` or `1.0`. The importer compares the numeric version to 1.0.

## For AI script generators

1. Return one complete, strict JSON document when asked to generate a script. Put explanations outside the JSON only if requested. Do not put comments or Markdown fences in an imported file.
2. Use the exact block types and field names below. Give every block a unique positive integer ID, a `content` object and a readable `view` position.
3. For vehicle polling, use `start → recv_vehicle_commands → vehicle_command → recv_vehicle_commands`. Set `timeoutMs` to 0 for an indefinite receive. Use one receive per command or assign each command a linked `targetId` when using one receive for several commands.
4. Put request service/PID bytes in `commands[].command` and response bytes in `vehicle_command.content.text`. Use verified vehicle data for addresses, payloads and scaling. For standard OBD examples, a 1000 rpm response to `010C` is `410C0FA0` and a 10 km/h response to `010D` is `410D0A`.
5. Check every flow endpoint, container membership, route, payload and expression before returning the document. The complete examples in section 6 are starting points. See section 7 for the checklist.

This reference describes the custom serial script format, separate from the Lua ECU scripting interface. The application source for this format is under `app/src/main/java/com/github/autodiag2/elm327emu/sim/script/`.

## 1. Complete document structure

A script is a JSON object with four top-level fields:

| Field | Type | Meaning |
|---|---|---|
| `schema` | string | Must be `autodiag/sim/elm327/serialscript`. |
| `version` | number | Must be `1.0`. |
| `sources` | array | Optional source/reference metadata. Keep it at the document root, beside `content`. |
| `content` | object | Contains the block definitions and directed links. |

Minimal valid document:

~~~json
{
  "schema": "autodiag/sim/elm327/serialscript",
  "version": 1.0,
  "sources": [],
  "content": {
    "block": [
      {
        "id": 1,
        "type": "start",
        "content": {
          "name": "Start"
        },
        "view": {
          "x": 40,
          "y": 40
        }
      }
    ],
    "flow": []
  }
}
~~~

### 1.1 Content object

| Field | Type | Meaning |
|---|---|---|
| `block` | array of objects | All blocks in the script, including blocks nested inside containers. |
| `flow` | array of objects | Directed links between blocks. Each link has integer `from` and `to` IDs. |

Each block ID must be unique across the entire document, including nested containers. Use positive integers and keep IDs stable when editing an existing script. Positive IDs are especially important for shadow targets, which the importer accepts only when greater than zero.

A flow link is:

~~~json
{ "from": 1, "to": 2 }
~~~

It means execution can advance from block 1 to block 2. Links are directional. Do not create a link to a Start block. Keep links within a single execution scope: connect sibling blocks to sibling blocks, and connect a container or ECU block to blocks in its parent scope. A container's children have their own independent internal flow.

### 1.2 Block object

Every block object has these fields:

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `id` | integer | yes | Unique block ID. |
| `type` | string | yes | One of the exact type names in the block reference below. |
| `content` | object | yes | Type-specific values. |
| `view` | object | no | Position on the canvas: `x` and `y` numbers. |
| `advancedMode` | boolean | no | Persist the block's advanced-settings switch as enabled. Usually omit or set false unless required. |
| `expressions` | object | no | Dynamic configuration overrides, keyed by configuration property. See Expressions. |

Example:

~~~json
{
  "id": 2,
  "type": "vehicle_command",
  "content": {
    "name": "Engine speed response",
    "timeoutMs": 0,
    "text": "41 0C 0F A0",
    "interpret_esc": false
  },
  "view": {
    "x": 40,
    "y": 204
  }
}
~~~

Each block needs a `content` object, even when it has no type-specific fields. Unknown block types are reported as import errors. The importer builds block models before resolving container membership and links, so a container may refer to a child whose object appears later in the block array. For readability, put container definitions before their children and use stable, explicit IDs.

The importer reads `view.x` and `view.y` independently when they are finite numbers. Omitted or non-finite coordinates leave the app's fallback position for that coordinate in place.

### 1.3 Sources metadata

The optional `sources` array is for provenance, not runtime behavior. It is not nested inside `content`.

Each entry should be an object. There is no fixed set of accepted keys; metadata is preserved and shown in the editor's **Show sources** popup. The popup uses `title`, `name`, or `label` as the heading (in that order), and displays common fields first:

- `url`
- `date`
- `published`
- `accessed`
- `author`
- `authors`
- `publisher`
- `version`
- `type`
- `vehicle`
- `description`

Any other fields are also displayed. Nested objects and arrays are formatted as JSON. URLs are made clickable.

Recommended format:

~~~json
{
  "sources": [
    {
      "title": "Vehicle service manual",
      "url": "https://example.org/service-manual",
      "date": "2024-06-01",
      "accessed": "2026-12-15",
      "author": "Vehicle manufacturer",
      "type": "Service manual",
      "vehicle": "Example model",
      "description": "Diagnostic request and response reference",
      "pages": "12-14"
    }
  ]
}
~~~

All values in this example are placeholders; replace them with actual source information before including it in a real script. Use real sources and dates. Do not invent references. If the script has no external references, use an empty array.

## 2. Block type reference

The type string is case-sensitive. The JSON names below are the canonical names written by the app. A few old names are accepted as import aliases; use the canonical name in newly generated files.

### 2.1 Execution and communication

#### `start`

Entry point for an execution scope. It completes immediately and advances along its outgoing links. A scope may contain multiple Start blocks; each starts an independent execution path.

Content:

| Field | Type | Default |
|---|---|---|
| `name` | string | `"Start"` |

~~~json
{
  "id": 1,
  "type": "start",
  "content": { "name": "Start" }
}
~~~

Start has no incoming port. Never use it as the destination of a flow link.

#### `delay`

Waits for a duration, then completes and advances.

| Field | Type | Default | Effect |
|---|---|---:|---|
| `name` | string | `"Delay"` | Display name. |
| `timeoutMs` | integer | `10` | Delay duration in milliseconds. |

~~~json
{
  "id": 2,
  "type": "delay",
  "content": {
    "name": "Wait 100 ms",
    "timeoutMs": 100
  }
}
~~~

This field is a duration, not a receive deadline. A value of zero results in an effectively immediate delay.

#### `send`

Writes the interpolated text to the serial client and then advances. This is for ELM/serial text or bytes, not a diagnostic vehicle payload. Hex-looking text is sent as ASCII characters. Use `\xHH` escapes with `interpret_esc: true` for individual raw bytes.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Send"` | Display name. |
| `timeoutMs` | integer | `0` | Serialized compatibility/configuration field; it does not delay this immediate send operation. |
| `text` | string | `""` | Text/byte template to send. Variable interpolation is performed first. |
| `interpret_esc` | boolean | `true` | If true, decode supported backslash escapes. If false, encode the resulting text as ISO-8859-1 bytes. |

Supported escapes when `interpret_esc` is true (these are the characters in the string after JSON decoding):

| Escape | Byte |
|---|---:|
| `\r` | carriage return, 0x0D |
| `\n` | line feed, 0x0A |
| `\t` | tab, 0x09 |
| `\0` | NUL, 0x00 |
| `\\` | backslash, 0x5C |
| `\xHH` | byte represented by two hexadecimal digits |

In JSON, write a literal backslash as `\\`. For example, `"OK\\r\\n>"` passes the escape sequences to the app. JSON escapes such as `"OK\r\n>"` instead decode to control characters during JSON parsing. Unknown serial escapes retain the backslash.

Example:

~~~json
{
  "id": 3,
  "type": "send",
  "content": {
    "name": "ELM prompt",
    "timeoutMs": 0,
    "text": "READY\\r\\n>",
    "interpret_esc": true
  }
}
~~~

#### `recv`

Waits for incoming serial messages. On a match, it completes and advances. Input is framed on carriage return (CR). Partial messages are buffered until CR arrives. A line feed (LF) immediately after CR can be included in the message, and the matcher also tries CR/LF messages without the final LF. A line feed alone does not dispatch a message. Use `recv_vehicle_commands` for normalized diagnostic requests.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Recv"` | Display name. |
| `timeoutMs` | integer | `0` | Positive value is the deadline for a linked receive block. Zero means no deadline. A root receive block waits indefinitely. |
| `match` | string | `"regex"` | `"exact"` or `"regex"`. |
| `ignoreCase` | boolean | `false` | Case-insensitive comparison / regular expression. |
| `restartOnUnmatch` | boolean | `true` | On a non-matching message, restart the receive wait rather than consuming the path as a failure. See behavior below. |
| `text` | string | `""` | Expected text or regular expression. |
| `interpret_esc` | boolean | `true` | Decode escapes in the expected text/pattern before matching. |

Match modes:

- `exact`: compare the full received message with the expected byte sequence. If `ignoreCase` is true, compare their ISO-8859-1 text representations without case sensitivity.
- `regex`: use a Kotlin/JVM regular expression and succeed when it matches any substring of the received message. If `interpret_esc` is true, decode escape sequences before compiling the expression.

For regex patterns, `interpret_esc: false` lets the regex engine handle backslashes. Escape each backslash for JSON. For example, the JSON string `"^AT[0-9]+\\r$"` matches an AT command with digits followed by a carriage return.

A receive with no incoming link in its scope waits indefinitely even if `timeoutMs` is positive. A linked receive with a positive timeout can fail on expiry. Zero disables the timeout. With `restartOnUnmatch: true`, an unmatching message delivered to the script re-arms the receive. If a gate is directly linked after it, the old path can fail so the gate can evaluate that outcome while the new receive waits. With false, an unlinked receive keeps waiting and a linked receive fails on an unmatching message. An explicit `start` link makes a receive linked even if it is the first receive in the flow.

With the simulator overlay, a request that matches no currently waiting script receive can fall through to the regular simulator. A script receive therefore cannot rely on seeing every unmatched request.

Example:

~~~json
{
  "id": 4,
  "type": "recv",
  "content": {
    "name": "Wait for OK",
    "timeoutMs": 3000,
    "match": "exact",
    "ignoreCase": true,
    "restartOnUnmatch": true,
    "text": "OK\\r",
    "interpret_esc": true
  }
}
~~~

#### `vehicle_command`

Builds a vehicle diagnostic response payload. The emulator applies protocol-specific framing and ELM formatting when returning it. The payload is hexadecimal bytes, not ASCII hex text to be transmitted literally. `interpret_esc` does not change this hex parsing.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Vehicle command"` | Display name. |
| `timeoutMs` | integer | `0` | Serialized configuration field; command payload generation is immediate. |
| `text` | string | `""` | Hexadecimal response payload. |
| `interpret_esc` | boolean | `false` | Retained for compatibility; vehicle payload parsing is hexadecimal, not escape-decoded serial text. |
| `signalValue` | number | signal minimum or `0` | Optional current value when a `customSignal` configuration is present. |
| `customSignal` | object | absent | Optional embedded signal definition. |

The vehicle payload is parsed after interpolation. It must contain at least one complete byte. The parser removes `0x` (case-insensitive) and whitespace, commas, semicolons, colons, underscores and hyphens, then requires an even number of hexadecimal digits. Include only diagnostic payload bytes. The emulator handles CAN identifiers and ISO-TP framing according to the active ELM state.

~~~json
{
  "id": 5,
  "type": "vehicle_command",
  "content": {
    "name": "Engine speed response",
    "timeoutMs": 0,
    "text": "41 0C 0F A0",
    "interpret_esc": false
  }
}
~~~

The example payload is a Mode 01 PID 0C response. Choose response bytes based on the vehicle-specific command definition and encoding, not just the display name.

Legacy import alias: `send_obd`. Always generate `vehicle_command`.

#### `recv_vehicle_commands`

Receives vehicle diagnostic requests and matches them against configured commands. The engine normalizes the request using the active ELM/CAN settings. With CAN auto-format off, it extracts a supported ISO-TP single-frame payload. This receive parser does not reassemble multi-frame requests. Use this block for OBD/vehicle-specific request matching.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Receive vehicle commands"` | Display name. |
| `timeoutMs` | integer | `0` | Positive deadline when this is a linked receive. Zero means no deadline. |
| `match` | string | `"exact"` | `"exact"` or `"regex"`, applied to normalized command text. |
| `ignoreCase` | boolean | `true` | Ignore hexadecimal letter case while matching. |
| `restartOnUnmatch` | boolean | `true` | Re-arm the receive wait on an unmatching message. |
| `interpret_esc` | boolean | `true` | Escape handling for configured command patterns. |
| `commands` | array | one `010C` trigger | Configured requests and optional output routes. |

Each command object:

| Field | Type | Default | Effect |
|---|---|---|---|
| `command` | string | `"010C"` | Request payload/pattern, e.g. `"010C"`, without CAN ID or ISO-TP PCI. |
| `targetId` | integer | absent | Destination block ID for this command when multiple command entries are configured. It must identify an outgoing linked block. |
| `enabled` | boolean | `true` | Whether the command trigger is active. |
| `buttonLabel` | string | `""` | Label for this command's toggle button. An empty label uses the command text. |

For a single command entry, the block follows all outgoing links and `targetId` is ignored. For multiple entries, assign each enabled command a `targetId` that is an outgoing linked block. If multiple entries match the same input, their distinct target IDs are advanced. A multi-entry match without any target IDs fails. Missing, empty or entirely blank commands restore the default `010C` entry on import. Disabled entries still count toward the number of entries for routing.

When there is more than one command, the block displays a toggle button for each entry. Toggling changes that entry's `enabled` state, including while the script runs. Disabled commands do not match requests. The state is included when the script is saved. The button controls the command entry even if several entries share a target.

Example with two request routes:

~~~json
{
  "id": 6,
  "type": "recv_vehicle_commands",
  "content": {
    "name": "Select requested PID",
    "timeoutMs": 0,
    "match": "exact",
    "ignoreCase": true,
    "restartOnUnmatch": true,
    "interpret_esc": true,
    "commands": [
      {
        "command": "010C",
        "targetId": 7,
        "enabled": true,
        "buttonLabel": "Engine RPM"
      },
      {
        "command": "010D",
        "targetId": 8,
        "enabled": true,
        "buttonLabel": "Vehicle speed"
      }
    ]
  }
}
~~~

For matching, the engine can test compact and space-separated command forms, including forms with line endings. Exact matching compares the complete candidate. The request parser splits recognized multi-PID services into individual requests where the parameter length permits. Anchor regular expressions when a full-command match is required.

If the block is inside an ECU container, request-address and protocol matching are checked against that ECU before command matching. The configured command is the service/PID-level query; CAN arbitration IDs, headers, and PCI bytes are handled by the active ELM/protocol configuration.

#### `client_connected` and `client_disconnected`

Wait for a client connection or disconnection event, then complete and advance.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Client connected"` / `"Client disconnected"` | Display name. |
| `timeoutMs` | integer | `0` | Positive deadline; zero means wait indefinitely. |

~~~json
{
  "id": 9,
  "type": "client_connected",
  "content": {
    "name": "Wait for client",
    "timeoutMs": 10000
  }
}
~~~

`client_disconnected` has the same structure and waits for the corresponding disconnect event.

### 2.2 Vehicle signal responses

#### Signal configuration object

`customSignal` is used by `custom_signal` and can also be embedded in `vehicle_command`. It defines how a physical slider value maps into a bit field in a diagnostic response payload.

| Field | Type | Default when missing on import | Meaning |
|---|---|---:|---|
| `name` | string | `"Signal"` | Signal display name. |
| `unit` | string | `""` | Physical unit label. |
| `min` | number | `0` | Minimum physical value. |
| `max` | number | `255` | Maximum physical value. |
| `step` | number | `1` | Slider increment; must be finite and greater than zero. |
| `byteOffset` | integer | `2` | Zero-based byte index in the payload where the signal field starts. |
| `bitOffset` | integer | `0` | Bit offset from the start byte; valid range 0–7. |
| `bitLength` | integer | `8` | Number of bits used; valid range 1–32. |
| `byteOrder` | string | `"LITTLE_ENDIAN"` | `"BIG_ENDIAN"` or `"LITTLE_ENDIAN"`. |
| `bitOrder` | string | `"LSB0"` | `"MSB0"` or `"LSB0"`; chooses the bit numbering within each byte. |
| `messageType` | string | `"VEHICLE_COMMAND"` | Signal source family. Supported merger values are `"OBD"`, `"CAN"`, and `"VEHICLE_COMMAND"`. A `custom_signal` block is forced to `"VEHICLE_COMMAND"`. |
| `valueRangeManual` | boolean | `false` | UI metadata indicating that the physical range was manually chosen. |
| `valueStepManual` | boolean | `false` | UI metadata indicating that the step was manually chosen. |

For portable JSON, explicitly write `byteOrder` and `bitOrder`. When a `customSignal` object is present, missing fields import as shown in the table. A missing object on `custom_signal` uses the constructor defaults, which are BIG_ENDIAN and MSB0 for these two fields. Payload offsets are zero-based. The selected field must fit entirely inside the base payload.

The physical value is clamped to `min..max`. For `custom_signal`, `signalValueExpression` converts it using `$input`. The result must be finite, is rounded to an integer, and must fit in `0..(2^bitLength - 1)`. A `vehicle_command` with `customSignal` uses the physical value directly as the raw value. Bits outside the mask are preserved.

Bit placement starts at `byteOffset`. For each index `i` from 0 through `bitLength - 1`, the destination byte is `byteOffset + (bitOffset + i) / 8` using integer division. The within-byte bit is `(bitOffset + i) % 8` for LSB0 and `7 - ((bitOffset + i) % 8)` for MSB0. The source bit is `i` for LITTLE_ENDIAN and `bitLength - 1 - i` for BIG_ENDIAN. This definition applies across byte boundaries. The full field must fit in the payload.

#### `custom_signal`

Defines and sends a custom signal encoded into a hexadecimal vehicle response payload. It is a signal-source block and can be linked into a `signal_multiplexer`.

| Field | Type | Default |
|---|---|---|
| `name` | string | `"Custom Signal"` |
| `text` | string | `"410000"` |
| `timeoutMs` | integer | `0` |
| `signalValue` | number | `customSignal.min` |
| `signalValueExpression` | string | `"$input"` |
| `customSignal` | object | default signal configuration |

`text` is the complete base response payload before the signal field is written. `signalValue` is the current physical value. `signalValueExpression` receives the physical value as `$input` and must return the raw unsigned integer to encode. It supports the expression language below. Use `"$input"` for a 1:1 mapping.

Example: encode a physical value in tenths (e.g. 12.3 becomes raw 123):

~~~json
{
  "id": 10,
  "type": "custom_signal",
  "content": {
    "name": "Battery current",
    "text": "62 11 83 00 00",
    "timeoutMs": 0,
    "signalValue": 12.3,
    "signalValueExpression": "($input + 100) * 10",
    "customSignal": {
      "name": "Battery current",
      "unit": "A",
      "min": -100,
      "max": 100,
      "step": 0.1,
      "byteOffset": 3,
      "bitOffset": 0,
      "bitLength": 16,
      "byteOrder": "BIG_ENDIAN",
      "bitOrder": "MSB0",
      "messageType": "VEHICLE_COMMAND",
      "valueRangeManual": true,
      "valueStepManual": true
    }
  }
}
~~~

The example's 16-bit field begins at byte index 3. Its raw mapping must yield a non-negative integer fitting in 16 bits; the example is illustrative and should only be used where the selected physical range and conversion make sense for the real protocol.

#### `send_signal`

Sends an existing simulator OBD signal generated by the native simulator. This is not a custom byte-field definition.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Send signal"` | Display name. |
| `signalPath` | string | `""` | Exact signal path returned by the simulator's signal catalogue. |
| `signalValue` | number | `0` | Physical signal value to generate. |
| `signalMin` | number | absent | Optional lower slider-range override. |
| `signalMax` | number | absent | Optional upper slider-range override. |

~~~json
{
  "id": 11,
  "type": "send_signal",
  "content": {
    "name": "Engine speed",
    "signalPath": "REPLACE_WITH_EXACT_SIM_SIGNAL_PATH",
    "signalValue": 1000,
    "signalMin": 0,
    "signalMax": 8000
  }
}
~~~

The path must exist in the active simulator's signal catalogue. Do not invent paths. Prefer `custom_signal` when the required response is vehicle-specific and is not an existing native simulator signal. `send_signal` uses the signal's native OBD response encoder and can be used as an input to a signal multiplexer.

#### `signal_multiplexer`

Combines compatible incoming signal-source blocks into one vehicle response. Connect signal source blocks to the multiplexer with links ending at the multiplexer; connect the multiplexer to the next execution block using its outgoing link.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Signal multiplexer"` | Display name. |
| `timeoutMs` | integer | `0` | Serialized field shown in advanced settings. The current gate-wait execution path does not enforce it as a deadline; do not depend on it for timeout behavior. |
| `text` | string | `""` | Reserved compatibility field; leave empty. |
| `interpret_esc` | boolean | `false` | Reserved compatibility field; leave false. |
| `optimizeMultipleObdPids` | boolean | `false` | Enable special multi-PID OBD response optimization. |

Normal merge mode (`optimizeMultipleObdPids: false`):

- Every source must produce a response of the same length and compatible message type.
- The unmodified baseline bytes must agree outside the bits owned by signal masks.
- Signal masks must not overlap.
- Each source's selected signal bits are merged into one response payload.

Optimized multi-PID mode (`true`):

- Intended for compatible Mode 01 (service 01) or Mode 02 (service 02) OBD signals over CAN.
- Supports at most six distinct PID sources.
- The requested command set must exactly match the linked source PID set.
- Do not use this mode for arbitrary vehicle-command payloads or mixed message types.

A signal source linked to a multiplexer suppresses its individual transmission. Connect each source to the multiplexer and let the multiplexer send the combined response. For example, a receive can branch to several signal sources that all link to the same multiplexer.

All linked source blocks must be signal sources: `send_signal`, `custom_signal`, or a `vehicle_command` with an embedded `customSignal`. For `custom_signal`, the merger identifies an OBD source from a base payload starting with 41–4A. Optimized mode requires OBD sources and an OBD response service of 41 or 42.

~~~json
{
  "id": 12,
  "type": "signal_multiplexer",
  "content": {
    "name": "Merge response signals",
    "timeoutMs": 0,
    "text": "",
    "interpret_esc": false,
    "optimizeMultipleObdPids": false
  }
}
~~~

### 2.3 Containers and ECU addressing

#### `container`

A visual and execution container. Its children are ordinary blocks listed in the container's `content.blocks` array. The child blocks remain separate entries in the global `content.block` array and are positioned relative to the container.

| Field | Type | Default |
|---|---|---|
| `name` | string | `""` |
| `blocks` | array of integer IDs | `[]` |

~~~json
{
  "id": 20,
  "type": "container",
  "content": {
    "name": "Battery diagnostics",
    "blocks": [21, 22, 23]
  },
  "view": {
    "x": 400,
    "y": 40
  }
}
~~~

Rules:

- Every child ID in `blocks` must exist in the global block array.
- A child belongs to at most one container. Do not use self-references or containment cycles.
- A nested regular container is allowed.
- Use `view.x` and `view.y` on each child for its position relative to its immediate parent container.
- Links within the child scope connect child siblings. The container's parent-scope links connect to the container block itself.
- When a container executes, its child scope is started. Explicit Start blocks inside the container are recommended.
- The container advances when its child paths finish. The current back-propagation logic can mark the container successful after a child fails. Inspect the child state and log for failures.

Do not also serialize a `parent` field on a child. Parent relationships are rebuilt from each container's `content.blocks` list.

#### `ecu`

An ECU container is a specialized container that scopes diagnostic requests and responses to a protocol and address mapping.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `""` | ECU label. |
| `blocks` | array of integer IDs | `[]` | Child block IDs, same rules as `container`. |
| `queryAddresses` | string | `""` | Tester/request destination address pattern(s). |
| `responseAddress` | string | `""` | ECU response address(es). |
| `protocols` | array of integers | `[]` | Allowed ELM protocol numbers. Empty means any protocol. |
| `waitForProtocol` | boolean | `true` | If the current protocol is not allowed, wait for a matching protocol instead of failing immediately. |

Supported protocol/address families:

| ELM protocol | Address family | Default query address | Default response address |
|---:|---|---|---|
| 1, 2, 3 | K-line | `F1` | `6A` |
| 4, 5 | K-line | `F1` | `33` |
| 6, 8, 11, 12 | CAN 11-bit | `7DF` | `7E8` |
| 7, 9 | CAN 29-bit | `18DB33F1` | `18DAF110` |
| 10 | CAN 29-bit | `18EAFFF9` | `18E8FF00` |

Address syntax:

- K-line address: two hexadecimal digits, e.g. `F1` or `6A`.
- CAN 11-bit address: three hexadecimal digits, e.g. `7DF` or `7E8`.
- CAN 29-bit address: eight hexadecimal digits, e.g. `18DB33F1`.
- A short two-digit response address is also accepted for CAN 29-bit addressing and is combined with the request context.
- Query address patterns may contain `?` wildcard nibbles. Response addresses must be concrete hexadecimal addresses.
- Multiple tokens may be separated by spaces, commas, or semicolons. Prefer one address per address family; multiple same-family entries are ambiguous and the first matching token is selected.

Blank query or response addresses use the defaults for the active protocol. Explicitly set both fields when modeling a non-default ECU. Choose the address family to match the selected protocol. An ECU's response address is not the tester address.

Nested ECU containers fail at execution. Do not put an `ecu` block inside another `ecu` block, even through a regular container. A regular `container` may contain an ECU container. Protocol 0 is not retained in the imported `protocols` list. Use positive ELM protocol numbers. A short two-digit CAN 29-bit response address is combined with the query context. For a short response address, the query's target byte must match it.

Example:

~~~json
{
  "id": 30,
  "type": "ecu",
  "content": {
    "name": "Battery controller",
    "blocks": [31, 32, 33],
    "queryAddresses": "79A",
    "responseAddress": "7A2",
    "protocols": [6],
    "waitForProtocol": true
  },
  "view": {
    "x": 400,
    "y": 40
  }
}
~~~

This example uses 11-bit CAN addresses. Replace them with verified addresses for the target vehicle. If the current ELM protocol is outside `protocols`, `waitForProtocol: true` waits until it changes to an allowed protocol; false marks the ECU path failed and allows failure-aware downstream gates to evaluate.

### 2.4 Logic, branching, and diagnostics

#### `and`, `or`, `xor`, `not`, and `join`

These are gate blocks. Their incoming flow links define their inputs; their content only contains a display name.

~~~json
{
  "id": 40,
  "type": "and",
  "content": { "name": "All requests completed" }
}
~~~

Semantics:

| Type | Completes successfully when | Fails when |
|---|---|---|
| `and` | Every incoming block succeeds. | Any incoming block fails. |
| `or` | At least one incoming block succeeds, after all incoming paths have finished. | All incoming blocks fail. |
| `xor` | Exactly one incoming block succeeds, after all incoming paths have finished. | No input succeeds or more than one succeeds. |
| `not` | All incoming blocks fail. | Any incoming block succeeds. |
| `join` | All incoming paths have finished, regardless of success/failure. | It does not fail based on its input states. |

Gate outcomes are evaluated after all inputs have reached a final state. A gate with no inputs is not useful; always connect at least one incoming block.

Use `join` to synchronize branches. The other gates calculate a block success/failure state. In the current engine, a gate that fails can still advance along its outgoing links. A failed operation with a directly linked gate can also advance along its other outgoing links. Without a directly linked gate, failure propagation can jump to the nearest reachable gate. Test the intended paths because gate failure can still lead to a response.

#### `path_router`

A router has one outgoing link per selectable branch. The editor displays path buttons for the outgoing targets. A disabled path is skipped during execution.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Path router"` | Display name. |
| `disabledPaths` | array of integer IDs | `[]` | Outgoing target block IDs currently disabled. |
| `buttonLabels` | object | `{}` | Map from target ID as a string to the displayed button label. |

~~~json
{
  "id": 41,
  "type": "path_router",
  "content": {
    "name": "Select operation",
    "disabledPaths": [43],
    "buttonLabels": {
      "42": "Read battery",
      "43": "Read charger"
    }
  }
}
~~~

Every ID in `disabledPaths` and every key in `buttonLabels` should identify an actual outgoing target. If a path is enabled/disabled in the UI, the ID is stored in `disabledPaths`. The button label is optional; the UI has a numeric fallback. Flow links define which routes exist.

#### `log`

Appends a message to the script's execution log and advances.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Log"` | Display name. |
| `text` | string | `""` | Message template; variable interpolation is applied. |
| `level` | string | `"debug"` | One of `"none"`, `"error"`, `"warning"`, `"info"`, `"debug"`. |

~~~json
{
  "id": 42,
  "type": "log",
  "content": {
    "name": "Trace request",
    "text": "Active protocol: $proto",
    "level": "info"
  }
}
~~~

#### `variable_write`

Evaluates a value expression and assigns the result to a script variable. It then advances.

| Field | Type | Default | Effect |
|---|---|---|---|
| `name` | string | `"Write variable"` | Display name. |
| `variable` | string | `""` | Variable name to assign. |
| `value` | string | `""` | Expression to evaluate. |

Variable names must match `[A-Za-z_][A-Za-z0-9_]*`. Do not assign to the engine-managed names `eol`, `proto`, `spaces`, `headers`, `protostr`, or `input`.

~~~json
{
  "id": 43,
  "type": "variable_write",
  "content": {
    "name": "Calculate raw value",
    "variable": "rawTemperature",
    "value": "($temperature + 40) * 2"
  }
}
~~~

#### `variable_controller`

Provides a slider input and computes one or more script variables from that input. Drive definitions are evaluated in array order, so a later drive can refer to a variable created by an earlier drive.

| Field | Type | Default |
|---|---|---|
| `name` | string | `"Variable controller"` |
| `inputValue` | number | `0` |
| `inputMinimum` | number | `0` |
| `inputMaximum` | number | `100` |
| `inputAdvancedMode` | boolean | `false` |
| `drives` | array | `[]` |

Keep `inputValue` within `inputMinimum..inputMaximum` when generating JSON. The editor clamps slider changes to that range. On execution, the controller sets `$input` and evaluates the drives in array order. RANDOM and CYCLE advance when the controller executes. They do not run on a timer. Each drive has a `target` variable name and one of the following `type` values.

**CURVE**

Maps the controller input through piecewise-linear interpolation between points. Values before the first point use its Y value; values after the last point use the last Y value.

| Field | Type | Meaning |
|---|---|---|
| `type` | string | `"CURVE"`. |
| `target` | string | Variable to assign. |
| `points` | array | Ordered or unordered points `{"x": number, "y": number}`; the app sorts by X. In the exported normalized representation, Y values are fractions from 0 to 1. |
| `minimum` | number | Physical output minimum. |
| `maximum` | number | Physical output maximum. |
| `normalizedOutput` | boolean | Use `true` for the normalized point representation described here. |
| `minimumExpression` | string | Optional dynamic expression for output minimum. |
| `maximumExpression` | string | Optional dynamic expression for output maximum. |
| `xUnit` | string | Input-axis unit label. |
| `yUnit` | string | Output-axis unit label. |
| `advancedMode` | boolean | UI advanced-mode state for the drive. |

When `normalizedOutput` is true, a point with Y=0 maps to the resolved minimum and Y=1 maps to the resolved maximum. The output is linearly interpolated between points.

~~~json
{
  "type": "CURVE",
  "target": "coolantTemperature",
  "points": [
    { "x": 0, "y": 0.0 },
    { "x": 50, "y": 0.25 },
    { "x": 100, "y": 1.0 }
  ],
  "minimum": -40,
  "maximum": 150,
  "normalizedOutput": true,
  "minimumExpression": "",
  "maximumExpression": "",
  "xUnit": "%",
  "yUnit": "°C",
  "advancedMode": false
}
~~~

Keep every point's X coordinate inside the controller input range. Points outside that range are removed when the controller executes. Provide at least two distinct X points for a useful curve.

**RANDOM**

Returns a uniformly distributed random number in the configured range each time the controller executes.

| Field | Type | Meaning |
|---|---|---|
| `type` | string | `"RANDOM"`. |
| `target` | string | Variable to assign. |
| `minimum` | number | Inclusive lower bound. |
| `maximum` | number | Upper bound. |
| `seed` | integer | Random generator seed; defaults to 0. |

~~~json
{
  "type": "RANDOM",
  "target": "noise",
  "minimum": -1,
  "maximum": 1,
  "seed": 12345
}
~~~

**CYCLE**

Produces a sequence of values. Without a legacy `values` array, it interpolates a sequence of `gearCount` equally spaced values between `minimum` and `maximum`. With the default `reverse: true`, the sequence ascends and then descends, for example 0, 1, 2, 3, 2, 1, then repeats.

| Field | Type | Meaning |
|---|---|---|
| `type` | string | `"CYCLE"`. |
| `target` | string | Variable to assign. |
| `minimum` | number | Sequence minimum. |
| `maximum` | number | Sequence maximum. |
| `gearCount` | integer | Number of points from minimum to maximum; minimum effective value is 1. |
| `index` | integer | Initial sequence index; defaults to 0. |
| `minimumExpression` | string | Optional dynamic minimum. |
| `maximumExpression` | string | Optional dynamic maximum. |
| `reverse` | boolean | Whether to reverse direction at the end of the sequence; defaults to true. |
| `values` | array of strings | Optional legacy sequence of expressions. When present, these expressions are evaluated in order instead of using the numeric range. |

~~~json
{
  "type": "CYCLE",
  "target": "gear",
  "minimum": 1,
  "maximum": 5,
  "gearCount": 5,
  "index": 0,
  "minimumExpression": "",
  "maximumExpression": "",
  "reverse": true
}
~~~

**EXPRESSION**

Evaluates an expression and assigns its result to the target variable.

| Field | Type | Meaning |
|---|---|---|
| `type` | string | `"EXPRESSION"`. |
| `target` | string | Variable to assign. |
| `expression` | string | Expression to evaluate. |

~~~json
{
  "type": "EXPRESSION",
  "target": "rawValue",
  "expression": "$input * 10"
}
~~~

The expression may also be written as an assignment such as `"$rawValue = $input * 10"`; the matching target assignment prefix is stripped before evaluation.

A complete variable controller:

~~~json
{
  "id": 44,
  "type": "variable_controller",
  "content": {
    "name": "Vehicle condition",
    "inputValue": 50,
    "inputMinimum": 0,
    "inputMaximum": 100,
    "inputAdvancedMode": false,
    "drives": [
      {
        "type": "CURVE",
        "target": "coolantTemperature",
        "points": [
          { "x": 0, "y": 0.0 },
          { "x": 100, "y": 1.0 }
        ],
        "minimum": -40,
        "maximum": 150,
        "normalizedOutput": true,
        "minimumExpression": "",
        "maximumExpression": "",
        "xUnit": "%",
        "yUnit": "°C",
        "advancedMode": false
      },
      {
        "type": "EXPRESSION",
        "target": "coolantRaw",
        "expression": "($coolantTemperature + 40) * 2"
      }
    ]
  }
}
~~~

### 2.5 Editor controls and internal type

#### `controls`

A controls container holds visual references to other blocks. It uses `content.name` and `content.blocks` like a regular container. Its children must be `shadow` blocks. The importer disallows flow links to or from the controls container, and its children are excluded from execution roots. Use it only when reproducing an editor control panel. For normal script generation, omit it.

#### `shadow`

`shadow` is an internal reference/duplicate representation, not a normal authoring block. It has:

~~~json
{
  "id": 90,
  "type": "shadow",
  "content": {
    "targetId": 5
  }
}
~~~

The target must be an existing non-shadow block with a positive ID. Shadow blocks cannot be used as flow-link sources or destinations. A shadow displays its target's controls in a `controls` container. AI agents should not generate either type unless reproducing an existing script that uses them.

### 2.6 Accepted legacy type aliases

These aliases are accepted when importing, but exports use the canonical names:

| Accepted alias | Canonical type |
|---|---|
| `send_obd` | `vehicle_command` |
| `define_signal` | `custom_signal` |

Do not use aliases in new scripts.

## 3. Expressions and variables

Expressions allow script values to be computed from live simulator/ELM state, earlier script variables, or a signal input. There are two related mechanisms:

1. Text interpolation in text fields such as `send.text`, `vehicle_command.text`, `log.text`, and receive command patterns.
2. Typed per-block configuration overrides in the block's `expressions` object.

### 3.1 Variable references and interpolation

- `$name` inserts the value of a variable.
- `${expression}` evaluates an expression and inserts its result. In JSON, this is written with a dollar sign before the opening brace: `${expression}`.
- `$$` represents a literal dollar sign during interpolation.

Examples:

| Template | Meaning |
|---|---|
| `"RPM=$rpm"` | Insert the current `rpm` variable. |
| `"value=${$rpm / 4}"` | Insert the evaluated expression. |
| `"literal $$ sign"` | Output a literal dollar sign. |

Variables are case-sensitive except for the engine-managed names listed below. Use valid identifiers beginning with a letter or underscore and continuing with letters, digits, or underscores. An unknown dollar-prefixed variable raises an error during evaluation or interpolation. An unprefixed identifier resolves to a variable if present, or otherwise becomes a string.

### 3.2 Expression operators

Supported operators, from lower to higher precedence:

| Operator(s) | Meaning |
|---|---|
| `||` | Boolean OR. |
| `&&` | Boolean AND. |
| `|` | Boolean OR when both operands are booleans; otherwise integer bitwise OR. |
| `^` | Boolean XOR when both operands are booleans; otherwise integer bitwise XOR. |
| `&` | Boolean AND when both operands are booleans; otherwise integer bitwise AND. |
| `==`, `!=` | Equality / inequality. Numeric values compare numerically. |
| `<`, `<=`, `>`, `>=` | Numeric comparison, or lexicographic comparison after text conversion. |
| `+`, `-` | Addition/subtraction. Addition concatenates when either operand is non-numeric. |
| `*`, `/`, `%` | Multiplication, division, remainder. |
| `**` | Exponentiation. |
| unary `!`, `+`, `-` | Logical NOT, numeric unary plus/minus. |
| `(...)` | Parenthesized expression. |

Supported literals: integer and decimal numbers (including exponent notation), single- or double-quoted strings, `true`, `false`, and `null`. Numeric literals use decimal notation. Interpolation does not provide hexadecimal formatting or zero padding. For byte payloads, use explicit hex pairs or supply a variable that already contains valid hex text.

String literals accept escapes for newline, carriage return, tab, backslash, quotes and hexadecimal `\xHH`. Both quote styles interpolate variables. Exponentiation is right-associative. Unary operators are parsed before exponentiation, so use parentheses to make negative powers unambiguous. Both sides of logical operators are evaluated. There are no general-purpose function calls, property accessors or ternary operator.

### 3.3 Built-in variables

The following variables are populated from the active ELM/emulator state:

| Variable | Value |
|---|---|
| `$proto` | Active ELM protocol number. |
| `$protostr` | Active protocol display string. |
| `$spaces` | Whether ELM responses are formatted with spaces. |
| `$headers` | Whether ELM headers are enabled. |
| `$eol` | Configured serial line ending. |
| `$input` | Current input value for a variable controller or signal value expression. |
| `$sim` | Full simulator state JSON string. |
| `$sim_json` | Alias of the simulator state JSON string. |
| `$sim_schema` | Simulator state schema. |
| `$sim_version` | Simulator state version. |
| `$sim_ignition` | Ignition state boolean. |
| `$sim_elm327` | ELM327 state JSON string. |

Simulator content fields are also exposed as flattened variables. For example, an ELM field named `protocol` becomes `$sim_elm327_protocol`; a nested CAN field such as `autoFormat` becomes `$sim_elm327_can_autoFormat`. JSON arrays expose indexed variables with an underscore and zero-based index. These flattened names reflect the active simulator JSON and can change when that schema changes.

The engine-managed names `eol`, `proto`, `spaces`, `headers`, `protostr`, and `input` are reserved for authoring. Also avoid names beginning with `sim_` or the name `sim`, which are refreshed from simulator state. `$proto` is the selected protocol and may be 0 for automatic selection.

An identifier without a dollar sign is treated as a literal identifier/string unless it resolves as a variable. Use the dollar-prefixed form for variable references to avoid ambiguity.

### 3.4 Dynamic configuration overrides

A block may contain an `expressions` object. Each entry has:

| Field | Type | Meaning |
|---|---|---|
| `expression` | string | Expression or interpolation template. |
| `type` | string | One of `"STRING"`, `"DOUBLE"`, `"INTEGER"`, `"BOOLEAN"`. |
| `fallback` | string | Static fallback value serialized as text. |

Example:

~~~json
{
  "id": 5,
  "type": "log",
  "content": {
    "name": "Dynamic log",
    "text": "RPM=$rpm",
    "level": "info"
  },
  "expressions": {
    "name": {
      "expression": "$ecuName",
      "type": "STRING",
      "fallback": "Dynamic log"
    }
  }
}
~~~

Only store an expression override for a value that actually needs runtime evaluation. If a field is constant, put it directly in `content`. The fallback is used when evaluation fails or cannot be converted to the declared type. The runtime expects the type shown for each key below. Text interpolation in a block's ordinary `text` or `command` field is separate from the `expressions` object: for example, put `RPM=$rpm` directly in `log.content.text` or put a dynamic hex template directly in `vehicle_command.content.text`. The `expressions.text` configuration key is for the `log` block, not for serial-send or vehicle-command payload text.

Supported configuration keys:

| Key | Expected type | Applies to |
|---|---|---|
| `name` | STRING | Any block. |
| `timeoutMs` | INTEGER | Timed blocks. |
| `text` | STRING | The `log` block (a TextBlockController). Other text fields such as `send.text` and `vehicle_command.text` use direct interpolation in the field value. |
| `interpretEscapes` | BOOLEAN | Timed text blocks such as `send`, `recv`, and `recv_vehicle_commands`. Vehicle-command payloads are hexadecimal and do not use escape decoding. |
| `signal.value` | DOUBLE | Signal-capable blocks. |
| `input.min` | DOUBLE | `variable_controller`. |
| `input.max` | DOUBLE | `variable_controller`. |
| `input.value` | DOUBLE | `variable_controller`. |
| `signal.min` | DOUBLE | `send_signal` or a vehicle-command block with custom signal. |
| `signal.max` | DOUBLE | `send_signal` or a vehicle-command block with custom signal. |
| `signal.step` | DOUBLE | Vehicle-command block with custom signal. |
| `signal.byteOffset` | INTEGER | Vehicle-command block with custom signal. |
| `signal.bitOffset` | INTEGER | Vehicle-command block with custom signal. |
| `signal.bitLength` | INTEGER | Vehicle-command block with custom signal. |
| `signal.name` | STRING | Vehicle-command block with custom signal. |
| `signal.unit` | STRING | Vehicle-command block with custom signal. |
| `signal.path` | STRING | `send_signal`. |
| `variableName` | STRING | `variable_write`. |
| `logLevel` | STRING | `log`. |
| `match` | STRING | Receive blocks. |
| `ignoreCase` | BOOLEAN | Receive blocks. |
| `pathButtonLabel.<targetId>` | STRING | `path_router`, where the suffix is the outgoing target block ID. |

Configuration expressions are evaluated when the corresponding block executes. Keep the content value as a valid fallback because the expression may be unavailable or invalid at runtime. Use the exact declared type for each key. STRING expressions are interpolated as templates, so use `$name` or `${...}` to insert a variable. Other types are evaluated as expressions. Unknown keys have no effect. Omit unsupported keys.

Example with a dynamic signal range:

~~~json
{
  "id": 10,
  "type": "custom_signal",
  "content": {
    "name": "Measured voltage",
    "text": "62 11 83 00 00",
    "timeoutMs": 0,
    "signalValue": 12.0,
    "signalValueExpression": "$input * 100",
    "customSignal": {
      "name": "Measured voltage",
      "unit": "V",
      "min": 0,
      "max": 20,
      "step": 0.1,
      "byteOffset": 3,
      "bitOffset": 0,
      "bitLength": 16,
      "byteOrder": "BIG_ENDIAN",
      "bitOrder": "MSB0",
      "messageType": "VEHICLE_COMMAND",
      "valueRangeManual": true,
      "valueStepManual": true
    }
  },
  "expressions": {
    "signal.max": {
      "expression": "$sim_elm327_voltageLimit",
      "type": "DOUBLE",
      "fallback": "20"
    }
  }
}
~~~

## 4. Execution model and flow design

### 4.1 Scopes and entry points

The top-level canvas is one execution scope. Every regular container and ECU container creates another scope for its children.

At the beginning of a scope, the engine selects every `start` block **and every block with no incoming link from a sibling in that scope**. Shadows are excluded. This applies even when the scope already has a Start block. If no entry points exist, the engine reports that there is no execution entry.

For predictable generated scripts, use one Start block per execution scope and connect every other executable block from the intended flow. An accidentally disconnected block can start independently. A receive's timeout behavior depends on its incoming links, as described in section 2.1.

### 4.2 Directed links and branches

A completed block advances along its outgoing links. Multiple outgoing links create parallel execution paths. Failure handling can advance to linked blocks or propagate to a reachable gate. See the gate behavior in section 2.4 before using failure states for branching.

Common patterns:

- **Linear flow:** Start → Receive → Vehicle command → Log.
- **Branching:** Router → one or more linked operation blocks.
- **Synchronization:** parallel branches → Join → next block.
- **Success/failure logic:** independent operations → AND/OR/XOR/NOT gate → handler.
- **Signal response:** signal source blocks → Signal multiplexer → next block.

A `signal_multiplexer` is a gate as well as a response producer. Its incoming links identify source signals. It proceeds only when all linked sources have completed successfully; a failed source makes the multiplexer fail.

### 4.3 ECU and container scopes

A container is both a visual grouping and an execution unit. Its child flow executes when the parent-scope path reaches the container. The engine advances the container when its child paths finish. The current back-propagation logic can mark a container successful after a child fails, so check the child state and log when handling failures. A child loop waiting for requests can keep the container active indefinitely.

Use container membership, not links, to define parent-child containment. For example:

- `container.content.blocks = [21, 22, 23]` means those blocks are its children.
- `flow: 21 → 22` means those two child blocks are connected inside that container.
- `flow: 20 → 30` means container 20 advances to sibling block 30 in its parent scope.

Do not link a child block directly to a block in another scope. Do not use an ECU container inside another ECU container.

### 4.4 Receive and response flow

A common vehicle-command script is:

1. A Start block enters a `recv_vehicle_commands` block.
2. The receive block waits for a request.
3. A matching request selects its configured route.
4. The route reaches one or more `vehicle_command` blocks or a `signal_multiplexer`.
5. The response payload is emitted using the active ELM protocol and formatting state.
6. Execution advances or returns to a receive block for the next request.

When a script must answer several commands repeatedly, link the response paths back to the receive block, as in section 6.4. A receive with an incoming link is linked even when it is the first receive after Start. Set its timeout to 0 for continuous polling. Avoid cycles that execute blocks continuously without waiting for input. Execution is rate-limited to protect the app.

## 5. Canvas layout specification for generated scripts

The JSON importer restores explicit positions. It does not require the user to run **Actions → Display → Auto format**. AI agents should calculate and write useful coordinates themselves. Auto Format is a fallback for repairing a manually edited or badly overlapping canvas, not a required step in script generation.

### 5.1 Coordinate rules

- Every visible block should have a `view` object with numeric `x` and `y`.
- Root-level block positions are in the top-level canvas coordinate system.
- A block inside a container uses coordinates relative to its immediate container.
- A child inside a nested container is relative to that nested container, not the top-level canvas.
- `x` increases to the right; `y` increases downward.
- Coordinates are layout units used by the canvas, not screen pixels that should be scaled for a particular phone resolution.
- The importer will use fallback positions when `view` is omitted, but generated scripts should provide positions for every visible block.

### 5.2 Recommended dimensions and spacing

Actual block sizes are calculated from each block's displayed title and content, so they vary. Use these as planning estimates:

| Element | Planning estimate |
|---|---|
| Ordinary block width | 260 units |
| Ordinary block height | 100–160 units |
| Wider/long-title block | 300–420 units |
| Minimum container width | 260 units |
| Minimum container height | 140 units |
| Root canvas edge margin | 40 units |
| Gap between blocks | 64 units |
| Container child top inset | 80 units |
| Maximum blocks per auto-layout row | 4 |

For a simple linear chain, a safe placement is:

- First block at `x = 40, y = 40`.
- Each next block at the same X and `y = previous y + previous estimated height + 64`.

For parallel branches, place blocks at the same execution depth on the same row, separated horizontally by the estimated width plus 64. Center shorter rows relative to the widest row. Keep branch outcomes readable and bring them together at a gate or Join where appropriate.

Example for three sequential blocks:

~~~json
{ "view": { "x": 40, "y": 40 } }
~~~

~~~json
{ "view": { "x": 40, "y": 204 } }
~~~

~~~json
{ "view": { "x": 40, "y": 368 } }
~~~

These positions assume an approximate block height of 100 units and a 64-unit vertical gap. Increase the Y spacing for blocks with long titles, sliders, or multi-line summaries.

### 5.3 Container layout

A container includes a title/header region. Start child placement below that region:

- First child: approximately `x = 40, y = 80` relative to the container.
- Use the same 64-unit spacing between child blocks.
- Grow the container to cover the rightmost and bottommost children with at least 40 units of padding.
- Avoid placing children above the 80-unit top inset.
- Position nested containers as ordinary child blocks; layout their own children relative to their own coordinate origin.

The app updates container bounds from its children, but explicit child coordinates are still useful. Put the parent container before or near its children in the block array to make the JSON easier to inspect.

### 5.4 Layout graph algorithm (for interoperability)

The app's Auto Format implementation recalculates block dimensions, then lays out each scope independently. Its placement rules are:

1. Build a directed graph from links whose endpoints are in the current scope.
2. Seed Start blocks at depth 0; also seed other blocks with zero incoming links.
3. Traverse outgoing links breadth-first, assigning each newly visited block the source depth plus one.
4. Group nodes by depth, keeping traversal order.
5. Split each depth group into rows of at most four blocks.
6. Center each row within the width of the widest row.
7. Place the first row at the supplied top offset; subsequent rows are separated by the previous row's maximum block height plus 64 units.
8. Use a 40-unit left edge inset. At the top level, the first row's top offset is 40. For container children, it is 80.
9. Any nodes not reached by the graph traversal (for example, nodes in a cycle) are seeded and laid out afterward.

AI agents should explicitly place each block. Use cycles for intentional polling or state changes and include a wait where appropriate. This algorithm is provided so an agent can mimic the app's fallback behavior when it is useful; do not depend on the user invoking Auto Format.

### 5.5 Layout checklist for AI agents

Before returning generated JSON:

- Give every visible block a unique ID and explicit coordinates.
- Keep sequential blocks in a clear top-to-bottom progression.
- Put parallel branches side by side and keep them at a consistent depth.
- Leave room for larger receive, signal, and container blocks.
- Give every container child coordinates relative to its immediate container.
- Ensure children fit inside their container and do not overlap its title/header area.
- Keep links within the same execution scope.
- Check that every flow endpoint exists and every container child ID exists.
- Do not place separate blocks on top of each other just to save canvas space.
- Do not use Auto Format as a substitute for estimating block sizes and planning the layout.

## 6. Complete examples

### 6.1 Minimal OBD RPM responder

This example listens for Mode 01 PID 0C and returns a fixed engine-speed response. It contains only root-level blocks.

~~~json
{
  "schema": "autodiag/sim/elm327/serialscript",
  "version": 1.0,
  "sources": [],
  "content": {
    "block": [
      {
        "id": 1,
        "type": "start",
        "content": {
          "name": "Start"
        },
        "view": {
          "x": 40,
          "y": 40
        }
      },
      {
        "id": 2,
        "type": "recv_vehicle_commands",
        "content": {
          "name": "Receive OBD request",
          "timeoutMs": 0,
          "match": "exact",
          "ignoreCase": true,
          "restartOnUnmatch": true,
          "interpret_esc": true,
          "commands": [
            {
              "command": "010C",
              "enabled": true,
              "buttonLabel": "Engine RPM"
            }
          ]
        },
        "view": {
          "x": 40,
          "y": 204
        }
      },
      {
        "id": 3,
        "type": "vehicle_command",
        "content": {
          "name": "Engine speed response",
          "timeoutMs": 0,
          "text": "41 0C 0F A0",
          "interpret_esc": false
        },
        "view": {
          "x": 40,
          "y": 368
        }
      }
    ],
    "flow": [
      { "from": 1, "to": 2 },
      { "from": 2, "to": 3 },
      { "from": 3, "to": 2 }
    ]
  }
}
~~~

### 6.2 Container with its own execution scope

This example shows the global block array, container child IDs, relative child positions, and separate parent/child flows.

~~~json
{
  "schema": "autodiag/sim/elm327/serialscript",
  "version": 1.0,
  "sources": [],
  "content": {
    "block": [
      {
        "id": 1,
        "type": "start",
        "content": { "name": "Start" },
        "view": { "x": 40, "y": 40 }
      },
      {
        "id": 20,
        "type": "container",
        "content": {
          "name": "Battery diagnostics",
          "blocks": [21, 22, 23]
        },
        "view": { "x": 360, "y": 40 }
      },
      {
        "id": 30,
        "type": "log",
        "content": {
          "name": "Finished",
          "text": "Battery diagnostic flow finished",
          "level": "info"
        },
        "view": { "x": 360, "y": 800 }
      },
      {
        "id": 21,
        "type": "start",
        "content": { "name": "Battery flow start" },
        "view": { "x": 40, "y": 80 }
      },
      {
        "id": 22,
        "type": "recv_vehicle_commands",
        "content": {
          "name": "Receive battery request",
          "timeoutMs": 0,
          "match": "exact",
          "ignoreCase": true,
          "restartOnUnmatch": true,
          "interpret_esc": true,
          "commands": [
            {
              "command": "221183",
              "enabled": true,
              "buttonLabel": "Battery data"
            }
          ]
        },
        "view": { "x": 40, "y": 244 }
      },
      {
        "id": 23,
        "type": "vehicle_command",
        "content": {
          "name": "Battery data response",
          "timeoutMs": 0,
          "text": "621183028E",
          "interpret_esc": false
        },
        "view": { "x": 40, "y": 408 }
      }
    ],
    "flow": [
      { "from": 1, "to": 20 },
      { "from": 20, "to": 30 },
      { "from": 21, "to": 22 },
      { "from": 22, "to": 23 }
    ]
  }
}
~~~

The container's `blocks` array establishes the parent relationship. The internal flow 21→22→23 completes after one matching request. The parent-scope flow 1→20→30 then logs completion. Add 23→22 if the container should keep answering requests, and expect the parent log to wait.

### 6.3 ECU-scoped command responder

The ECU container provides the address/protocol context for its children. The addresses shown here are placeholders; use verified values for the target ECU.

~~~json
{
  "schema": "autodiag/sim/elm327/serialscript",
  "version": 1.0,
  "sources": [],
  "content": {
    "block": [
      {
        "id": 1,
        "type": "start",
        "content": { "name": "Start" },
        "view": { "x": 40, "y": 40 }
      },
      {
        "id": 10,
        "type": "ecu",
        "content": {
          "name": "Battery ECU",
          "blocks": [11, 12, 13],
          "queryAddresses": "79A",
          "responseAddress": "7A2",
          "protocols": [6],
          "waitForProtocol": true
        },
        "view": { "x": 40, "y": 204 }
      },
      {
        "id": 11,
        "type": "start",
        "content": { "name": "ECU Start" },
        "view": { "x": 40, "y": 80 }
      },
      {
        "id": 12,
        "type": "recv_vehicle_commands",
        "content": {
          "name": "Receive battery request",
          "timeoutMs": 0,
          "match": "exact",
          "ignoreCase": true,
          "restartOnUnmatch": true,
          "interpret_esc": true,
          "commands": [
            {
              "command": "221183",
              "enabled": true,
              "buttonLabel": "Battery voltage"
            }
          ]
        },
        "view": { "x": 40, "y": 244 }
      },
      {
        "id": 13,
        "type": "vehicle_command",
        "content": {
          "name": "Battery voltage response",
          "timeoutMs": 0,
          "text": "621183028E",
          "interpret_esc": false
        },
        "view": { "x": 40, "y": 408 }
      }
    ],
    "flow": [
      { "from": 1, "to": 10 },
      { "from": 11, "to": 12 },
      { "from": 12, "to": 13 },
      { "from": 13, "to": 12 }
    ]
  }
}
~~~

### 6.4 Multiple vehicle-command branches

For multiple configured commands, each command entry selects a linked target using `targetId`. Each target can be a separate response block or a larger branch/container.

~~~json
{
  "schema": "autodiag/sim/elm327/serialscript",
  "version": 1.0,
  "sources": [],
  "content": {
    "block": [
      {
        "id": 1,
        "type": "start",
        "content": { "name": "Start" },
        "view": { "x": 40, "y": 40 }
      },
      {
        "id": 2,
        "type": "recv_vehicle_commands",
        "content": {
          "name": "Dispatch request",
          "timeoutMs": 0,
          "match": "exact",
          "ignoreCase": true,
          "restartOnUnmatch": true,
          "interpret_esc": true,
          "commands": [
            { "command": "010C", "targetId": 3, "enabled": true, "buttonLabel": "RPM" },
            { "command": "010D", "targetId": 4, "enabled": true, "buttonLabel": "Speed" }
          ]
        },
        "view": { "x": 40, "y": 204 }
      },
      {
        "id": 3,
        "type": "vehicle_command",
        "content": {
          "name": "RPM response",
          "timeoutMs": 0,
          "text": "410C0FA0",
          "interpret_esc": false
        },
        "view": { "x": 40, "y": 368 }
      },
      {
        "id": 4,
        "type": "vehicle_command",
        "content": {
          "name": "Speed response",
          "timeoutMs": 0,
          "text": "410D0A",
          "interpret_esc": false
        },
        "view": { "x": 364, "y": 368 }
      }
    ],
    "flow": [
      { "from": 1, "to": 2 },
      { "from": 2, "to": 3 },
      { "from": 2, "to": 4 },
      { "from": 3, "to": 2 },
      { "from": 4, "to": 2 }
    ]
  }
}
~~~

The example payloads are illustrative. Ensure that each command response uses the protocol-defined positive response service/PID and correct encoded data for the target vehicle.

### 6.5 Adjustable RPM with a variable controller

This complete example sets an RPM variable through a slider and encodes it in the standard Mode 01 PID 0C response. The controller runs before the receive loop. Changing its slider in the running script updates the variable used by the next response.

~~~json
{
  "schema": "autodiag/sim/elm327/serialscript",
  "version": 1,
  "sources": [],
  "content": {
    "block": [
      {
        "id": 1,
        "type": "start",
        "content": { "name": "Start" },
        "view": { "x": 40, "y": 40 }
      },
      {
        "id": 2,
        "type": "variable_controller",
        "content": {
          "name": "RPM control",
          "inputValue": 1000,
          "inputMinimum": 0,
          "inputMaximum": 8000,
          "inputAdvancedMode": false,
          "drives": [
            { "type": "EXPRESSION", "target": "rpm", "expression": "$input" }
          ]
        },
        "view": { "x": 40, "y": 240 }
      },
      {
        "id": 3,
        "type": "recv_vehicle_commands",
        "content": {
          "name": "Wait for RPM request",
          "timeoutMs": 0,
          "match": "exact",
          "ignoreCase": true,
          "restartOnUnmatch": true,
          "interpret_esc": true,
          "commands": [{ "command": "010C", "enabled": true }]
        },
        "view": { "x": 40, "y": 440 }
      },
      {
        "id": 4,
        "type": "custom_signal",
        "content": {
          "name": "RPM response",
          "timeoutMs": 0,
          "text": "410C0000",
          "signalValue": 1000,
          "signalValueExpression": "$input * 4",
          "customSignal": {
            "name": "Engine speed",
            "unit": "rpm",
            "min": 0,
            "max": 8000,
            "step": 1,
            "byteOffset": 2,
            "bitOffset": 0,
            "bitLength": 16,
            "byteOrder": "BIG_ENDIAN",
            "bitOrder": "MSB0",
            "messageType": "VEHICLE_COMMAND"
          }
        },
        "expressions": {
          "signal.value": { "expression": "$rpm", "type": "DOUBLE", "fallback": "1000" }
        },
        "view": { "x": 40, "y": 640 }
      }
    ],
    "flow": [
      { "from": 1, "to": 2 },
      { "from": 2, "to": 3 },
      { "from": 3, "to": 4 },
      { "from": 4, "to": 3 }
    ]
  }
}
~~~

At 1000 rpm the raw value is 4000, producing `410C0FA0`. The two uses of `$input` refer to the controller input and the signal's physical value respectively.

## 7. Import validation and generation checklist

The importer reconstructs the model and checks several references. Some checks below are authoring safeguards. Validate them in the generator rather than relying on import to catch every invalid graph or runtime configuration.

The importer validates the document before replacing the current script. It rejects:

- An unsupported schema or version, or a missing `content` object.
- Missing or non-array `content.block` or `content.flow` fields.
- Malformed block definitions, missing required block fields, unknown types, or duplicate block IDs.
- Missing or shadow-to-shadow targets for shadow blocks.
- Missing container children, self-containment, multiple parents, or indirect containment cycles.
- Non-shadow children of a `controls` container.
- Missing flow endpoints, links to or from shadows or `controls` containers, and duplicate links.

The importer does not check that links stay within one scope, that a Start has no incoming links, or that command targets and payloads are valid for their intended routes. Check these rules in the generator.

Before delivering a generated script, an AI agent should also perform these semantic checks:

1. Parse the output as strict JSON. Do not include comments, trailing commas, or markdown fences in the actual file.
2. Set `schema` and `version` exactly as specified.
3. Give every block a unique integer ID.
4. Use only supported canonical block types.
5. Include every referenced flow endpoint and every container child ID.
6. Keep flow links within the same scope and maintain container membership separately.
7. Ensure every vehicle command is valid even-length hexadecimal data after interpolation.
8. Ensure every `recv_vehicle_commands.commands[].targetId` identifies an outgoing linked target when more than one command is configured.
9. Ensure every ECU's address family matches its protocol list, and use real vehicle-specific addresses.
10. Ensure every signal source payload is long enough for its bit field, the bit range is valid, and the conversion expression yields an unsigned value that fits.
11. Ensure multiplexer inputs have compatible response length/type/baseline and non-overlapping masks, or meet the optimized multi-PID restrictions.
12. Ensure variable names are valid and do not shadow the engine-managed variables.
13. Give every visible block an explicit, non-overlapping `view` position. Use container-relative coordinates for children.
14. Preserve source metadata in the root `sources` array.
15. Check for unintended roots, including disconnected blocks in scopes that already contain a Start. Ensure polling loops wait on a receive and use `timeoutMs: 0` when indefinite waiting is intended.
16. For dynamic configuration, match each expression's declared type to its key. Initialise variables before use and verify signal values at both ends of the configured range.

If a task depends on an external diagnostic definition, consult its actual vehicle service documentation or another trustworthy source and record it in `sources`. Do not guess ECU addresses, command bytes, response encodings, signal scaling, or signal paths.