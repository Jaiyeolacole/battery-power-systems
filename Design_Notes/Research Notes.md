###### Design of a 7S Li-ion Battery Management and USB-C Power Delivery Charging System with Active Cell Balancing and up to 100 W Charging Capability.



source:
https://www.ti.com/tool/PMP41062?utm\_source=chatgpt.com
https://www.ti.com/lit/ta/ssztd49a/ssztd49a.pdf?ts=1785266763413\&ref\_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FBQ25798



this project is divided into 3 main categories:

1\. USB-C Power Delivery input

2\. 7S BMS

3\. Battery charger



&#x20;                      **USB-C RECEPTACLE**

&#x20;                             **│**

&#x20;                      **ESD / Surge Protection**

&#x20;                             **│**

&#x20;                             **▼**

&#x20;                   **┌─────────────────────┐**

&#x20;                   **│ USB-C PD SINK       │**

&#x20;                   **│                     │**

&#x20;                   **│ TPS25751A           │**

&#x20;                   **│ or STUSB4500        │**

&#x20;                   **└──────────┬──────────┘**

&#x20;                              **│**

&#x20;                        **20 V / 5 A**

&#x20;                        **100 W maximum**

&#x20;                              **│**

&#x20;                              **▼**

&#x20;                   **┌─────────────────────┐**

&#x20;                   **│ 7S BATTERY CHARGER  │**

&#x20;                   **│                     │**

&#x20;                   **│ BQ25756             │**

&#x20;                   **│ Buck-Boost          │**

&#x20;                   **└──────────┬──────────┘**

&#x20;                              **│**

&#x20;                         **CC/CV Charging**

&#x20;                              **│**

&#x20;                              **▼**

&#x20;                   **┌─────────────────────┐**

&#x20;                   **│ 7S LI-ION BATTERY   │**

&#x20;                   **│                     │**

&#x20;                   **│ 4.2V × 7 = 29.4V    │**

&#x20;                   **└──────────┬──────────┘**

&#x20;                              **│**

&#x20;              **┌───────────────┼──────────────┐**

&#x20;              **│               │              						    │**

&#x20;              **▼               ▼            						    ▼**

&#x20;       **Cell Voltage       Temperature   					  Current**

&#x20;        **Monitoring         Monitoring    					 Sensing**

&#x20;              **│               │              │**

&#x20;              **└───────────────┼──────────────┘**

&#x20;                              **│**

&#x20;                              **▼**

&#x20;                   **┌─────────────────────┐**

&#x20;                   **│ BQ76952             │**

&#x20;                   **│                     │**

&#x20;                   **│ 7S BMS AFE          │**

&#x20;                   **│ Protection          │**

&#x20;                   **│ Cell Monitoring     │**

&#x20;                   **│ Passive Balancing   │**

&#x20;                   **└──────────┬──────────┘**

&#x20;



**Charge break down**

for a 7S battery, the max charging voltage is 7 x 4.2V = 29.4V

100W = 20V x 5A, for safe charging



20V input can't charge a 29.4V battery pack.

so there is a need for buck/boost converter



###### **BMS chip:**

BQ76952 (supports upto 3-s to 16-s) monitoring and protection

BQ76942 (supports upto 3-s to 10-s) monitoring and protection

BQ76952 and BQ76942 are passive BMS

* Individual cell voltage monitoring
* Overvoltage protection
* Undervoltage protection
* Overcurrent protection
* Short-circuit protection
* Overtemperature protection
* Undertemperature protection
* Current measurement
* Coulomb counting
* Open-wire detection
* High-side NFET control
* Up to nine external thermistors
* I²C
* SPI
* HDQ
* Autonomous or host-controlled passive cell balancing



**USB-C PD chip:**

TPS25751 (rated 20V, 5A) requires firmware

TPS25730 (rated 20V, 5A) non firmware





**USB-C PD controller**

1. **STUSB4500**
2. **TI TPS25751A1**



**=============================================================================**

**STEP BY STEP BREAK DOWN PROCESS**

**USB-C Receptacle**

&#x20;       **│**

&#x20;       **▼**

**USB-C PORT PROTECTION**

**(TPD4S480 + required VBUS protection)**

&#x20;       **│**

&#x20;       **▼**

**TPS26750**

**USB-C PD SINK**

&#x20;       **│**

&#x20;       **│ I²C / control**

&#x20;       **▼**

**BQ25756E**

**BUCK-BOOST CHARGER**

&#x20;       **│**

&#x20;       **▼**

**3S–7S Li-ion Battery Pack**

&#x20;       **│**

&#x20;       **▼**

**BQ76952**

**PASSIVE BMS**

&#x20;       **│**

&#x20;       **│ I²C**

&#x20;       **▼**

**ESP32-S3**

**SYSTEM MCU**

&#x20;       **│**

&#x20;       **├── Wi-Fi**

&#x20;       **├── BLE**

&#x20;       **├── Battery telemetry**

&#x20;       **├── SOC / SOH**

&#x20;       **└── System control**

**=================================================================**





**SCHEMATIC BREAKDOWN
01\_USB\_C\_INPUT.kicad\_sch**

**02\_USB\_PD.kicad\_sch**

**03\_BUCK\_BOOST\_CHARGER.kicad\_sch**

**04\_BATTERY\_BMS.kicad\_sch**

**05\_MCU\_TELEMETRY.kicad\_sch**

**06\_SYSTEM\_POWER\_OUTPUT.kicad\_sch**

