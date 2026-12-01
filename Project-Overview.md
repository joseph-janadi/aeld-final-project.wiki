# Overview

The goal of this project is to implement a temperature-control system. A temperature sensor is heated using a power resistor. When the measured temperature is above a specified lower threshold, a fan is activated to cool the sensor. The fan speed is adjusted proportionally to the temperature deviation from the lower threshold until a specified upper threshold is reached, above which point the fan is set to maximum speed. The fan speed is determined by measuring pulse rate.

The hardware block diagram for the system is shown below.

<img width="660" height="442" alt="hw-block-diagram" src="https://github.com/user-attachments/assets/af72d287-170b-4fa1-ad7b-35b23dc58c58" />

# Target Build System

The system will be built using Buildroot.

# Hardware Platform

The system will run on a Raspberry Pi 4 Model B.

# Open Source Projects Used

I do not intend on using any open-source projects in addition to Buildroot and its base platform packages.

# Previously Discussed Content

I do not intend on reusing any previously discussed content except for Buildroot configuration and implementation.

# New Content

I will enable I2C, PWM, and GPIO support on the Raspberry Pi. I2C will be used to communicate with the temperature sensor. PWM will be used to control both the power resistor and the fan. GPIO will be used to measure fan speed.

# Shared Material

I will not be utilizing any shared material in this project.

# Source Code Organization

Buildroot will be hosted in [this](https://github.com/joseph-janadi/aeld-final-project.git) repository.

The temperature controller application code will be hosted in a repository at [temperature-controller](https://github.com/joseph-janadi/temperature-controller.git).

# Schedule Page

[Project Schedule](https://github.com/users/joseph-janadi/projects/1)

# Student Video Demo

[Video Demo Page](https://github.com/joseph-janadi/aeld-final-project/wiki/Final-Project-Video)