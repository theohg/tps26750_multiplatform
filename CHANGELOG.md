# Changelog

All notable changes to this library are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-12-23

### Fixed

- RP2040 and STM32: the I2C timeout is now 50 ms instead of 5 ms. The TPS26750 stretches the clock for about 10 ms while it handles a USB-C attach. Giving up earlier left it in the middle of a transfer, and the next reads returned unrelated memory contents, for example source capabilities that no charger sent.
- `readRegister()` checks the Byte Count of the fixed-size registers and reports `TPS26750_ERR_I2C` when it is wrong, instead of returning such data.

## [1.0.2] - 2026-07-06

### Added

- Native/host platform branch (`TPS26750_PLATFORM_NATIVE`/`_HOST`) for host/unit-test builds without MCU peripherals.

### Changed

- STM32 (HAL) and RP2040 (Pico SDK) I2C helpers now bound every transaction with a timeout instead of blocking forever, so a clock-stretching or locked-up slave returns `false` instead of hanging the caller.

## [1.0.1] - 2026-06-30

### Added

- `getPowerStatus()` to read the POWER_STATUS register (0x3F), exposing the advertised Type-C current (Rp level) for sources that don't negotiate PD.

## [1.0.0] - 2026-06-25

### Added

- Initial release: multiplatform driver for the TI TPS26750 USB Type-C Power Delivery controller over I2C (Arduino, ESP32, STM32, RP2040), built around a per-instance I2C bus handle, with CI and release workflows and example sketches.
