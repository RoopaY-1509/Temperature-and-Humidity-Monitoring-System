Temperature and Humidity Monitoring System

Project Overview

An Arduino-based monitoring system that measures temperature and humidity using a DHT11 sensor. It uses two LEDs to indicate normal and high-temperature conditions.

Components Used

- Arduino Uno R3
- DHT11 Temperature and Humidity Sensor
- Red LED
- Green LED
- 2 Resistors
- Breadboard
- Jumper Wires

Pin Connections

Component| Arduino Pin
DHT11 Data| D2
Green LED| D8
Red LED| D7
DHT11 VCC| 5V
DHT11 GND| GND

Working Principle

- The DHT11 sensor measures temperature and humidity.
- The readings are displayed in the Serial Monitor.
- Green LED turns ON when temperature is below 25°C.
- Red LED turns ON when temperature is 25°C or above.

Software Used

- Arduino IDE
- Embedded C/C++

Temperature Threshold

25°C (demonstration value; can be changed in the code).

Future Improvements

- LCD display integration
- Audible alert system

Author

RoopaY-1509


## Project Gallery

### 1. Complete Circuit Setup
![Circuit Setup](<./circuit setup.jpg.jpeg>)

### 2. Arduino Connections
![Arduino Connections](<./Aurdino connections.jpg.jpeg>)

### 3. High-Temperature Alert
![Red LED Alert](<./high temperature alert.jpg.jpeg>)

### 4. Normal-Temperature Indication
![Green LED Indication](<./normal temperature.jpg.jpeg>)

### 5. Serial Monitor Output
![Serial Monitor](<./serial monitor.jpg.jpeg>)
