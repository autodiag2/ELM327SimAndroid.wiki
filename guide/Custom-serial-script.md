# Custom serial script example

Custom serial scripts add vehicle-specific behaviour to the emulator. With overlay enabled, matching requests use the script and other requests continue through the regular emulator.

The visual editor connects blocks into a flow. For a minimal vehicle-command example, connect **Start** to **Receive vehicle commands**, then to **Vehicle command**, and loop back to the receive block. A request such as `010C` can return an illustrative RPM response such as `410C1F40`.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/script-editor.png" width="280" alt="Example of linked blocks in the visual script editor">

The screenshot shows a larger example with an ECU container. See [Custom serial scripts](Custom-serial-scripts) for opening the editor and [Editor and block reference](Custom-serial-script-editor) for block settings.
