# Install and update

These instructions cover the ARM64 Marauder package for Cardputer Zero. The Cardputer needs internet access and its normal Debian package sources for any missing dependencies. The [latest GitHub release](https://github.com/justcallmekoko/Marauder-CardputerZero/releases/latest) has the public package; the CardputerZero AppStore is another install and update option after its listing is approved.

## Install from a terminal on the Cardputer

Run this single command in a directory where you want the downloads saved. It downloads the latest package and checksum, verifies the package, and installs it with its dependencies:

```sh
curl -fL -o Marauder_arm64.deb https://github.com/justcallmekoko/Marauder-CardputerZero/releases/latest/download/Marauder_arm64.deb && curl -fL -o Marauder_arm64.deb.sha256 https://github.com/justcallmekoko/Marauder-CardputerZero/releases/latest/download/Marauder_arm64.deb.sha256 && sha256sum -c Marauder_arm64.deb.sha256 && sudo apt install -y ./Marauder_arm64.deb
```

Open **APPLaunch → Marauder** after installation. You can remove the two downloaded files afterward.

If you installed version 0.6.116 or earlier, first run `sudo apt remove marauder`, then use the command above. The older package removes its legacy radio permission rule when removed. Captures and settings in your home directory remain available. Version 0.6.117 and later can upgrade directly.

## Manual transfer

The [release Assets](https://github.com/justcallmekoko/Marauder-CardputerZero/releases/latest) also contain a versioned `.deb` and its `.sha256` file. Download both, run `sha256sum -c <checksum-file>` from their directory, and copy the package to the Cardputer by USB or SSH. Run `sudo apt install ./<package-file>.deb` on the Cardputer. Development builds are available as short-lived artifacts from [CI runs](https://github.com/justcallmekoko/Marauder-CardputerZero/actions/workflows/ci.yml).

## Update

Open **Device → App Updates** to check the approved AppStore version. When it offers an update, exit Marauder, open AppStore, refresh its catalog, and update there. The screen can show release notes from GitHub or tell you that a GitHub release is awaiting AppStore approval. Press `D` to check again. Marauder does not install packages inside the app.

For a newer GitHub release before AppStore approval, exit Marauder and run the one-line command above, or install the verified versioned package manually. Reopen it from APPLaunch. User settings, captures, GPS logs, and maps in the home directory are outside the application package. Keep a backup of important recordings before changing versions.

For source builds, the CI package job uses `cmake --workflow --preset cp0-cross-package` and writes the Debian package under `dist/`. See the repository [build instructions](https://github.com/justcallmekoko/Marauder-CardputerZero#build-from-source) for the setup.
