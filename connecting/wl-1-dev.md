# Connect over Wi-Fi on one device

Run the emulator and a compatible scantool on the same Android device.

## Configure and start

1. Open **Settings** → **ELM327 parameters** and enable **Network**. Grant any requested permissions.
2. Tap the **play** triangle in the action bar. Open **Journal** and note the network server port in the listening message.
3. In the scantool, choose a Wi-Fi/TCP adapter connection. Enter the loopback address `127.0.0.1` and the port shown in the Journal, if the scantool supports local TCP connections.
4. Connect and check **Journal** for exchanges. Use split-screen or switch between apps to adjust the simulation.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/settings-transports.png" width="280" alt="Network transport setting">
<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/journal.png" width="280" alt="Journal showing diagnostic exchanges">

## Split-screen

On devices that support split-screen, open the recent apps screen, tap the app icon and choose the split-screen action. The steps vary by Android launcher.

<img width="280" alt="Example of the Android split-screen menu" src="https://github.com/user-attachments/assets/542169b3-2d49-4fba-a265-1a2f802c87b7">
