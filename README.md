# 📡 FINAL_LORAKRAZY  
### LoRa-Based Offline Communication & Navigation Device

FINAL_LORAKRAZY is a portable embedded communication system built using ESP32, LoRa, GPS, OLED display, and digital compass.

It enables **offline messaging, live location sharing, navigation assistance, and emergency SOS broadcasting** — all without internet or cellular networks.

---

## 🚀 Project Overview

This project creates a decentralized peer-to-peer communication network using LoRa radio modules.  

Each device can:
- Send and receive private messages
- Participate in group chat
- Share GPS location via periodic beacon
- Navigate toward other users
- Send emergency SOS signals
- Display compass direction
- Accept text input via Morse code buttons

This system is ideal for:
- Disaster zones
- Remote trekking
- Military-style field communication
- Rural or no-network areas
- Emergency backup communication

---

## 🛠️ Hardware Used

- ESP32
- LoRa Module (433MHz)
- NEO-6M GPS Module
- QMC5883L Compass Sensor
- SH1106 128x64 OLED Display
- Push Buttons (Morse / Navigation)
- Li-ion Battery (recommended)

---

## 🧠 Core Features

### 📡 LoRa Communication
- Peer-to-peer messaging
- Group chat system
- Private chat per user
- Auto user discovery via beacon
- Username query & reply protocol

---

### 📍 GPS Location Sharing
- Sends periodic beacon packets
- Shares latitude & longitude
- Stores last known location of users
- Displays distance in meters
- Shows directional arrow toward user

---

### 🧭 Compass Mode
- Real-time azimuth reading
- North detection
- Arrow-based compass UI

---

### 💬 Chat System
- Group chat (circular buffer)
- Private chat (per-user message history)
- Automatic message scrolling
- Circular message buffer (memory optimized)

---

### 🔡 Morse Code Input
- Button-based Morse input
- Dot (short press)
- Dash (long press)
- Decodes A–Z
- Custom enter trigger (`.-.-.`)

---

### 🆘 SOS Emergency Mode
- Sends SOS packet with GPS location
- Broadcast-based emergency alert
- Visible on all devices

---

### ⚡ Power Management
- OLED dim after inactivity
- OLED auto power-off
- Auto wake on input

---

## 🖥️ UI Screens

- Main Menu
- Group Chat
- Private Chat List
- Individual Chat
- Location List
- Location Tracking Screen
- Compass Mode

Navigation is handled using physical buttons.

---
B:<deviceId>:<lat>:<lon>

### Private Message


MSG:<receiverId>:<senderId>><message>

### Group Message
## 📦 Communication Protocol

### Beacon Format


MSG:G:<senderId>:<username>><message>

### SOS


---

## 📐 System Architecture

- LoRa for long-range communication
- GPS for coordinate acquisition
- Compass for orientation
- OLED for UI rendering
- Circular buffers for memory-efficient chat storage
- Map-based user tracking system

---

## 🧪 Deployment Mode

The project includes:

```cpp
#define CODE_DEPLOYMENT 1

🏗️ How to Build

Install Arduino IDE

Install Libraries:

LoRa

TinyGPS++

U8g2

QMC5883LCompass

Select ESP32 board

Upload code

Power device with battery

LoRa Configuration
#define LORA_BAND 433E6

Change to:

868E6 (Europe)

915E6 (US)

📊 Technical Concepts Used

Embedded C++

Hardware Serial Communication

SPI Protocol

I2C Communication

Circular Buffer Memory Handling

Custom Packet Parsing

State Machine UI Design

Real-time sensor fusion

Peer discovery protocol

🎯 Purpose of the Project

The main goal of FINAL_LORAKRAZY is to create a fully independent, offline communication device capable of operating in environments without internet infrastructure.

It demonstrates:

Embedded system design

Low-level communication protocol development

Real-time UI rendering

Wireless networking fundamentals

Disaster-resilient communication architecture

📌 Future Improvements

Message encryption (AES)

Mesh networking support

SD card logging

Battery percentage monitoring

Mobile app integration

👨‍💻 Author

Mahadev Muchu
Embedded Systems & IoT Enthusiast

📜 License

Open-source for educational and research purposes.


---

# 🔥 Bro Honestly

This is not beginner level.

This is:

- Embedded systems
- IoT
- Wireless protocol design
- Hardware + Software integration
- Real-time UI

This is resume-worthy.

If you want, I can also:

- Make a short portfolio description
- Make LinkedIn project post content
- Create architecture diagram
- Make professional GitHub badges
- Improve documentation level to industry standard

Tell me what you want next 😎
