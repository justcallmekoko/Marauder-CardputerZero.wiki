# Flash a C5 Wardriver

**Device → C5 Wardriver Flash** can cache a supported [C5 Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver) release, then install it on an ESP32-C5 over USB serial. Download while online; a verified saved release can be flashed later without internet access. Connect the C5 to a Cardputer USB host port or the enabled expansion USB pins. It should appear as a port such as `/dev/ttyUSB0` or `/dev/ttyACM0`.

## Save a release for offline use

1. Press `T` to choose **JCMK C5 Wardriver** or **LilyGo T-Dongle C5**. The ESP32-C5 chip alone cannot tell Marauder which board is connected, so select the actual hardware.
2. Press `C` to check the latest stable release. Press `D` to download the manifest and all four images for the selected board.
3. Wait for Marauder to verify each image's size and SHA-256 before it marks the release available. Press `V` to cycle saved versions. `R` refreshes the saved-release and serial-port lists.

Saved files live under `~/.local/share/marauder/c5-wardriver/<version>/<target>/`. The feature accepts stable releases with a [C5 Wardriver installer manifest](https://github.com/justcallmekoko/ESP32DualBandWardriver/tree/main/installer); older releases without that manifest are unavailable in this screen.

## Choose a port and install mode

Press `S` to select the USB serial port. Press `M` to switch modes:

| Mode | Use it when | What happens |
| --- | --- | --- |
| **App / keep settings** | The connected C5 Wardriver has the matching partition table. | Marauder checks the table, then writes the app image and OTA selector for `app0` without erasing the rest of flash. |
| **Full / erases all** | The board is new or its layout is unknown. | Marauder erases the entire C5 flash, then writes the verified bootloader, partition table, OTA data, and app. Existing C5 settings and logs are lost. |

Marauder checks the attached C5's flash capacity before writing. Press `Enter` to review the board, release, port, and mode; press `Y` to confirm. `Esc` cancels before writing starts. Keep the C5 connected while the progress screen is active. An in-progress flash cannot be interrupted from the UI. Online checks and downloads also run to completion before the screen accepts keys again. Wait for readback verification to pass, then power-cycle the C5.

The app package bundles esptool 4.11 and supplies its pyserial and intelhex dependencies. It does not require you to install esptool separately.

## If flashing cannot start

- Check that the board is powered, its USB serial port is visible, and the selected board type matches the hardware. Press `R` after connecting it.
- Check that the selected release finished downloading and verification. A partially downloaded release is not eligible for offline flashing.
- Use **Full / erases all** when an app-only update reports a partition-layout mismatch, after reviewing its data-loss warning.
- Keep the USB connection stable until readback verification completes. If it fails, repeat the full install with the same verified files.

This screen flashes C5 Wardriver node firmware. It does not update the Marauder app itself; see [Install and update](Install-and-Update) for Cardputer app updates.
