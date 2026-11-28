# Overview
This project builds a custom, minimal embedded Linux image with **Yocto** for a **Raspberry Pi 3** that reliably reads **temperature and barometric pressure** from a **Bosch BMP180** sensor over the **I2C** bus.

> **Sensor change:** the project was planned around a BME280, but the sensor available is a **BMP180** on a GY-68 board (confirmed on the board: chip ID `0x55` at address `0x77`). It provides the same temperature and pressure measurements; humidity was never in scope. The reader app supports both chips. Names such as `meta-aesd-bme280` and `bme280-reader` are kept from the original plan. See [#13](https://github.com/diferrans1/aeld-final-project/issues/13).

**Goals**
1. Build the smallest Yocto image that boots on the Raspberry Pi 3 with I2C enabled.
2. Flash the image to the device and bring up the I2C bus.
3. Wire the BMP180 and verify it is detected (chip ID `0x55` at address `0x77`).
4. Read compensated temperature and pressure values that are plausible and stable over time.
5. Stretch goal: do the sensor access through a **Linux kernel driver** (custom out-of-tree module), exposing readings to user space.

**Motivation**
The project covers the full embedded Linux workflow: building a custom distribution, board bring-up, hardware interfacing over a standard bus, and kernel driver development. A temperature and pressure node is also the basis for many real IoT and monitoring products.

## Block Diagram
```mermaid
flowchart LR
    subgraph Host["Development Host (Ubuntu)"]
        Y["Yocto / BitBake<br/>poky + meta-raspberrypi<br/>+ meta-oe + meta-aesd-bme280"]
    end
    subgraph RPi["Raspberry Pi 3"]
        direction TB
        APP["User space app<br/>bme280-reader"]
        DRV["Kernel driver<br/>custom module (or i2c-dev)"]
        I2C["I2C1 controller<br/>i2c-bcm2835"]
        APP --> DRV --> I2C
    end
    S["BMP180 sensor, GY-68<br/>(I2C addr 0x77)"]
    Y -- "SD card image (.wic)" --> RPi
    I2C -- "SDA GPIO2 (pin 3)<br/>SCL GPIO3 (pin 5)<br/>3.3V (pin 1), GND (pin 6)" --- S
    RPi -- "UART console / SSH" --> Host
```

# Target Build System
**Yocto Project** (Poky, Scarthgap 5.0 LTS release). Hardware support for the Raspberry Pi comes from the open-source Yocto layers listed below, all on the `scarthgap` branch:

| Layer | Source | Purpose |
| ----- | ------ | ------- |
| `meta`, `meta-poky`, `meta-yocto-bsp` | [poky](https://git.yoctoproject.org/poky/) | Core build system and reference distribution |
| `meta-raspberrypi` | [meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi/) | Raspberry Pi BSP: kernel, bootloader/firmware, device tree overlays, `MACHINE = "raspberrypi3"` |
| `meta-oe` | [meta-openembedded](https://git.openembedded.org/meta-openembedded/) | Extra userspace packages such as `i2c-tools` |
| `meta-aesd-bme280` | This project | Custom image, sensor driver and app recipes, and I2C/sensor configuration |

- Base image: `core-image-minimal`, extended in the custom layer `meta-aesd-bme280`
- I2C enabled through `ENABLE_I2C = "1"` and `KERNEL_MODULE_AUTOLOAD += "i2c-dev"`

# Hardware Platform
- **Raspberry Pi 3** (Model B/B+). This board is supported by the open-source [meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi/) Yocto BSP layer ([docs](https://meta-raspberrypi.readthedocs.io/)). That layer provides the Raspberry Pi kernel, the GPU firmware and bootloader, and the device tree overlays used to enable I2C (`ENABLE_I2C = "1"`). Together with [meta-openembedded](https://git.openembedded.org/meta-openembedded/), it covers all hardware support, so no custom BSP work is needed.
- **BMP180** on a GY-68 breakout board (I2C, fixed address `0x77`). Reference: Bosch BMP180 datasheet (BST-BMP180-DS000). This replaces the BME280 from the original plan because it was the chip available ([#13](https://github.com/diferrans1/aeld-final-project/issues/13)).
- microSD card (8 GB or more), 5V/2.5A power supply, USB-to-TTL serial cable for the console, jumper wires.

| GY-68 pin | Raspberry Pi 3 header pin |
| --------- | ------------------------- |
| VCC       | Pin 1 (3.3V)              |
| GND       | Pin 6 (GND)               |
| SDA       | Pin 3 (GPIO2 / SDA1)      |
| SCL       | Pin 5 (GPIO3 / SCL1)      |
| 3.3       | Not connected             |

![BMP180 wiring](images/bmp180-wiring.png)

All hardware is self-sourced (1x Raspberry Pi 3, 1x BMP180 GY-68). No boards need to be borrowed from the department.

# Open Source Projects Used
- [Yocto Project / Poky](https://www.yoctoproject.org/): build system and reference distribution
- [meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi/): open-source BSP layer for Raspberry Pi hardware support
- [meta-openembedded](https://git.openembedded.org/meta-openembedded/) (`meta-oe`): additional open-source recipes, including `i2c-tools`
- [i2c-tools](https://git.kernel.org/pub/scm/utils/i2c-tools/i2c-tools.git/) (`i2cdetect`, `i2cget`, `i2cdump`): bus bring-up and debugging
- Reference only: Linux mainline IIO driver `drivers/iio/pressure/bmp280*` (which supports the BMP180, BMP280 and BME280), used for checking the compensation formulas

# Previously Discussed Content
- Yocto concepts from the course (layers, recipes, `local.conf`, `bblayers.conf`, building and deploying images)
- Linux kernel modules and character drivers, using `aesdchar` as the basis for the driver structure (`file_operations`, `read`, `ioctl`, locking)
- Cross-compilation and out-of-tree module builds through Yocto (`module` bbclass)
- Optionally `aesdsocket`, to serve sensor readings over the network

# New Content
**Discussed in class but not covered in assignments**
- Running on real hardware instead of QEMU: SD card flashing, serial console, and board bring-up
- Device tree and overlays, used to enable I2C1 and describe the sensor

**Not yet discussed in class**
- The I2C bus protocol and the Linux I2C subsystem (`i2c_driver`, `i2c_client`, `i2c_smbus_*` APIs, `/dev/i2c-*`)
- BMP180 register map, calibration (EEPROM) data, and fixed-point compensation algorithms
- Writing a custom Yocto layer with a kernel-module recipe and user-space app recipe for a physical board

# Shared Material
N/A. No code will be reused from other coursework or previous semesters. The mainline Linux `bmp280` driver and the Bosch datasheets are used only as references for the compensation math.

# Source Code Organization
All project source will be hosted in a single repository at [diferrans1/aeld-final-project](https://github.com/diferrans1/aeld-final-project). This includes:
- The Yocto custom layer `meta-aesd-bme280`, the build configuration, and setup scripts
- The sensor kernel driver and the user-space reader app

No additional repositories are requested.

# Schedule Page
See [Final Project Assignment Schedule](Final-Project-Assignment-Schedule)
