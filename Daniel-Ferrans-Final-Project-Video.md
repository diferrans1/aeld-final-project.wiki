# Overview

This page provides an overview of Daniel Ferrans' contribution to the AESD Final Project: Yocto Raspberry Pi 3 BMP180 Sensor. I was the only member of the team, so I was responsible for the whole implementation:
* The Yocto Scarthgap build: the custom `meta-aesd-bme280` layer, the `aesd` distro and the `aesd-bme280-image` image
* Board bring-up on the Raspberry Pi 3: flashing, serial console and I2C
* Wiring and validating the BMP180 sensor
* The `bme280-reader` user space app
* The `aesd-bmp180` kernel driver and its device tree overlay

See the [Project Overview](Project-Overview) for the full design.

# Video Outline
See [Final project demo video](https://embcousera.s3.us-east-2.amazonaws.com/final-web-720p.mp4)

The video demonstrates:
* The project goals and the block diagram: Yocto image, Raspberry Pi 3, BMP180 on I2C
* The repository: the `poky`, `meta-raspberrypi` and `meta-openembedded` submodules, the custom layer and its recipes
* Building the image with `build.sh` and writing it to the SD card with `flash.sh`
* The BMP180 wiring on the Raspberry Pi 3 header
* Booting the board, logging in over the serial console and detecting the sensor with `i2cdetect -y 1` (address `0x77`)
* Reading temperature and pressure with the `bme280-reader` user space app
* The `aesd-bmp180` kernel driver: `dmesg` probe message, binding at boot through the device tree overlay, and `cat /dev/bmp180`
* Fresh readings on every read: the temperature goes up when the sensor is touched

## Challenges
My most difficult challenges when implementing this project were:
* **A different sensor than planned.** The app found no sensor at `0x76`. Reading the chip ID showed `0x55` at `0x77`, a BMP180 instead of a BME280. I had to add support for its registers, its calibration format and its compensation math ([#13](https://github.com/diferrans1/aeld-final-project/issues/13)).
* **Wiring.** The first wiring used the wrong column of the header, so the bus showed nothing. A wiring diagram of the header pins helped fix it.
* **Getting the compensation math right.** The BMP180 pressure result was off until a wrong constant in the last step was found by testing against the datasheet example.
* **Making the driver bind at boot.** The in-tree `bmp280` driver also supports the BMP180, so the overlay uses its own compatible string ([#12](https://github.com/diferrans1/aeld-final-project/issues/12)). The module also did not load at boot at first: a machine override in the distro replaced the autoload list, which I found with `bitbake -e`.
* **Building the kernel module.** It could not be built against the host kernel because of a compiler mismatch, so it was built and checked with the Yocto toolchain instead.

## Lessons Learned
The most important topics I learned from this project were:
* **Hardware changes are part of the job.** The project was planned around a BME280, but the sensor available was a BMP180, an older chip from the same Bosch family with similar features ([#13](https://github.com/diferrans1/aeld-final-project/issues/13)). Supply chain issues often force last minute changes like this: parts get replaced by older or newer versions, or by similar parts from the same family. As software developers we need to be agile enough to react quickly. That means checking the hardware actually received (reading the chip ID showed `0x55` instead of `0x60`), adapting the code to support more than one variant, and updating the documentation and plan, instead of treating the change as a blocker.
* **Keep the code flexible.** Sensors can change without notice, so the code should not assume one exact part. The reader app detects the chip by its ID, can probe more than one address, and keeps the compensation code for each chip in its own module. That made supporting the BMP180 a small change, and the same code was reused by the kernel driver.
* **Use a good power supply.** The Raspberry Pi 3 needs a power source of at least 2 A for the board and the sensor to work correctly. A weaker supply can cause problems that look like software or wiring bugs.
* **Be patient with the first build.** The first Yocto build takes a long time, because it fetches and compiles the toolchain, the kernel and every package from source. It also needs a lot of free disk space. Later builds are much faster because they reuse the shared state cache.
