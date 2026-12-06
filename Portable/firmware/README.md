# Firmware preparation

Every LightTouch app prepares devices with **firmwarekit** ([crates/lighttouch-firmware](../../crates/lighttouch-firmware), Rust, ported from upstream Light Touch for Mac's Swift preparer). It turns a stock IPSW into a prepared device for any board in [firmware-catalog.json](firmware-catalog.json), using only its own code: no mounts, no root, no macOS tools. The desktop app and the Android APK both run it as a separate program.

```sh
scripts/build.sh firmwarekit          # build/firmwarekit/linux/firmwarekit
scripts/build.sh firmwarekit-android  # build/firmwarekit/android (the Rust Android target, NDK clang)
scripts/build.sh firmware-tools       # on a Mac: build/firmware-tools (the guest tools preparation installs)

build/firmwarekit/linux/firmwarekit create --catalog Portable/firmware/firmware-catalog.json \
  --id n81ap-10B500 --ipsw iPod4,1_6.1.6_10B500_Restore.ipsw --out n81ap-10B500 --guest-tools build/firmware-tools
```

`create` prints one JSON event per line (`begin` with each step's expected seconds, `step`, `progress`, `warning`, `error`, `done`). iOS 4 and later boot the new system with the LightTouch engine (`firmwarekit oneshot`, which loads `LTM_QEMU_DYLIB`, else the `libqemu-arm` library beside it): once to create the data-protection keybag, and on the A4 boards once more so iOS finishes its first-start setup (`it_seal` halts it). The iPod touch 2G's keybag boot runs its boot ROM (iBoot-240.4), which no IPSW carries: pass it with `--bootrom`. On Android the boot asks the system for fast cores and performance hints.

## Root partition size

The root partition holds iOS system files, jailbreak packages and tweaks. When preparing a new device, the desktop and Android apps offer the firmware default and supported sizes from 2, 3, 4 and 6 GiB. The iPad 1, iPod touch 3G and 4G, and iPhone 3GS and 4 use the split NAND layout. The iPhone 5 has a 3 GiB minimum and uses a separate restore layout. The original iPhone and iPod touch 1G and 2G use a single volume with a fixed size.

Automatic uses the firmware allocation on standard devices and recommends 4 GiB on devices prepared with Cydia. Choose **Default** to use the original firmware allocation even with Jailbreak enabled. The iPhone 5 preparation does not install Cydia. LightTouch keeps `/.cydia_no_stash` on Cydia installations so Cydia leaves system files on the already-expanded root volume.

Both `firmwarekit create` and `lighttouch prepare` accept `--root-partition-mib 4096`, another whole MiB value, or `--root-partition-mib default`. The preparer checks the recipe, restore metadata and HFS image. Added root capacity comes out of Data, with at least 2 GiB reserved for Data on custom layouts. This setting is for new preparation only. Existing devices and imports keep their storage layout.

The work images grow as sparse files where the host supports them. The split NAND writer maps added space as files and filesystem metadata need it, and the iPhone 5 restore stream carries allocated blocks. Larger bitmaps, metadata and later guest writes can add to actual disk usage. On a filesystem without sparse-file support the temporary images can take their full logical size. The decrypt cache contains stock IPSW components only, and each preparation builds new volumes and records their capacities in `device.lock.json`.

## How preparation runs

firmwarekit extracts the raw volume from UDIF and edits the HFS image directly, preserving filesystem metadata across supported hosts.

Measured on Linux: n72ap-7E18 takes 39 s (no boots), n72ap-8C148 53 s, and n81ap-10B500 about 4½ minutes, against 7 minutes before it installed the preinstalled assets itself and turned off the dead services (interleaved on the same host). On a Poco F3, n72ap-7E18 takes 54 s.

The other files here are historical audit notes from the earlier n72-only C++ preparer, and the read-only shutdown evidence tools ([SHUTDOWN-EVIDENCE.md](SHUTDOWN-EVIDENCE.md)).
