## Download the application

The application is distributed through:

- [GitHub releases](https://github.com/autodiag2/ELM327SimAndroid/releases)
- [F-Droid](https://f-droid.org/fr/packages/com.github.autodiag2.elm327emu/)

GitHub releases provide three editions. Choose the one that matches your Android version and feature needs.

## Choose the right APK

| Edition | APK filename | Minimum Android version | Features |
|---|---|---|---|
| Full | `com.github.autodiag2.elm327emu-full.apk` | Android 7.0 (API 24) | Includes the Godot vehicle simulation. |
| Lite | `com.github.autodiag2.elm327emu-lite.apk` | Android 5.1 (API 22) | ELM327 and TPMS simulation without Godot. |
| Compat | `com.github.autodiag2.elm327emu-compat.apk` | Android 4.4.2 (API 19) | Godot-free edition for older Android devices. |

The unqualified `com.github.autodiag2.elm327emu.apk` release asset is the default Lite build. Godot features require Full.

## Install from GitHub releases

1. Open the [releases page](https://github.com/autodiag2/ELM327SimAndroid/releases).
2. Open the latest release.
3. Download the Full, Lite or Compat APK using the table above.
4. Open the downloaded APK on the Android device.
5. Follow Android's installation prompts. Android may ask you to allow the application used to open the APK to install apps from that source.
6. Launch **ELM327 Emulator**.

Only download APK files from the project's official release page or the F-Droid listing.

## Install from F-Droid

1. Open the [ELM327SimAndroid F-Droid page](https://f-droid.org/fr/packages/com.github.autodiag2.elm327emu/).
2. Follow the installation instructions shown by F-Droid.
3. Open **ELM327 Emulator** after installation.

Use the GitHub release page when you need to choose a specific edition.

## Settings

Open **Settings** from the bottom navigation. General settings include autostart, journal options and decoded signal values. The Statistics section controls the retained entropy history.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/settings.png" width="280" alt="General and Statistics settings">

Under **ELM327 parameters**, configure the protocol, custom script overlay and enabled transports. Available Bluetooth and network options depend on the Android device and permissions.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/settings-transports.png" width="280" alt="ELM327 protocol and transport settings">

## Permissions

Android requests permissions when an enabled feature needs them. Grant the permissions required for the connection method you intend to use:

- Bluetooth Classic or BLE requires the relevant Bluetooth permissions.
- Wi-Fi and hotspot operation may require network or nearby-device permissions, depending on the Android version and selected setup.

Permission names and prompts vary by Android version. If a connection service cannot start, check Android's app permission settings and the emulator log.

## Updating

Check the [GitHub releases](https://github.com/autodiag2/ELM327SimAndroid/releases) page or the F-Droid listing for newer versions. Read the release notes when updating, especially when using custom configurations or scripts.

## Next step

Continue with [First simulation](First-simulation), then choose the relevant [connection guide](Home#connect-a-scantool).
