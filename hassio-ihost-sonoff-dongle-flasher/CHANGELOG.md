# Changelog

## 1.4.0

### Added

-   Added support for **SONOFF Dongle-PP10**.
-   Added support for **SONOFF Dongle-MP10**.
-   Added OpenThread RCP firmware support for **SONOFF Dongle-P**.

## 1.3.4

### Added

-   Added support for **SONOFF Dongle-MZG23**.

## 1.3.3

### Fixed

-   Force Dongle-E and Dongle-LMG21 flashed with Router firmware into pairing mode when it is powered on.
-   Fixed an issue where certain dongles identified as running unknown firmware could not have a firmware selected for flashing.

## 1.3.2

### Fixed

-   Fixed an issue where certain dongles could not be properly recognized during scanning.

## 1.3.1

### Added

-   Force Dongle-PMG24 flashed with Router firmware into pairing mode when it is powered on.

## 1.3.0

### Added

-   Added support for **SONOFF Dongle-PZG23**.

## 1.2.3

### Fixed

-   Fixed the issue where firmware information for certain dongles could not be properly recognized.

## 1.2.2

### Fixed

-   Fixed the issue where firmware version could not be sorted correctly.

## 1.2.1

### Added

-   Add support for **SONOFF Dongle-LMG21**.

## 1.2.0

### Added

-   Added support for **SONOFF Dongle-M** and **Dongle-PMG24**.

### Changed

-   Added a progress bar display during the **Step 1: Connect** process.

## 1.1.1

### Fixed

-   Fixed add-on malfunction caused by accessing Home Assistant through the HTTPS protocol.

## 1.1.0

### Added

-   Supports more architectures (armv7, aarch64, amd64).
-   Supports flashing SONOFF ZBDongle series (ZBDongle-E, ZBDongle-P). \*Note：The ZBDongle-E for the CH9102 chip is currently not supported.
-   Supports flashing OpenThread, MultiPAN, and custom uploaded firmware.
