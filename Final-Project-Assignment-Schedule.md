This page tracks the Scrum backlog and sprint schedule for the Raspberry Pi 3 + BME280 Yocto final project.

## Helpful markdown links:
[organizing-information-with-tables](https://help.github.com/en/articles/organizing-information-with-tables)

## Status Icons
Please use these status icons for the status column:

:x: Not started (Issue should include DoD)

:heavy_check_mark: Complete (Issue should contain detail about implementation, DoD in description should be up to date)

:heavy_plus_sign: In Progress (Issue have up to date DoD, should contain detail about status)

:red_circle: Blocked (Issue should include DoD and contain link to blocker)

## Project Backlog
| Target Milestone | Status | Owner  | Issue Link | Definition of Done |
| ---------------- | ------ | ------ | ---------- | ------------------ |
| Sprint 1 | :heavy_check_mark: | Daniel | [Yocto environment setup](https://github.com/diferrans1/aeld-final-project/issues/1) | `bitbake core-image-minimal` succeeds for `MACHINE=raspberrypi3` |
| Sprint 1 | :heavy_check_mark: | Daniel | [Custom layer meta-aesd-bme280 with I2C enabled](https://github.com/diferrans1/aeld-final-project/issues/2) | `aesd-bme280-image` builds; `aesd` distro enables I2C, UART and i2c-dev autoload; `i2c-tools` included |
| Sprint 1 | :heavy_check_mark: | Daniel | [Flash image and boot Raspberry Pi 3](https://github.com/diferrans1/aeld-final-project/issues/3) | Board boots from the SD card; root login works; `/dev/i2c-1` present; `flash.sh` automates flashing |
| Sprint 2 | :heavy_check_mark: | Daniel | [Wire BMP180 and validate the I2C bus](https://github.com/diferrans1/aeld-final-project/issues/4) | `i2cdetect -y 1` shows the sensor at 0x77; register 0xD0 reads `0x55` (BMP180) |
| Sprint 2 | :heavy_check_mark: | Daniel | [User space bme280-reader app](https://github.com/diferrans1/aeld-final-project/issues/5) | Supports BMP180 and BME280; reads calibration data and prints compensated temperature (°C) and pressure (hPa) |
| Sprint 2 | :heavy_check_mark: | Daniel | [Recipe for bme280-reader](https://github.com/diferrans1/aeld-final-project/issues/6) | App built by Yocto, installed at `/usr/bin/bme280-reader` and runs on the board |
| Sprint 2 | :heavy_check_mark: | Daniel | [Sensor change: BMP180 (GY-68) instead of BME280](https://github.com/diferrans1/aeld-final-project/issues/13) | App reads the BMP180 on the board; wiki and issues updated |
| Sprint 3 | :heavy_check_mark: | Daniel | [BMP180 Linux kernel driver](https://github.com/diferrans1/aeld-final-project/issues/7) | Module probes the BMP180 and exposes readings at `/dev/bmp180` |
| Sprint 3 | :heavy_check_mark: | Daniel | [Device tree overlay and driver autoload](https://github.com/diferrans1/aeld-final-project/issues/8) | Overlay `aesd-bmp180.dtbo` enabled in `config.txt`; driver binds at boot with no manual `insmod` (`UU` at 0x77) |
| Sprint 3 | :heavy_check_mark: | Daniel | [Reliability testing and validation](https://github.com/diferrans1/aeld-final-project/issues/9) | 180 readings over 15 minutes with no errors (within 0.3 C and 0.35 hPa); within 0.3 C and about 1 hPa of reference readings; driver reports `EIO` when the sensor is disconnected and recovers when it is reconnected |
| Sprint 3 | :heavy_check_mark: | Daniel | [Final demo video and documentation](https://github.com/diferrans1/aeld-final-project/issues/10) | Demo video linked on the video page; challenges and lessons learned filled in; wiki pages up to date |

## Potential Blockers
| Blocker | Blocks | Status | Mitigation |
| ------- | ------ | ------ | ---------- |
| [Yocto layer branch incompatibility](https://github.com/diferrans1/aeld-final-project/issues/11) | [#1](https://github.com/diferrans1/aeld-final-project/issues/1), [#2](https://github.com/diferrans1/aeld-final-project/issues/2) | :heavy_check_mark: | Pin all layers to `scarthgap`, set `LAYERSERIES_COMPAT`, check with `bitbake-layers show-layers` |
| [In-tree bmp280 driver may claim the BMP180](https://github.com/diferrans1/aeld-final-project/issues/12) | [#7](https://github.com/diferrans1/aeld-final-project/issues/7), [#8](https://github.com/diferrans1/aeld-final-project/issues/8) | :heavy_check_mark: | Unique compatible string `aesd,aesd-bmp180` in the custom overlay; stock `i2c-sensor` overlay not used; in-tree `bmp280` module not installed in the image |
