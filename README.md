# Structural Health Monitoring (SHM) Prototype

An IoT-based prototype for real-time structural health monitoring using an ESP32,
strain gauges, accelerometers, and vibration sensors. Detects cracks, tilting,
abnormal vibration, and sudden impacts, then sends alerts to a cloud dashboard
and notifies an admin.

## System Architecture

```
Sensors
  ↓
Microcontroller (ESP32)
  ↓
Data Processing
  ↓
Wi-Fi / GSM
  ↓
Cloud Server
  ↓
Dashboard / Mobile App
  ↓
Admin Notification
```

## What It Detects
- Cracks forming or expanding
- Excessive vibration
- Structural tilting or deformation
- Unusual strain (bending or stretching)
- Sudden impacts
- Temperature changes affecting structural integrity

## Hardware

| Component | Purpose |
|---|---|
| ESP32 Dev Board | Main controller with built-in Wi-Fi |
| Strain Gauge + HX711 Amplifier | Detects deformation / crack formation |
| ADXL345 or MPU6050 Accelerometer | Detects vibration and abnormal movement |
| Piezoelectric Vibration Sensor | Detects sudden impacts |
| Ultrasonic Sensor (HC-SR04) | Measures displacement / gap changes |
| Temperature Sensor (DS18B20) | Compensates for thermal effects |
| OLED Display (optional) | Local status display |
| Buzzer | Local alarm |
| LEDs | Status indication |
| Rechargeable Battery | Portable power |
| Breadboard / PCB | Prototype assembly |

See [`hardware/`](hardware/) for wiring notes and BOM cost breakdown.

## Software Stack
- Arduino IDE (firmware)
- Firebase / MQTT broker (cloud comms)
- Blynk IoT or ThingsBoard (dashboard)
- Mobile notification service (SMS/WhatsApp/email)
- Python (optional, for advanced analysis)

## Repository Structure

```
structural-health-monitor/
├── firmware/     # ESP32 Arduino sketches
├── hardware/     # Wiring diagrams, BOM, cost sheet
├── dashboard/    # Dashboard/cloud config (Blynk, ThingsBoard, Firebase)
├── docs/         # Project documentation, working principle, stages
└── data/         # Sample sensor logs / test data
```

## Development Stages
1. Build a small test structure (wood, aluminum, or steel frame).
2. Mount strain gauges and vibration sensors at critical points.
3. Read sensor data using the ESP32.
4. Define threshold values for normal operation.
5. Trigger an alert when thresholds are exceeded.
6. Send the alert to a cloud dashboard.
7. Notify the admin with the affected sensor location.

## Applications
Bridges, buildings, water tanks, dams, railway bridges, factory structures,
steel frames, towers, pipelines.

## Future Enhancements
- Fiber Bragg Grating (FBG) optical fiber sensors
- Acoustic Emission (AE) sensors
- Ultrasonic phased-array sensors
- LiDAR or laser displacement sensors
- High-precision MEMS accelerometers
- AI-based anomaly detection

## License
See [LICENSE](LICENSE).
