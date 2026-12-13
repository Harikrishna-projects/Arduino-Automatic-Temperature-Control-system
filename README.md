🌡️ Automatic Temperature Control System Using Arduino Nano

📌 Project Overview

The Automatic Temperature Control System is an embedded systems project developed using an Arduino Nano, DHT11 temperature sensor, cooling fan, and 16×2 LCD display.

The system continuously monitors the surrounding temperature using the DHT11 sensor and displays the measured temperature on the LCD screen.

Based on predefined temperature thresholds, the Arduino Nano automatically controls the cooling fan. When the temperature exceeds the specified limit, the fan turns ON. When the temperature decreases below the set limit, the fan turns OFF.

This project provides an affordable and automated solution for temperature monitoring and cooling control.

🎯 Objectives

- To monitor surrounding temperature using the DHT11 sensor.
- To display real-time temperature readings on a 16×2 LCD.
- To automatically control a cooling fan based on temperature.
- To reduce manual intervention in temperature regulation.
- To develop a low-cost and efficient temperature control system.

🛠️ Hardware Components

S.No| Component| Purpose
1| Arduino Nano| Main controller
2| DHT11 Sensor| Temperature measurement
3| 16×2 LCD Display| Temperature visualization
4| Cooling Fan| Cooling mechanism
5| Relay Module / Driver Circuit| Fan control
6| Breadboard| Circuit connections
7| Jumper Wires| Electrical connections
8| Power Supply| System power

Note: Adjust the component list according to the actual circuit.

⚙️ Working Principle

1. The DHT11 sensor continuously measures the surrounding temperature.
2. The sensor sends temperature data to the Arduino Nano.
3. The Arduino Nano processes the received temperature readings.
4. The measured temperature is displayed on the 16×2 LCD.
5. The Arduino compares the temperature with a predefined threshold.
6. If the temperature exceeds the set limit, the cooling fan automatically turns ON.
7. When the temperature falls below the set limit, the cooling fan turns OFF.

🔌 Block Diagram

       DHT11 SENSOR
             |
             v
       ARDUINO NANO
          /     \
         /       \
        v         v
   16×2 LCD    FAN DRIVER
   DISPLAY         |
                   v
              COOLING FAN

💻 Software Requirements

- Arduino IDE
- Arduino C/C++ Programming
- DHT Sensor Library
- LiquidCrystal Library

📂 Project Structure

Arduino-Automatic-Temperature-Control-System/
│
├── README.md
│
├── Arduino_Code/
│   └── temperature_control.ino
│
├── Circuit_Diagram/
│   └── circuit_diagram.png
│
├── Images/
│   └── project_image.jpg
│
└── Documentation/
    └── project_report.pdf

🚀 Applications

- Smart home cooling systems
- Electronic equipment cooling
- Server and computer cabinet cooling
- Greenhouse temperature monitoring
- Small-scale industrial automation
- Temperature-controlled environments

🔮 Future Enhancements

- IoT-based remote temperature monitoring.
- Mobile application integration.
- Data logging for temperature analysis.
- Adjustable temperature thresholds.
- Additional sensors for improved environmental monitoring.

👨‍💻 Author

C.Harikrishna

GitHub Profile: https://github.com/C.Harikrishna

📜 License

This project is licensed under the License.
