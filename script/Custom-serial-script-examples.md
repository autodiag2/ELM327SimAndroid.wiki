[⌂ Home](Home) · [Custom serial scripts](Custom-serial-scripts)

# Examples and JSON format

This page gives small patterns that can be adapted into scripts. The examples describe block configuration and flow; they are not complete vehicle profiles.

## Example 1: a simple raw ELM exchange

Use raw Receive and Send blocks when the script needs to answer a serial command exactly as received by the ELM interface.

```text
Start
  |
  v
Receive (regex: 010C.*)
  |
  v
Send (410C1AF8\r\n>)
  |
  +------> Receive
```

The sample responds to an engine-RPM request with a fixed positive OBD response. The response bytes `41 0C 1A F8` represent approximately 1726 rpm. This deliberately uses raw serial matching; for a protocol-independent vehicle command, use Receive vehicle commands instead.

## Example 2: return a variable engine-RPM value

This pattern uses vehicle-level matching and a Custom Signal block so the scantool's request is normalized by the emulator before it is compared.

**ECU container**

| Setting | Value |
|---|---|
| Protocol | ISO 15765-4, CAN 11-bit ID, 500 kBit/s |
| Query address | `7DF` |
| Response address | `7E8` |

**Flow inside the ECU container**

```text
Start
  |
  v
Receive vehicle commands (010C)
  |
  v
Custom Signal (410C0000, RPM field)
  |
  +------> Receive vehicle commands
```

Configure the Custom Signal block using the engine-RPM mapping in [Custom signals, variables and expressions](Custom-signals-variables-and-expressions): byte offset `2`, bit length `16`, big-endian, minimum `0`, maximum `16383.75`, step `0.25`, and value expression `$input * 4`.

Set its signal value to `1000` to return `41 0C 0F A0`. Change the value in the block to test another RPM. The flow loops back to the receive block so the next scantool poll receives the current value.

To make RPM change from a single driver input, add a Variable controller and configure an expression or curve drive for the RPM value. Reference that variable from a supported signal-value expression.

## Example 3: route two vehicle-specific commands

A single Receive vehicle commands block can match multiple commands and route them to separate response paths.

```text
                         +--> Vehicle command: response A --+
Start -> Receive vehicle commands                           +--> Receive vehicle commands
                         +--> Vehicle command: response B --+
```

In the Receive vehicle commands editor:

1. Add one command row for each request, for example `221183` and `221103`.
2. Link the block to each response path.
3. Assign each command row to its matching outgoing path.
4. Configure each Vehicle command block with the response payload for that request.

For a Nissan Leaf-style example, the repository's built-in script uses a VCM ECU container with query address `797`, response address `79A`, and command/response pairs including `221183` → `621183028E` and `221103` → `62110399`. Treat these payloads and addresses as an example profile, not as universal Nissan values.

## Example 4: a KWP2000 initialization sequence

The included KWP2000 initialization example demonstrates a raw serial sequence:

```text
Start
  |
  v
Receive (regex: 0100.*)
  |
  v
Send (BUS INIT...)
  |
  v
Delay (2000 ms)
  |
  v
Send (OK and initialization response)
```

It illustrates why raw Receive and Send blocks are useful for adapter-level initialization exchanges. Use the repository's built-in `kwp2000 init` script as the editable reference for the exact response text.

## Import and export

The editor action menu provides these operations:

| Action | Result |
|---|---|
| Import from file | Reads a JSON script selected through Android's document picker. |
| Import from clipboard | Reads JSON text from the clipboard. |
| Export to file | Writes the current script as a JSON document. |
| Export to clipboard | Copies the current script JSON. |
| Share | Opens Android's share sheet with the script JSON as text. |

Stop the script before importing. If an import fails, check the error shown by the app and confirm that the file contains valid JSON, the supported schema and version, unique block IDs, and valid block links.

## JSON structure

The current script format uses this top-level structure:

```json
{
  "schema": "autodiag/sim/elm327/serialscript",
  "version": 1.0,
  "sources": [],
  "content": {
    "block": [],
    "flow": []
  }
}
```

Each entry in `content.block` defines a block. It contains an `id`, a `type`, a `content` object with that block's settings, and a `view` object with its editor position (`x` and `y`). Each entry in `content.flow` is a directed connection with `from` and `to` block IDs.

Container blocks keep the IDs of their child blocks in their own content. An ECU container also stores its query addresses, response address, supported protocols and protocol-waiting option. Do not invent block type names or field names: export a small script from the application and use it as the starting point for programmatic generation.

The `sources` array can store reference information associated with a script. The editor can display those sources through its Sources action.

For the complete per-block fields, validation rules and serialization details, see the existing [Custom serial script VCurrent JSON reference](Custom-serial-script-VCurrent). The older [V1 reference](Custom-serial-script-V1) may describe an earlier set of blocks and should not be treated as a complete description of the current editor.

## Layout coordinates

The `view.x` and `view.y` values position blocks in the editor. They are layout coordinates, not execution order. Execution order is defined by the `flow` links. A readable layout should:

- place the entry point near the top or left;
- position response blocks after their receive blocks;
- keep related ECU blocks within their ECU container;
- leave enough space for block labels and advanced configuration summaries;
- minimize crossing links.

For scripts generated outside the app, export a similar script first and follow its coordinate scale and nesting structure. Open and inspect the result in the editor before using it with a scantool.

## More examples

The repository also includes these built-in scripts under `app/src/main/res/raw`:

- `customserial_elm327_basic.json`
- `customserial_kwp2000_init.json`
- `customserial_nissan_leaf.json`

They can be used as concrete references for the serialized block and flow structure.
