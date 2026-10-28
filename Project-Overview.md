# Overview

The goal of this project is to implement a temperature-control system. A temperature sensor is heated using a power resistor. When the measured temperature reaches a specified threshold, a fan is activated to cool the sensor. The fan speed is adjusted proportionally to the temperature deviation from the threshold.

The hardware block diagram for the system is shown below.

<img width="500" height="350" alt="hw-block-diagram" src="https://github.com/user-attachments/assets/66017893-ee36-4823-b321-a25b0b55e19f" />

# Target Build System

The system will be built using Buildroot.

# Hardware Platform

The system will run on a Raspberry Pi 4 Model B, which I will source myself.

# Open Source Projects Used

I do not intend on using any open-source projects in addition to Buildroot.

# Previously Discussed Content

I may reuse some of the aesdsocket component to implement a TCP server, to which a client may connect and receive logging information.

# New Content

I will enable PWM and I2C support on the Raspberry Pi. PWM will be used to control both the power resistor and the fan. I2C will be used to communicate with the temperature sensor.

# Shared Material

I will not be utilizing any shared material in this project.

# Source Code Organization

Buildroot will be hosted at this repository.

The temperature controller application code will be hosted in a repository at https://github.com/joseph-janadi/temp-controller.git.

# Schedule Page

[Project Schedule](https://github.com/users/joseph-janadi/projects/1)