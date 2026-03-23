# 🔋 STM32 Battery Powered Motor Driver System

A compact embedded hardware design integrating battery charging, power management, and motor control using STM32.

---

## 🚀 Overview

This project is a complete hardware platform designed for portable motor-driven applications. It combines USB-C power input, 2S Li-ion battery charging, voltage regulation, and STM32-based control with a MOSFET motor driver.

---

## ⚙️ Features

- 🔌 USB-C Power Input
- 🔋 2S Li-ion Battery Charging (TP5100)
- ⚡ Power Management (5V & 3.3V rails)
- 🧠 STM32 Microcontroller (STM32C011F4P6)
- 🔧 MOSFET-based Motor Driver
- 🔄 Programming Header (SWD)
- 💡 Status Indication LEDs (Charging / Standby)

---

## 🧩 System Architecture
USB-C Input → TP5100 Charger → 2S Battery → LDO (3.3V)
↓
STM32 MCU
↓
MOSFET Motor Driver

---

## 🔌 Hardware Blocks

### 1. Power Input
- USB-C connector
- CC resistors for proper detection
- Input filtering capacitors

### 2. Battery Charging
- TP5100 2S Li-ion charger
- Charge current sensing resistor
- Charging & standby indicators

### 3. Power Regulation
- AMS1117 LDO
- Converts battery voltage to stable 3.3V
- Output filtering capacitors

### 4. Microcontroller
- STM32C011F4P6
- SWD programming interface
- Reset circuit with pull-up and button

### 5. Motor Driver
- N-channel MOSFET (AOD4184A)
- Flyback diode protection
- External motor connection header

---

## 📁 Repository Structure
## 📁 Repository Structure


├── Schematic/
│ ├── TP5100_Power.sch
│ ├── STM32_Controller.sch
│ └── Motor_Driver.sch
├── PCB/ (optional)
├── Docs/
│ └── Block_Diagram.pdf
└── README.md

---

## 🛠️ Components Used

| Component | Description |
|----------|------------|
| TP5100 | 2S Li-ion battery charger |
| STM32C011F4P6 | Microcontroller |
| AMS1117 | 3.3V LDO regulator |
| AOD4184A | MOSFET for motor control |
| USB-C Connector | Power input |
| Inductor (10uH) | Power stage |
| Schottky Diode | Protection |

---

## 📌 Applications

- Portable motor systems
- Smart devices
- Battery-powered automation
- Embedded control systems

---

## ⚠️ Notes

- Ensure proper heat dissipation for TP5100 and LDO
- Verify battery protection before use
- Use appropriate motor current ratings

---

## 📈 Future Improvements

- Add current sensing
- Implement PWM motor control firmware
- Add battery level monitoring
- Design custom PCB layout

---

## 👨‍💻 Author

**Harsh Saini**  
Electronics & Communication Engineer  
Focused on Embedded Systems, Hardware Design & VLSI

---

## ⭐ Contribute

Feel free to fork, improve, and contribute to this project!
