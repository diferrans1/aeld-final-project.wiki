# Overview

This page provides an overview of Daniel Ferrans' contribution to the AESD Final Project: Yocto Raspberry Pi 3 BME280 Sensor.

# Video Outline
See TODO: add the link to the final project video once it is recorded.

The video demonstrates:
* Building the minimal Yocto image for the Raspberry Pi 3
* Booting the Raspberry Pi 3 and detecting the BME280 on the I2C bus
* Reading temperature and pressure from the BME280 through the Linux driver

## Challenges
My most difficult challenges when implementing this project were:
* TBD
* TBD

## Lessons Learned
The most important topics I learned from this project were:
* **Hardware changes are part of the job.** The project was planned around a BME280, but the sensor available was a BMP180, an older chip from the same Bosch family with similar features ([#13](https://github.com/diferrans1/aeld-final-project/issues/13)). Supply chain issues often force last minute changes like this: parts get replaced by older or newer versions, or by similar parts from the same family. As software developers we need to be agile enough to react quickly. That means checking the hardware actually received (reading the chip ID showed `0x55` instead of `0x60`), adapting the code to support more than one variant, and updating the documentation and plan, instead of treating the change as a blocker.
* TBD
