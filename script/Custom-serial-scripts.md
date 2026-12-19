Custom serial scripts let you define how the emulator responds to diagnostic requests. Use them when the built-in ECU models do not provide the commands or response behaviour required by a test.

A script is a visual flow made of blocks. It can wait for an incoming command, match it, generate a response, update variables, wait, branch into several paths, and handle more than one ECU.

## When to use a custom serial script

Use the built-in GUI ECU for common OBD-II values such as engine RPM, vehicle speed and coolant temperature. Use a custom serial script when you need to:

- emulate vehicle-specific OBD, KWP2000, CAN or UDS commands;
- return fixed or calculated diagnostic responses;
- model multiple ECUs with different request and response addresses;
- change response bytes using custom signals;
- simulate initialization sequences, timing, state or conditional behaviour;
- inspect and replay diagnostic exchanges while developing a scantool.

A script only implements the behaviour described by its blocks. It does not automatically reproduce every function of a real vehicle ECU.

## Where to find scripts

1. Open **Simulation** from the bottom navigation.
2. In **Custom serial script**, tap the document button at the left of the script field to open the selector.
3. Choose a named script. The play button beside the field starts or stops script execution.
4. To open the visual editor, enable edit mode with the pencil in the panel header, then tap the pencil beside the script field.
5. In edit mode, use **Save** to save a named copy. The delete button removes a user script; built-in examples are protected.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/script-selector.png" width="280" alt="Script selector opened from the Simulation overview">

The application includes example scripts, such as a basic ELM327 script, a KWP2000 initialization script and a Nissan Leaf example. They are useful starting points, not complete vehicle implementations.

## Two separate run controls

There are two different operations:

- **The action-bar play/stop button** starts or stops the ELM327 emulator and its enabled communication services.
- **Run script** starts or stops the custom serial script state machine.

For a normal test, start the emulator and run the selected custom serial script. A connected scantool can then send requests through the configured transport.

## Overlay mode

The **Custom serial script overlay** option is in **Settings → ELM327 parameters**.

When overlay mode is enabled, the script handles a request when one of its waiting receive blocks matches it. Requests that the script does not handle are forwarded to the regular emulator. This is useful when a script only adds a few vehicle-specific commands while the normal ELM327 and ECU simulation continues to provide the other responses.

When overlay mode is disabled, the custom serial state machine is used directly for the serial requests it handles; unmatched requests are not automatically delegated to the regular emulator.

## Editing, saving and sharing

The editor stores blocks and directed links between them. Tap a block to edit its configuration. Use the editor's block and link actions to build the flow. A script needs at least one execution entry point: use one or more **Start** blocks, or leave at least one block without an incoming link.

The editor automatically saves a working draft on data changes and attempts to restore it when the editor is opened again. This draft is separate from the named scripts in the Sim screen selector. Save a named copy when you want to keep, export or share a script.

The editor's action menu supports importing a JSON script from a file or clipboard, exporting to a file or clipboard, and sharing the script text. Importing is rejected while the script is running; stop the script before importing another one.

Imported scripts must use the supported schema and version. See [Examples and JSON format](Custom-serial-script-examples).

## How to approach a new script

Start with the smallest possible flow:

1. Add a **Start** block.
2. Add a receive block for one request.
3. Add a response block.
4. Link the blocks in execution order.
5. Run the script and send that request from the scantool.
6. Inspect the script execution log and the main Journal screen.
7. Add addressing, variables, branching or more commands only when the simple exchange works.

For vehicle-specific commands, prefer **Receive vehicle commands** and **Vehicle command** blocks. For low-level ELM text exchanges, use **Receive** and **Send** instead.

## Related pages

- [Editor and block reference](Custom-serial-script-editor)
- [Vehicle commands and ECU addressing](Vehicle-commands-and-ecu-addressing)
- [Custom signals, variables and expressions](Custom-signals-variables-and-expressions)
- [Examples and JSON format](Custom-serial-script-examples)
- [How it works](How-it-works)
