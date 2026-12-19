# AI-generated custom serial scripts

Use the [current custom serial script JSON reference](CUSTOM-SERIAL-SCRIPT-VCURRENT) with an AI assistant. It documents the version 1 format, supported blocks, runtime behavior and a generation checklist. The [V1 reference](CUSTOM-SERIAL-SCRIPT-V1) contains the same format description.

## Example prompt

```text
Generate one complete ELM327 Emulator custom serial script as strict JSON.
Use the reference at https://github.com/autodiag2/ELM327SimAndroid/wiki/CUSTOM-SERIAL-SCRIPT-VCURRENT.

Respond to Mode 01 PID 0C with 1000 rpm and PID 0D with 10 km/h.
Use recv_vehicle_commands and vehicle_command blocks. Loop back to the
receive block after each response. Use timeoutMs 0, unique block IDs,
valid flow links and readable view coordinates.

Check the response bytes and graph against the reference before returning
the JSON. Use an empty sources array if no external sources were used.
```

For vehicle-specific requests, provide verified request and response bytes, ECU addresses, protocol numbers and any signal scaling. Ask the assistant to identify missing information instead of inventing it.

Import the JSON in the script editor while the script is stopped. Run it with the emulator and test the requested commands with a scantool.
