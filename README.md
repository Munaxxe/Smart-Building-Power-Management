<div align="center">

<h1>SMART BUILDING POWER MANAGEMENT</h1>

<p><b>An Arduino-based system that saves power by switching lights and air conditioning according to occupancy, daylight and temperature.</b></p>

![Language](https://img.shields.io/badge/Language-Arduino_C++-89CFF0?style=for-the-badge&logo=arduino&logoColor=white&labelColor=0d1117)
![Board](https://img.shields.io/badge/Board-Arduino_Uno-89CFF0?style=for-the-badge&logo=arduino&logoColor=white&labelColor=0d1117)
![Simulation](https://img.shields.io/badge/Simulation-Proteus-89CFF0?style=for-the-badge&labelColor=0d1117)
![Developer](https://img.shields.io/badge/Developer-Munaxxe-89CFF0?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117)

[Overview](#-overview) · [Features](#-features) · [Circuit](#-circuit) · [Operating Logic](#-operating-logic) · [Pin Map](#-pin-map) · [Quick Start](#-quick-start) · [Structure](#-repository-structure) · [Author](#-author)

</div>

---

## // OVERVIEW

The **Smart Building Power Management** system reduces wasted electricity in a building. An Arduino Uno reads a PIR occupancy sensor, a light sensor (LDR) and a temperature sensor (LM35), then switches the main light and the air conditioner only when they are needed. Status is shown on an LCD and sent as an SMS through a GSM module.

The circuit was designed and simulated in Proteus.

| CATEGORY | DETAILS |
|---|---|
| Project | Smart Building Power Management |
| Type | Embedded systems / energy management |
| Controller | Arduino Uno |
| Sensors | PIR (occupancy), LDR (daylight), LM35 (temperature) |
| Outputs | Main light, air conditioner, LCD, status LEDs, SMS |
| Developer | Munashe Walter Jojo |

---

## // FEATURES

| FEATURE | DESCRIPTION |
|---|---|
| **Occupancy sensing** | PIR sensor detects whether anyone is in the room. |
| **Daylight sensing** | LDR tells the system whether it is day or night. |
| **Automatic lighting** | Light is on only when the room is occupied and dark. |
| **Automatic air conditioning** | Air conditioner runs only while the room is occupied. |
| **Temperature control** | LM35 reading switches the hot-air or cold-air output at 25 °C. |
| **Live LCD status** | 20×4 LCD shows temperature, light status and occupancy. |
| **SMS reports** | SIM900D GSM module sends a status message for each condition. |
| **Serial data logging** | Temperature and state messages are printed over serial. |

---

## // CIRCUIT

<div align="center">

![Smart Building Circuit Diagram](Smart_Building_Circuit.png)

</div>

---

## // OPERATING LOGIC

```mermaid
flowchart TD
    A["Read PIR, LDR and LM35"] --> B{"Occupant?"}
    B -->|Yes| C{"Dark?"}
    C -->|Yes| D["Light ON · Air conditioner ON"]
    C -->|No| E["Light OFF · Air conditioner ON"]
    B -->|No| F["Light OFF · Air conditioner OFF"]
    D --> G["Apply temperature rule"]
    E --> G
    G --> H["Update LCD · Send SMS"]
    F --> H
```

| OCCUPANT | AMBIENT LIGHT | MAIN LIGHT | AIR CONDITIONER |
|:---:|:---:|:---:|:---:|
| Yes | Day | OFF | ON |
| Yes | Night | ON | ON |
| No | Day | OFF | OFF |
| No | Night | OFF | OFF |

**Temperature rule (occupied room only):** at 25 °C or above the cold-air output switches on, below 25 °C the hot-air output switches on.

---

## // PIN MAP

| FUNCTION | ARDUINO PIN |
|---|:---:|
| LDR input | D2 |
| PIR sensor | D3 |
| Main light (relay driver) | D4 |
| Cold-air output | D5 |
| Air conditioner (relay driver) | D7 |
| Hot-air output | A0 |
| LM35 temperature sensor | A1 |
| Normal-usage LED (green) | A2 |
| Buzzer and red LED | A3 |
| LCD (RS, EN, D4–D7) | 13, 12, 11, 10, 9, 8 |
| GSM module (SIM900D) serial | 1, 6 |

---

## // QUICK START

1. Clone the repository.

```bash
git clone https://github.com/Munaxxe/Smart-Building-Power-Management.git
cd Smart-Building-Power-Management
```

2. Keep all the files together in one folder.
3. Open `SmartBuilding.pdsprj` in Proteus and start the simulation.
4. To change the behaviour, edit `SmartBuilding.ino` in the Arduino IDE and rebuild. Compiled `.hex` files are included.

> **Note:** Set your own phone number in the sketch before using the SMS feature.

---

## // REPOSITORY STRUCTURE

```text
Smart-Building-Power-Management/
├── SmartBuilding.ino                                # Arduino sketch
├── SmartBuilding.ino.standard.hex                   # compiled firmware
├── SmartBuilding.ino.with_bootloader.standard.hex   # compiled firmware with bootloader
├── SmartBuilding.pdsprj                             # Proteus project
├── SmartBuilding.pdsprj.MUNAXXE.Munaxxe.workspace   # Proteus workspace file
├── SmartBuilding.PDF                                # circuit diagram
├── SmartBuildingBlk.pdf                             # circuit diagram (alternate version)
├── SmartBuilding.eddx                               # EdrawMax diagram file
├── Smart_Building_Circuit.png                       # circuit diagram image
├── GSMLibraryTEP.hex                                # GSM module simulation model
├── PIRSensorTEP.hex                                 # PIR sensor simulation model
├── InfraredSensorsTEP.HEX                           # infrared sensor simulation model
└── README.md                                        # documentation
```

---

## // REQUIREMENTS

| REQUIREMENT | DETAILS |
|---|---|
| Simulation | Proteus, with Arduino Uno, GSM, PIR, LM35 and LCD models |
| Programming | Arduino IDE (only if you edit the sketch) |
| Libraries | `SoftwareSerial`, `LiquidCrystal`, `Wire` (included with the Arduino IDE) |

---

## // AUTHOR

**Munashe Walter Jojo**
Industrial Electronics Engineer | Software Development | Embedded Systems
Harare, Zimbabwe

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Munaxxe-89CFF0?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117)](https://github.com/Munaxxe)
[![Portfolio](https://img.shields.io/badge/Portfolio-munaxxe.co.zw-89CFF0?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0d1117)](https://munaxxe.co.zw)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Munashe_Walter_Jojo-89CFF0?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117)](https://linkedin.com/in/munashe-walter-jojo)

</div>

---

<div align="center">

Released as a software development project by **MUNAXXE**.
If you find it useful, consider giving the repository a star.

<img src="https://capsule-render.vercel.app/api?type=rect&color=89CFF0&height=3&section=footer" width="100%" />

<br/>

**MUNASHE WALTER JOJO**

<sub>© 2026 MUNAXXE · ALL RIGHTS RESERVED</sub>

</div>
