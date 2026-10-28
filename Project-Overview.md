# Overview

The goal of this project is to implement a temperature-control system. A temperature sensor is heated using a power resistor. When the measured temperature reaches a specified threshold, a status LED is turned on and a fan is activated to cool the sensor. The fan speed is adjusted proportionally to the temperature deviation from the threshold. When the temperature drops below the specified threshold, the status LED and the fan are turned off.

The hardware block diagram for the system is shown below.

<img width="631" height="442" alt="hw-block-diagram" src="https://github.com/user-attachments/assets/5dd08ff7-c727-408d-8e73-ae00fb83ea4d" />

# Target Build System

The system will be built using Buildroot.

# Hardware Platform

The system will run on a Raspberry Pi 4 Model B.

# Open Source Projects Used

I do not intend on using any open-source projects in addition to Buildroot.

# Previously Discussed Content

I may reuse some of aesdsocket to implement a TCP server, to which a client may connect and receive logging information.

I will also be writing a device driver, and so may refer to aesd-char-driver.

# New Content

I will enable PWM and I2C support on the Raspberry Pi. PWM will be used to control both the power resistor and the fan. I2C will be used to communicate with the temperature sensor.

I will also be adding a node to the device tree and creating a GPIO device driver.

# Shared Material

I will not be utilizing any shared material in this project.

# Source Code Organization

Buildroot will be hosted in [this](https://github.com/joseph-janadi/aeld-final-project.git) repository.

The temperature controller application code will be hosted in a repository at [temperature-controller](https://github.com/joseph-janadi/temperature-controller.git).

# Schedule Page

[Project Schedule](https://github.com/users/joseph-janadi/projects/1)