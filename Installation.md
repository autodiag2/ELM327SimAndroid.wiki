# Installation

## Download the application

The application is distributed through:

- [GitHub releases](https://github.com/autodiag2/ELM327SimAndroid/releases)
- [F-Droid](https://f-droid.org/fr/packages/com.github.autodiag2.elm327emu/)

GitHub releases provide two APK builds. Select the build according to your Android version and whether you need the embedded Godot features.

## Choose the right APK

| Build | APK filename | Minimum Android version | Use this build when |
|---|---|---:|---|
| Standard | `com.github.autodiag2.elm327emu.apk` | Android 5.1 (API 22) | You need the ELM327 emulator and standard simulation features. |
| Full | `com.github.autodiag2.elm327emu-full.apk` | Android 7.0 (API 24) | You also need the embedded Godot vehicle simulation features. |

The full build requires Android 7.0 or later because of the embedded Godot engine. On Android 5.1 or Android 6, use the standard build.

## Install from GitHub releases

1. Open the [releases page](https://github.com/autodiag2/ELM327SimAndroid/releases).
2. Open the latest release.
3. Download the standard or full APK using the table above.
4. Open the downloaded APK on the Android device.
5. Follow Android's installation prompts. Android may ask you to allow the application used to open the APK to install apps from that source.
6. Launch **ELM327 Emulator**.

Only download APK files from the project's official release page or the F-Droid listing.

## Install from F-Droid

1. Open the [ELM327SimAndroid F-Droid page](https://f-droid.org/fr/packages/com.github.autodiag2.elm327emu/).
2. Follow the installation instructions shown by F-Droid.
3. Open **ELM327 Emulator** after installation.

Use the GitHub release page when you specifically need to choose the full build with Godot features.

## Permissions

Android requests permissions when an enabled feature needs them. Grant the permissions required for the connection method you intend to use:

- Bluetooth Classic or BLE requires the relevant Bluetooth permissions.
- Wi-Fi and hotspot operation may require network or nearby-device permissions, depending on the Android version and selected setup.

Permission names and prompts vary by Android version. If a connection service cannot start, check Android's app permission settings and the emulator log.

## Updating

Check the [GitHub releases](https://github.com/autodiag2/ELM327SimAndroid/releases) page or the F-Droid listing for newer versions. Read the release notes when updating, especially when using custom configurations or scripts.

## Next step

Continue with [First simulation](First-simulation), then choose the relevant [connection guide](Home#connect-a-scantool).
