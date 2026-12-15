This guide starts the default ECU simulation and explains how to read its values with a diagnostic application. It does not require a custom serial script.

## Before you start

- Install ELM327SimAndroid using the [Installation](Installation) guide.
- Have a diagnostic application installed on a second device, or use the split-screen Wi-Fi setup on a single device.
- Choose a connection method supported by your diagnostic application: Bluetooth Classic, BLE or Wi-Fi.

## 1. Open the Sim screen

Launch ELM327 Emulator and open **Sim** from the navigation menu.

A GUI ECU is created by default. It provides controls for engine speed, vehicle speed and coolant temperature, as well as VIN, DTC and MIL settings.

<img src="https://raw.githubusercontent.com/autodiag2/ELM327SimAndroid/main/media/main.png"
     alt="ELM327SimAndroid main screen"
     width="10%">

## 2. Change the simulated vehicle values

Open the default GUI ECU to display its controls. The default signals are:

| Signal | What it represents |
|---|---|
| Engine speed | Engine RPM |
| Vehicle speed | Vehicle speed in km/h |
| Coolant temperature | Engine coolant temperature |

Move a signal slider to change its simulated value. The value displayed in the ECU screen is the value the simulator uses when responding to supported diagnostic requests.

You can also edit the ECU name and VIN, add or remove DTCs, and change the MIL state. These controls are independent of the connection transport.

## 3. Set the ignition state

Use the ignition control at the bottom of the Sim screen to select the required state. For a typical running-engine test, set ignition to **ON**.

## 4. Start the emulator

Tap **Start simulation** at the bottom of the Sim screen.

The emulator starts its configured communication services. The button changes to **Stop simulation** while the emulator is running.

The connected-clients control shows how many diagnostic clients are currently connected. Simultaneous use by multiple clients is not recommended.

## 5. Connect the diagnostic application

Follow the guide matching your setup:

- [Bluetooth Classic or BLE — two devices](bt-2-dev)
- [Wi-Fi — one device, using split-screen](wl-1-dev)
- [Wi-Fi — two devices](wl-2-dev)

In the diagnostic application, configure it to use the corresponding ELM327 adapter connection. Select the protocol you want to test; for a first standard OBD-II test, start with the application's default protocol setting unless your scantool or test requires a specific one.

## 6. Read live data

Open the scantool's live-data screen and request these standard OBD-II values:

| Data | OBD-II request | PID |
|---|---|---|
| Engine speed | `01 0C` | `0C` |
| Vehicle speed | `01 0D` | `0D` |
| Coolant temperature | `01 05` | `05` |

The values displayed by the scantool should correspond to the values configured in the GUI ECU. If the scantool refreshes data periodically, allow its next polling cycle after moving a slider.

## 7. Inspect the communication log

Open **Log** from the navigation menu to inspect the communication exchanged with the scantool.

Use the log to check whether requests arrive and whether the emulator sends responses. The log is useful when a connection succeeds but a diagnostic value is missing or unexpected.

<img src="https://raw.githubusercontent.com/autodiag2/ELM327SimAndroid/main/media/log.png"
     alt="ELM327SimAndroid log screen"
     width="10%">

## 8. Stop the emulator

Return to **Sim** and tap **Stop simulation** when you have finished testing.

## If it does not work

- **The scantool cannot connect:** confirm that the emulator is running, that the selected transport is enabled in Settings, and that the scantool supports that transport.
- **No client is shown:** check the connection setup and the Android permissions required by the selected transport.
- **The scantool connects but shows no data:** check the Log screen, confirm that the GUI ECU is present, and verify that the requested data is supported by the simulation.
- **The displayed value does not change:** confirm that you changed the signal in the GUI ECU and allow the scantool to poll the value again.
- **Bluetooth pairing behaves incorrectly:** follow the Bluetooth guide's pairing order. It recommends pairing while the emulator is stopped.

For connection-specific steps, see the [connection guides](Home#connect-a-scantool). For diagnostic application compatibility, see [Apps tested](Apps-tested).

## Where to go next

- [Custom serial scripts](Custom-serial-script) — add commands and vehicle-specific responses.
- [How it works](How-it-works) — understand the internal communication flow.
- [Apps tested](Apps-tested) — check known scantool compatibility.
