# 🛡️ Structural Health Monitoring (SHM)

> **IoT-Based Real-Time Structural Defect Detection & Alert System**

---

## 📌 Project Overview

**Structural Health Monitoring (SHM)** is an IoT-based prototype that continuously monitors structures such as bridges, buildings, and towers for early signs of damage. Using an ESP32 microcontroller connected to strain, vibration, impact, displacement, and temperature sensors, the system detects abnormal readings in real time and instantly alerts an admin — with the exact sensor location — through a cloud dashboard and notifications.

Rather than relying on manual inspection or delayed reporting, SHM emphasizes **continuous sensing, threshold-based anomaly detection, cloud connectivity, and instant remote alerts**.

---

## 🎯 Problem Statement

Structural defects like cracks, tilting, or excessive vibration often go unnoticed until visible damage occurs, by which point repair costs and safety risks are far higher.

SHM solves this by placing low-cost sensors directly on the structure, continuously comparing readings against safe thresholds, and immediately notifying the admin the moment something abnormal is detected — before it becomes a visible failure.

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|------------|
| Microcontroller | ESP32 (Wi-Fi enabled) |
| Sensing | Strain Gauge + HX711, ADXL345/MPU6050, Piezoelectric, HC-SR04, DS18B20 |
| Firmware | Arduino / C++ |
| Connectivity | Wi-Fi / MQTT / HTTP |
| Cloud & Dashboard | Firebase / ThingsBoard / Blynk IoT |
| Alerts | Mobile App / SMS / Email |

---

## 🎨 System Highlights

- Real-Time Sensor Monitoring
- Threshold-Based Anomaly Detection
- Cloud-Connected Alerts
- Sensor Location Mapping
- Local Alarm (Buzzer + LED)
- Multi-Node Support
- Historical Data Logging

---

## 📷 Dashboard Preview

Replace this section with your screenshots or GIFs.

---

## 🚀 Key Features

### Sensing Layer
- Strain / Deformation Detection
- Vibration & Tilt Detection
- Sudden Impact Detection
- Displacement Measurement
- Temperature Compensation

### Processing & Alerts
- On-Device Threshold Checks
- Local Buzzer/LED Alarm
- Cloud Alert Dispatch
- Sensor Location Reporting

### Dashboard
- Live Monitoring View
- Historical Data Graphs
- Multiple Sensor Nodes
- Admin Notifications (App/SMS/Email)

---

## 🧠 What This Project Demonstrates

- Embedded Systems & Sensor Integration
- Real-Time Data Processing on ESP32
- IoT Cloud Connectivity (MQTT/HTTP)
- Threshold-Based Anomaly Detection
- Dashboard & Alert System Design
- End-to-End Hardware-to-Cloud Pipeline

---

## 📁 Project Structure

```text
structural-health-monitor/
│
├── firmware/
│   └── main.ino
├── hardware/
│   └── BOM.md
├── docs/
│   └── working-principle.md
├── dashboard/
│   └── README.md
├── data/
├── README.md
└── LICENSE
```

---

## 🏗️ Workflow

```mermaid
flowchart LR
A[Sensors] --> B[ESP32 Microcontroller]
B --> C[Data Processing]
C --> D[Wi-Fi / GSM]
D --> E[Cloud Server]
E --> F[Dashboard / Mobile App]
F --> G[Admin Notification]
```

---

## 📄 Modules Included

- Sensing Layer (Strain, Vibration, Impact, Displacement, Temperature)
- Firmware (ESP32)
- Dashboard & Cloud Integration
- Documentation

---

## ▶️ Run Locally

```bash
git clone https://github.com/<your-username>/Structural-Health-Monitoring.git
cd Structural-Health-Monitoring/firmware
```

Open `main.ino` in the Arduino IDE, install the required libraries (HX711, ADXL345/MPU6050, OneWire/DallasTemperature), select your ESP32 board, and upload.

---

## ⭐ Why SHM?

SHM combines low-cost embedded hardware with cloud connectivity to create an affordable, practical prototype that demonstrates real-time structural defect detection — a foundation that scales from a college project to industrial-grade monitoring with sensors like FBG or acoustic emission arrays.

---

## 🔮 Future Improvements

- AI-Based Anomaly Detection
- Crack Severity Estimation
- Multi-Node Sensor Mapping
- SMS/WhatsApp Alerts
- Battery Health Monitoring
- Industrial-Grade Sensor Upgrades (FBG, Acoustic Emission, LiDAR)

---

## 👨‍💻 Author

**[Your Name]**
GitHub: [your-github-link]
