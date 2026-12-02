
# 🌡️ Temperature-Dependent Fan Speed Control

A temperature-controlled cooling system designed and built as a team project for the **Electronic Circuits I Laboratory** course at BRAC University.

## Overview

The system measures the surrounding temperature and automatically adjusts the speed of a 12 V DC fan. The hotter it gets, the faster the fan runs.

## How It Works

1. A **DS18B20** digital temperature sensor measures the ambient temperature.
2. The **Arduino Uno** reads the value and processes it.
3. Based on the temperature, the Arduino generates a control signal (PWM) for an **IRFZ44N MOSFET**.
4. The MOSFET switches and controls the **12 V DC fan**.
5. An **OLED display** shows the temperature and system data.

## Components

| Component | Role |
| Arduino Uno | Control unit and data processing |
| DS18B20 | Digital temperature sensing |
| IRFZ44N MOSFET | Fan switching/control |
| 12 V DC Fan | Cooling system |
| OLED Display | Temperature/data monitoring |

## What We Learned

- Sensor interfacing
- Microcontroller programming
- MOSFET switching
- Circuit implementation and troubleshooting
- Applying electronic circuit theory to a practical temperature-control system


## Demonstration

🎥 Demo video:sha256:b92c6e1fa9d521a6dd02a7a9e7219644b3afd7bd46bd4299de3677931c8b06bc


## Course

Electronic Circuits I Laboratory, BRAC University
