[⌂ Home](Home) · [Custom serial scripts](Custom-serial-scripts)

# Editor and block reference

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/script-editor.png" width="280" alt="Visual editor showing linked blocks and an ECU container">

## The editor model

A custom serial script is a directed graph. Blocks perform operations; links define which block or blocks can execute next.

A flow normally follows this pattern:

```text
Start
  |
  v
Receive request
  |
  v
Build response
  |
  v
Wait for the next request
```

A script can contain several independent paths. A block can have more than one outgoing link to branch execution. Containers group blocks into a shared scope; an ECU container additionally associates its child flow with diagnostic protocol and address settings.

## Entry points

The state machine looks for execution roots when the script starts:

- If the scope contains one or more **Start** blocks, those blocks are the entry points.
- If there is no Start block in that scope, blocks without an incoming link are used as entry points.

A container has its own child scope. Add a Start block inside a container when you want an explicit starting point for the flow in that container.

## Block reference

The available block types are grouped below by purpose. Exact block labels can vary with the application language.

### Receive and respond

| Block | Purpose | Typical configuration |
|---|---|---|
| **Receive** (`recv`) | Waits for raw serial input. | Exact text or regular expression, case sensitivity, timeout and escape interpretation. |
| **Send** (`send`) | Sends raw serial text or bytes. | Text or hexadecimal ASCII, timeout and escape interpretation. |
| **Receive vehicle commands** (`recv_vehicle_commands`) | Matches a diagnostic vehicle request after the emulator's ELM/CAN formatting is normalized. | One or more commands, exact or regex matching, optional route for each command. |
| **Vehicle command** (`vehicle_command`) | Builds a vehicle/ECU response payload from hexadecimal bytes. | Hex payload, optional timeout and optional signal configuration. |
| **Custom Signal** (`custom_signal`) | Builds a vehicle-command response and changes a configured bit field according to a signal value. | Base response payload and signal encoding. |
| **Send signal** (`send_signal`) | Generates a supported built-in OBD signal response from the emulator's signal catalogue. | Signal path and value. |
| **Signal multiplexer** (`signal_multiplexer`) | Combines compatible linked signal sources into one response. | Linked sources, timeout and optional multiple-OBD-PID optimization. |

Use **Receive** and **Send** when you need to emulate the ELM327 serial text exchange itself, such as adapter initialization messages. Use **Receive vehicle commands** and **Vehicle command** when implementing a vehicle ECU command. The latter avoids matching incidental ELM formatting such as spaces and CAN transport bytes yourself.

### Flow control and timing

| Block | Purpose |
|---|---|
| **Start** (`start`) | Explicit entry point for a path. |
| **Delay** (`delay`) | Waits for the configured duration before continuing. |
| **Path router** (`path_router`) | Enables or disables selected outgoing paths. |
| **Join** (`join`) | Synchronizes incoming execution paths. |
| **AND**, **OR**, **XOR**, **NOT** | Gate blocks for combining or inverting block-state conditions. |
| **Gate** (`gate`) | Evaluates the configured condition before allowing a path to continue. |

A path router is useful when the script exposes several alternative behaviours. A Join or gate is useful when an operation depends on more than one preceding path. Use the editor's block status and execution log to see whether a path is waiting, running, completed or failed.

### Containers and ECU scope

| Block | Purpose |
|---|---|
| **Container** (`container`) | Groups child blocks into a nested execution scope. |
| **ECU** (`ecu`) | Groups a flow for one ECU and applies protocol and request/response addressing rules to it. |

An ECU container can hold the blocks that implement one ECU. ECU containers cannot be nested inside another ECU container. Use separate ECU containers for distinct simulated ECUs.

### Variables, logging and client events

| Block | Purpose |
|---|---|
| **Write variable** (`variable_write`) | Assigns the result of an expression to a named script variable. |
| **Variable controller** (`variable_controller`) | Exposes an input value and drives one or more variables from a curve, random range, cycle or expression. |
| **Log** (`log`) | Adds a message to the script execution log. |
| **Client connected** (`client_connected`) | Starts a path when a diagnostic client connects. |
| **Client disconnected** (`client_disconnected`) | Starts a path when a diagnostic client disconnects. |

See [Custom signals, variables and expressions](Custom-signals-variables-and-expressions) for the variable and signal configuration details.

## Editing blocks and links

- Tap a block to open its configuration editor.
- Give blocks meaningful names. Names make the graph, route selectors and execution log easier to understand.
- Connect the output of a block to the next block in the intended execution order.
- Put related operations inside a Container or ECU container to keep the graph organized.
- Use the advanced-mode option on blocks that expose it to reveal less-common settings and expression fields.
- Keep the graph readable. Position blocks in execution order and avoid crossing links where possible.

The editor's block status is useful during tests. A block marked as failed indicates that its operation or configuration needs attention; open the block and inspect the associated execution failure details.

## Text, hexadecimal data and escape sequences

Raw **Send** blocks can send ASCII text or hexadecimal ASCII. When escape interpretation is enabled, sequences such as `\r`, `\n` and `\xhh` are interpreted as control characters or bytes. For example:

```text
OK\r\n>
```

Vehicle-command payloads are hexadecimal byte strings. They must contain complete byte pairs. Whitespace and common separators are accepted in the input, but they are removed before the bytes are built. Expressions can be used in supported fields; the resulting vehicle-command payload must still be valid hexadecimal data with an even number of digits.

## Receive matching

A raw Receive block can use:

- **Exact** matching when the complete expected input is known.
- **Regex** matching when a pattern is needed, for example to accept an initialization command with variable trailing content.

The editor also exposes case handling, timeout and restart-on-unmatch behaviour. Set these deliberately: overly broad patterns can capture requests intended for another path, while overly narrow patterns can leave a path waiting indefinitely.

## Replay a journal

Open the replay panel using the arrow in the editor toolbar. Set the playback speed and leave **Skip gaps over 1 second** enabled to move past long idle periods. Start, pause, resume or stop replay with the panel controls. The timeline distinguishes played exchanges from those still to be processed.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/script-replay.png" width="280" alt="Replay log panel over the visual editor">

When custom serial overlay is enabled, unmatched requests can use the regular simulator during replay. Block states remain visible after replay stops until the next run or replay.

## Testing workflow

1. Start with one Start → Receive → Send loop.
2. Run the script.
3. Send the expected request from the scantool.
4. Confirm the receive block matches and the response is emitted.
5. Use the script execution log for block-level status and the main Journal screen for the serial exchange.
6. Add additional requests as separate paths or route them from a Receive vehicle commands block.

For an example flow, see [Examples and JSON format](Custom-serial-script-examples).
