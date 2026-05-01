# Low-Cost PV Monitor

A low-cost solar power monitoring system built using the ESP32-C3 microcontroller. This project measures photovoltaic (PV) panel output voltage and monitors environmental conditions (temperature, humidity, and atmospheric pressure) using a BME280 sensor. Data is logged via a serial connection to a PC in CSV format for analysis.

Built as a final year BEng Mechatronic Engineering project at the University of Manchester, this system demonstrates that functional solar monitoring can be achieved for under £35 using readily available components — without expensive commercial instrumentation.

---

## Table of Contents
- [Introduction](#introduction)
- [System Overview](#system-overview)
- [Hardware Requirements](#hardware-requirements)
- [Installation Instructions](#installation-instructions)
- [How to Run](#how-to-run)
- [Technical Details](#technical-details)
- [Known Issues and Future Improvements](#known-issues-and-future-improvements)

---

## Introduction

Commercial solar monitoring systems typically cost between £500 and £1,500, making them inaccessible for students, hobbyists, and small-scale installers. This project provides a fully documented, open-source alternative that can be built from scratch using components available from any general electronics supplier.

The system uses an ESP32-C3 microcontroller to read PV panel voltage through a resistive voltage divider circuit and a BME280 environmental sensor to capture ambient conditions. Readings are taken every 30 seconds and output over USB serial in CSV format, which can be logged and analysed in spreadsheet software such as Microsoft Excel.

---

## System Overview

The monitoring system consists of the following main components:

- **ESP32-C3** — microcontroller with built-in 12-bit ADC and Wi-Fi
- **Voltage divider circuit** — 100 kΩ and 20 kΩ resistors to scale PV panel voltage down to within the ADC input range (0–3.3 V)
- **BME280 sensor** — measures ambient temperature, relative humidity, and atmospheric pressure over I2C
- **PV panel** — the solar panel under test (rated 17 V maximum power voltage)

> 📷 *Add your breadboard wiring photo and circuit schematic here.*
> You can drag and drop images directly into the GitHub repository and reference them like this:
> `![Wiring diagram](images/wiring.jpg)`

---

## Hardware Requirements

| Component | Quantity | Approximate Cost |
|---|---|---|
| ESP32-C3 development board | 1 | £8.00 |
| BME280 sensor module (I2C variant with SDA pin) | 1 | £6.00 |
| PV solar panel | 1 | £18.33 |
| 100 kΩ resistor | 1 | <£1.00 |
| 20 kΩ resistor | 1 | <£1.00 |
| Breadboard | 1 | <£3.00 |
| Jumper wires | Several | <£2.00 |
| USB-A to USB-C cable | 1 | <£2.00 |

**Total approximate cost: ~£32–35**

### Wiring

| BME280 Pin | ESP32-C3 Pin |
|---|---|
| VIN | 3.3V |
| GND | GND |
| SDA | GPIO4 |
| SCL | GPIO5 |

| Voltage Divider | ESP32-C3 Pin |
|---|---|
| Output (junction of R1 and R2) | GPIO2 (ADC) |
| R1 (100 kΩ) top end | PV panel positive terminal |
| R2 (20 kΩ) bottom end | GND |

> ⚠️ **Important:** Make sure you order the BME280 and not the BMP280. The BMP280 looks identical but does not have humidity sensing and may have a different pinout. Confirm your module has an SDA pin before ordering.

---

## Installation Instructions

Follow these steps from scratch to get the project running.

### Step 1 — Install Arduino IDE

1. Go to [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)
2. Download the latest version of Arduino IDE for your operating system (Windows, Mac, or Linux)
3. Run the installer and follow the on-screen instructions
4. Open Arduino IDE once installation is complete

### Step 2 — Add ESP32-C3 Board Support

The ESP32-C3 is not included in Arduino IDE by default. You need to add it manually:

1. Open Arduino IDE
2. Go to **File → Preferences**
3. In the **Additional Board Manager URLs** field, paste the following URL:
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```
4. Click **OK**
5. Go to **Tools → Board → Boards Manager**
6. Search for **esp32**
7. Install **esp32 by Espressif Systems** (this may take a few minutes)
8. Once installed, go to **Tools → Board → ESP32 Arduino → ESP32C3 Dev Module**

### Step 3 — Install the Adafruit BME280 Library

1. In Arduino IDE, go to **Sketch → Include Library → Manage Libraries**
2. Search for **Adafruit BME280**
3. Install **Adafruit BME280 Library by Adafruit**
4. When prompted, also install all dependencies (click **Install All**)

### Step 4 — Download This Project

**Option A — Download as ZIP:**
1. Click the green **Code** button at the top of this page
2. Select **Download ZIP**
3. Extract the ZIP file to a folder on your computer

**Option B — Clone with Git:**
```bash
git clone https://github.com/ramengirl1234/low-cost-pv-monitor.git
```

### Step 5 — Connect the ESP32-C3

1. Connect your ESP32-C3 to your PC using a USB-A to USB-C cable
2. In Arduino IDE, go to **Tools → Port** and select the COM port that appeared when you plugged in the board (e.g. COM3 on Windows, /dev/ttyUSB0 on Linux)
3. If no port appears, you may need to install the USB driver for your board — check your board manufacturer's website

---

## How to Run

### Upload the Code

1. Open Arduino IDE
2. Go to **File → Open** and navigate to the folder where you downloaded this project
3. Open the file **pv_monitor.ino**
4. Click the **Upload** button (right arrow icon) to compile and upload the code to the ESP32-C3
5. Wait for the message **"Done uploading"** at the bottom of the screen

### View the Data

1. Once uploaded, go to **Tools → Serial Monitor**
2. Set the baud rate to **115200** in the bottom right of the serial monitor window
3. You should see the message **"System ready"** followed by a new line of data every 30 seconds

### Output Format

Data is printed in the following CSV format:

```
panelVoltage,temperature,humidity,pressure
3.81,25.07,30.11,1018.12
3.85,25.05,30.28,1018.13
...
```

### Logging Data to a File

To save your readings:

1. Copy and paste the output from the serial monitor into a plain text file and save it as **data.csv**
2. Open the file in Microsoft Excel or Google Sheets
3. If the data appears in one column, use **Data → Text to Columns** and select **Comma** as the delimiter

### Demo

The following example shows expected output under outdoor conditions:

```
System ready
3.53,25.34,29.76,1018.13
3.57,25.22,30.46,1018.09
3.61,25.10,29.10,1018.17
3.65,25.02,30.17,1018.24
...
```

Voltage should increase gradually in improving sunlight conditions. Temperature, humidity and pressure should remain relatively stable over short monitoring periods.

---

## Technical Details

### Voltage Divider

The PV panel voltage is scaled down to within the ESP32-C3 ADC input range (0–3.3 V) using a resistive voltage divider formed by R1 = 100 kΩ and R2 = 20 kΩ:

```
V_out = V_in × R2 / (R1 + R2)
V_out = V_in × 20,000 / 120,000
V_out = V_in × 0.1667
```

The firmware reverses this scaling to recover the panel voltage:

```
panelVoltage = adcVoltage × 6.0
```

### ADC Averaging

To reduce noise, the firmware takes 50 ADC readings in quick succession and averages them before converting to voltage:

```cpp
float sum = 0;
for (int i = 0; i < 50; i++) {
    sum += analogRead(ADC_PIN);
    delay(2);
}
float raw = sum / 50.0;
float adcVoltage = (raw / 4095.0) * 3.3;
float panelVoltage = adcVoltage * 6.0;
```

### BME280 I2C Address

This project uses the BME280 at I2C address **0x76**. Some modules use **0x77** instead. If the serial monitor displays **"BME NOT FOUND"**, try changing the address in the code:

```cpp
if (!bme.begin(0x76)) {  // change to 0x77 if not found
```

---

## Known Issues and Future Improvements

### Known Issues

- **BME280 compatibility** — ensure you order the BME280 and not the BMP280. The BMP280 is pressure-only and does not support humidity. Additionally, some BME280 modules lack an SDA pin and are incompatible with I2C communication — verify the pinout before purchasing.
- **Resistor tolerance** — standard 5% tolerance resistors introduce a worst-case voltage measurement uncertainty of ±0.31 V. For improved accuracy, use 1% precision resistors.
- **No load during testing** — the system measures open-circuit voltage only. In real deployment the panel would supply current to a load, reducing the terminal voltage below the open-circuit value.
- **Manual data logging** — data must be manually copied from the serial monitor. There is no automated file logging in the current implementation.

### Future Improvements

- **Current sensing** — add an INA219 current sensor to enable direct measurement of panel current and calculation of instantaneous power output (P = V × I)
- **IoT and wireless logging** — utilise the ESP32-C3's built-in Wi-Fi to transmit data to a cloud platform such as ThingSpeak or a custom dashboard, enabling remote monitoring without a USB connection
- **Precision resistors** — replace 5% tolerance resistors with 1% precision components to reduce voltage measurement uncertainty from ±0.31 V to approximately ±0.06 V
- **Extended testing** — conduct measurements across a full diurnal cycle and multiple days to characterise system performance across varying irradiance and weather conditions
- **Solar tracking** — integrate a light-following mechanism using the panel voltage as a feedback signal to drive a motor controller and optimise panel orientation in real time
- **Display output** — add a small OLED or LCD display to show live readings without requiring a PC connection

---

## License

This project is open source and free to use, modify, and distribute for educational and non-commercial purposes.

---

*Developed as part of a BEng Mechatronic Engineering final year project.*
