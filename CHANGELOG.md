# Changelog

## [Unreleased]

### 🐛 Bug Fixes

- *(device)* Auto-recover from fatal HID errors that occur while the device stays enumerated (e.g. `0x8007001F` ERROR_GEN_FAILURE under sustained high-frequency image writes such as a clock action). Previously `handle_error` ended the device task permanently because no USB reconnect event fires in this case, freezing the device. `handle_error` now sets a `NEEDS_RESCAN` flag that the watcher polls (~1s) to re-scan and respawn the device task, which naturally throttles retries and lets the device self-heal.
- *(device)* Bound device init (connect + brightness + clear + flush) with an 8s timeout so a broken/flaky device can never hang the device task — and therefore the auto-recovery loop — forever. On timeout, the task ends and flags a rescan to retry cleanly instead of stranding the device in an unresponsive "initializing" state.
- *(device)* Always close the locally-owned HID handle on device-task exit, even when `handle_error` already removed the device from `DEVICES`. Previously the handle leaked on every error/recovery cycle, which eventually wedged the device permanently so `Device::connect()` blocked and every reconnect timed out (device appeared frozen).

## [0.11.0] - 2026-06-13

### 🚀 Features

- *(device)* Add periodic keepalive ping every 10s to detect and recover frozen devices after system sleep
- *(watcher)* Add wall-clock sleep detection — on wake, force full device rescan and reconnection

## [0.10.1] - 2026-06-04

### 🐛 Bug Fixes

- *(watcher)* Auto-restart watcher on stream end/crash, fixing device unresponsive after sleep/resume

All notable changes to this project will be documented in this file.

## [0.10.0] - 2026-06-01

### 🚀 Features

- *(device)* Debounce flush, improving responsiveness (#39)

### 🐛 Bug Fixes

- *(device)* Change flush debounce wait to 50ms, log on flush

### 💼 Other

- *(deps)* Bump mirajazz to 0.11.2
- *(deps)* Bump mirajazz to 0.15.1

### ⚙️ Miscellaneous Tasks

- Remove `just prepare` from README
- Reformat

## [0.9.5] - 2026-02-27

### 🚀 Features

- *(device)* Add support for Womier D15 (#32) (#33)
- *(device)* Add support for Ajazz AKP153R (rev. 2) (#35)

## [0.9.4] - 2025-11-23

### 🚀 Features

- *(device)* Add support for Soomfon Stream Controller XF-CN001 (1500:3003) (#27)
- Move some debug logs to info

### 📚 Documentation

- *(readme)* Removed correction about Soomfon Stream Controller

## [0.9.3] - 2025-09-24

### 🐛 Bug Fixes

- *(device)* Fixed incorrect device mappings for akp153, again...

## [0.9.2] - 2025-09-19

### 🐛 Bug Fixes

- *(udev)* Removed unneeded udev rules, removed plugdev

### 💼 Other

- *(ci)* Added git cliff config
- *(just)* Added release command

### ⚙️ Miscellaneous Tasks

- Reduce log level to info

## [0.9.1] - 2025-09-17

### 🐛 Bug Fixes

- *(device)* Fixed incorrect mappings for akp153

## [0.9.0] - 2025-09-11

### 💼 Other

- *(deps)* Bump mirajazz to v0.9.0

### 🚜 Refactor

- Replace supports_both_states with pv 3

## [0.8.0] - 2025-09-10

### 💼 Other

- *(deps)* Bump mirajazz to v0.8.1

### 🚜 Refactor

- Migrate to protocol_version instead of is_v2 bool

### ⚙️ Miscellaneous Tasks

- Added soomfon studio control deck to readme

## [0.7.4] - 2025-08-30

### 🚀 Features

- *(device)* Add support for Mars Gaming MSD-ONE (#15)

## [0.7.3] - 2025-08-20

### ⚙️ Miscellaneous Tasks

- Replace HSV293 with HSV293S in icon and README
- Replace HSV293 with HSV293S in manifest

## [0.7.2] - 2025-08-16

### 🚀 Features

- *(device)* Added mappings for HSV293SV3_1005 (#11)

## [0.7.1] - 2025-08-10

### 🚀 Features

- *(device)* Added mappings for HSV293SV3 (#9)

## [0.7.0] - 2025-08-03

### 🚀 Features

- *(device)* Add support for Ajazz AKP153E (rev. 2) (#8)

### 💼 Other

- *(deps)* Bump mirajazz to v0.7.0

## [0.6.2] - 2025-07-16

### 🚀 Features

- *(device)* Add support for TMICE Stream Controller (#6)

## [0.6.1] - 2025-07-15

### ⚙️ Miscellaneous Tasks

- *(readme)* Added maddog gk150k to supported devices in readme

## [0.6.0] - 2025-06-29

### 🚀 Features

- V1 and v2 device support in kinds

### 🐛 Bug Fixes

- [**breaking**] Hardcode serial number for v1 devices, suffix id with the device type

### 📚 Documentation

- Document known issue about serial number

## [0.5.0] - 2025-06-28

### 🚀 Features

- Backport crosscompilation stuff from akp03

### 🐛 Bug Fixes

- Added missing udev rules for Maddog GK150K, fixes #4

### 💼 Other

- *(deps)* Bumped mirajazz to 0.6.2 to fix macOS issue
- Remove custom dockerfile since cargo-zigbuild updated docker image to rust 1.87.0

## [0.4.0] - 2025-06-17

### 🚀 Features

- Added Mad Dog GK150K mappings

### 🚜 Refactor

- [**breaking**] Akp03 changes backport step 1/4
- [**breaking**] Akp03 changes backport step 2/4
- [**breaking**] Akp03 changes backport step 3/4
- [**breaking**] Akp03 changes backport step 4/4

### ⚙️ Miscellaneous Tasks

- Update version information in readme

## [0.3.0] - 2025-05-14

### 🚀 Features

- Handle sigterm to properly shutdown device when OS shuts down

### ⚙️ Miscellaneous Tasks

- Rename release build file

## [0.2.0] - 2025-05-05

### 🚀 Features

- Device shutdown on close

### 🚜 Refactor

- Move device namespace to const in mappings

### ⚙️ Miscellaneous Tasks

- More detailed comment about DEVICE_NAMESPACE

## [0.1.0] - 2025-04-29

### 🚀 Features

- First version, mostly copy of akp03 plugin with input handling for akp153

<!-- generated by git-cliff -->
