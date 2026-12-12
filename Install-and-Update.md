# Install and update

These instructions cover the ARM64 **test package** for Cardputer Zero. Once Marauder appears in the CardputerZero AppStore, install or update it there. The repository's prepared Store manifest does not mean a listing is live. The Cardputer needs its normal network connection to install any missing Debian dependencies.

## Get the package

1. Open the repository's [CI runs](https://github.com/justcallmekoko/Marauder-CardputerZero/actions/workflows/ci.yml). Choose a successful run for the commit you want. A maintainer can also run **CI** manually on the desired branch.
2. Download the `marauder-cardputerzero-arm64-<commit>` artifact from its **arm64-package** job. GitHub retains these test artifacts for 14 days. Extract the archive to obtain `Marauder_<version>_rev1_arm64.deb` and its `.sha256` file.
3. Check the download before copying it. For example, run `sha256sum Marauder_*_arm64.deb` and compare the digest with the adjacent `.sha256` file. The checksum file may name the package with a `dist/` prefix. `dpkg-deb -f Marauder_*_arm64.deb Architecture` should report `arm64`.

## Install on the Cardputer

Copy the `.deb` to the Cardputer using a USB drive or SSH. In a terminal on the Cardputer, from the directory containing the file, run:

```sh
sudo apt install ./Marauder_*_arm64.deb
```

Use **APPLaunch → Marauder** to start the app. The Debian package declares the runtime dependencies for Wi-Fi, Bluetooth, GPS, USB storage, and map downloads; `apt` installs missing dependencies from the configured package sources. The package also installs the narrowly scoped radio helpers used for monitor-mode switching and passive Bluetooth capture. A local user must be in the `sudo` group for those helpers.

## Update

For a published release, open **Device → App Updates**. The screen checks the latest GitHub release, displays its release notes, and offers a confirmed install when its version is newer. Keep the Cardputer connected to the internet and powered during installation, then exit and reopen Marauder. Press `D` to check again. The updater uses the versioned ARM64 package attached to a GitHub Release; short-lived CI artifacts are not offered as in-app updates.

For an unpublished test build, exit Marauder, download the newer ARM64 artifact, verify it, and run the same `sudo apt install ./Marauder_*_arm64.deb` command with the new package. Reopen it from APPLaunch. Either method replaces the installed application package; saved captures, GPS logs, portal files, credential captures, maps, and per-user settings in the user's home directory are outside the package. Keep a backup of important recordings before changing versions.

The CardputerZero AppStore and Marauder's in-app updater are separate: the Store installs its approved package, while **App Updates** checks versioned packages in this repository's GitHub Releases. A Store submission alone does not create a GitHub release.

For source builds, the CI package job uses `cmake --workflow --preset cp0-cross-package` and writes the Debian package under `dist/`. See the repository [build instructions](https://github.com/justcallmekoko/Marauder-CardputerZero#build-from-source) for the setup.
