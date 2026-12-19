# Connect over Bluetooth with two devices

Use Bluetooth Classic (RFCOMM SPP) or Bluetooth LE (BLE), depending on the scantool's supported adapter type.

## 1. Configure the emulator

1. Keep the emulator stopped while setting up the connection.
2. Open **Settings** → **ELM327 parameters** and enable **Bluetooth** for Classic SPP or **Bluetooth LE (4.0+)** for BLE. Grant the requested Android permissions.
3. For BLE, choose the profile supported by the scantool under **BLE Profile**. The emulator and scantool must use compatible services and characteristics.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/settings-transports.png" width="280" alt="Bluetooth and BLE transport settings">

## 2. Pair or discover the emulator

For Bluetooth Classic, pair the devices in Android's Bluetooth settings before starting the emulator. Check that the emulator appears as a paired device on the scantool device. BLE clients generally discover the advertiser in the scantool and may not need system pairing.

The following examples show the Android pairing state for a Classic connection.

<table>
 <tr><th>Correct pair</th><th>Incorrect pair</th></tr>
 <tr>
  <td><img width="270" alt="Correct Bluetooth pairing" src="https://github.com/user-attachments/assets/490387db-abe2-4a7e-990b-4ffb493eb6b6"></td>
  <td><img width="270" alt="Incorrect Bluetooth pairing" src="https://github.com/user-attachments/assets/2fbe7f7d-a7f5-44fd-a1f3-a6d14342ec14"></td>
 </tr>
</table>

## 3. Start and connect

1. Tap the **play** triangle in the emulator's action bar. Check the transport icons beside the status badge.
2. In the scantool, select the Bluetooth connection type and the emulator device.
3. Open **Journal** in the emulator to check requests and responses. If discovery or connection fails, verify the permissions, transport and BLE profile.

[Earlier connection video](https://github.com/user-attachments/assets/f66b76f0-f5e3-46f9-afab-7dbc4dd4b7ca) shows the general pairing workflow with an older interface.
