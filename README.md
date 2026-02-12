# RFID Top-Up Dashboard

A real-time RFID card top-up system using **ESP8266**, **MFRC522**, **MQTT**, **Node.js**, and a sleek web dashboard.  

This project allows scanning RFID cards, sending top-up amounts via MQTT, and displaying live balance updates in a modern web interface.

---

## **Features**

- Scan RFID cards using **ESP8266 + MFRC522**.
- Real-time communication with a **Node.js + MQTT backend**.
- Live balance updates displayed on a **modern web dashboard**.
- Top-up RFID cards from the dashboard.
- Debug messages for development and troubleshooting.

---
LIVE LINK:
http://157.173.101.159:9267/index.html

## **Hardware Requirements**

- ESP8266 (NodeMCU or similar)
- MFRC522 RFID module
- USB cable for programming
- Wi-Fi network

### **ESP8266 pin connections**

| RFID Pin | ESP8266 Pin |
|-----------|------------|
| SDA (SS) | D2 / GPIO4 |
| RST       | D1 / GPIO5 |
| SCK       | D5 / GPIO14 |
| MOSI      | D7 / GPIO13 |
| MISO      | D6 / GPIO12 |
| 3.3V      | 3.3V       |
| GND       | GND        |

---

## **Software Requirements**

- Node.js (v16+ recommended)
- npm or yarn
- MQTT broker (e.g., Mosquitto or public broker)

---

## **Installation**

1. Clone the repository:

```bash
git clone https://github.com/yourusername/rfid-dashboard.git
cd rfid-dashboard
Install Node.js dependencies:

npm install
Run the Node.js server:

node server.js
Open the web dashboard:

http://localhost:3000
Usage
Enter Card UID and Amount to top up a card.

ESP8266 receives top-up commands via MQTT.

Live balance updates appear automatically on the dashboard.

File Structure
rfid-dashboard/
│
├─ public/
│   └─ index.html   # Dashboard frontend
│
├─ server.js        # Node.js + MQTT + WebSocket backend
├─ package.json
├─ package-lock.json
└─ README.md
Debugging
ESP8266 prints debug messages over Serial for WiFi, MQTT, and RFID events.

The frontend console shows WebSocket messages and top-up actions.

Ensure MQTT broker is running and accessible.

License
MIT License


---
