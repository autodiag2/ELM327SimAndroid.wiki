# First simulation

Configure a GUI ECU, start the emulator and read its values with a compatible diagnostic application. No custom serial script is required.

## Before you start

- Install the app using the [Installation](Installation) guide.
- Have a diagnostic application on a second device, or use the [one-device Wi-Fi setup](wl-1-dev).
- In **Settings**, enable the transport supported by the scantool. Grant any Android permissions it requests.

## 1. Configure the simulation

Open **Simulation** from the bottom navigation. The **Simulation overview** contains **Managed responses** and **Custom serial script**.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/overview.png" width="280" alt="Simulation overview showing the ECU list and script controls">

In Managed responses, use the list/controls button to switch between ECU cards and inline controls. Tap an ECU card to open its configuration. The pencil enables editing of the managed ECU list.

For the default GUI ECU, expand **Signals** to see the sliders for engine speed, vehicle speed and coolant temperature. Move a slider to change the simulated value. The value beside it includes the unit. Switch signals use a toggle.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/signals.png" width="280" alt="Expanded Signals section with sliders and DTC controls">

The GUI ECU also has fields for its VIN and name, DTCs, the MIL state and the DTC-cleared state. Use the plus button to add a DTC and the remove button on a DTC to delete it. The **Ignition** control belongs to Managed responses and changes the simulated ignition state.

## 2. Start the emulator

Tap the **play** triangle in the top action bar. The status badge changes when the emulator is running, and the triangle becomes a stop square. The transport icons beside the badge reflect the enabled services and their status. Tap the connected-clients icon to inspect connected clients.

The action-bar play button starts the emulator and its enabled communication services. The play button in the Custom serial script panel controls script execution separately.

## 3. Connect the scantool

Follow the guide matching your setup

- [Bluetooth Classic or BLE — two devices](bt-2-dev)
- [Wi-Fi — one device, using split-screen](wl-1-dev)
- [Wi-Fi — two devices](wl-2-dev)

In the diagnostic application, select the corresponding adapter connection. If the connection fails, check the transport settings and Android permissions, then inspect the Journal. See [Apps tested](Apps-tested) for known scantool compatibility.

## 4. Read live data

Open the scantool's live-data screen and request these standard OBD-II values.

| Data | Request | PID |
|---|---|---|
| Engine speed | `01 0C` | `0C` |
| Vehicle speed | `01 0D` | `0D` |
| Coolant temperature | `01 05` | `05` |

Move the corresponding signal slider in Simulation. The scantool should show the new value on its next polling cycle if the request is supported by the configured ECU.

## 5. Inspect exchanges

Open **Stats** for request counts, the entropy chart and the exchange journal. Select a time range to inspect the matching entries. Open **Journal** from the bottom navigation for the full communication log.

See [Statistics and journal](Statistics-and-journal) for details.

## 6. Stop the emulator

Tap the stop square in the top action bar. Script execution can also be stopped with the control in its own panel.

## Where to go next

- [Custom serial scripts](Custom-serial-scripts) — add vehicle-specific responses.
- [How it works](How-it-works) — understand the communication flow.
- [Apps tested](Apps-tested) — check known scantool compatibility.
