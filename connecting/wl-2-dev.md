# Connect over Wi-Fi with two devices

## 1. Join the same network

Connect the emulator device and the scantool device to the same Wi-Fi network. Alternatively, where supported, open **Settings** → **Wi-Fi Settings** → **Start Wi-Fi Hotspot** on the emulator device, then join the hotspot from the scantool device using its displayed credentials or QR code.

## 2. Start the network server

1. Under **Settings** → **ELM327 parameters**, enable **Network**.
2. Tap the **play** triangle in the action bar.
3. Open **Journal** and note the port in the network server listening message. Use the emulator device's IP address on the shared network.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/settings-transports.png" width="280" alt="Network transport setting">

## 3. Connect the scantool

In the scantool, choose its Wi-Fi/TCP adapter option and enter the emulator's IP address and listening port. Connect, then open the emulator's **Journal** to confirm requests and responses.

The examples below show the connection setup in [Car Scanner](https://www.carscanner.info/). Labels may differ in other scantools.

<table>
 <tr><th>Connection settings</th><th>Wi-Fi adapter</th></tr>
 <tr>
  <td><img width="280" alt="Car Scanner connection settings" src="https://github.com/user-attachments/assets/9e65f479-b267-4a5b-863d-085996c7ab5f"></td>
  <td><img width="280" alt="Car Scanner Wi-Fi adapter selection" src="https://github.com/user-attachments/assets/87ce025b-c282-4f51-96c7-9c44f9b826b1"></td>
 </tr>
</table>

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/journal.png" width="280" alt="Journal showing exchanges">
