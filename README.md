#  Arduino DHT11 Temperature & Humidity Sensor Project

This project demonstrates how to interface the **DHT11 sensor** with an Arduino board to measure **temperature** and **humidity**.  
It reads sensor values and prints them to the Serial Monitor for real-time monitoring.  

Perfect for beginners in **IoT** and **sensor interfacing**.

---

## Features
- Reads **temperature (°C)** and **humidity (%)**
- Displays data in the **Serial Monitor**
- Lightweight and beginner-friendly
- Can be extended to display data on an LCD or send to the cloud

---

## Requirements
- Arduino board (e.g., Uno, Nano, Mega)
- DHT11 sensor module
- Jumper wires
- Breadboard
- Arduino IDE with **DHT library** installed

---

## Getting Started
1. Clone this repository:
   ```bash
   git clone https://github.com/Soniaify/arduino-dht11-sensor.git
2. Open the project in Arduino IDE
3. Install the DHT sensor library:
  - Go to Sketch > Include Library > Manage Libraries
  - Search for DHT sensor library by Adafruit and install
4. Connect your DHT11 sensor to the Arduino:
  - VCC → 5V
  - GND → GND
  - DATA → D2 (or whichever pin is defined in the code)
5. Upload the code to your Arduino
6. Open Serial Monitor (baud rate: 9600) to see readings

## Project Structure
├── DHT11_sensor.ino   # Main code file

## Example Output (Serial Monitor)
Temperature: 25 °C
Humidity: 60 %

## Contribution
You can fork this repo and extend the project (e.g., add LCD display, connect to ESP8266 for IoT logging).

