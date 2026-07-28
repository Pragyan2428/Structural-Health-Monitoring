# Bill of Materials & Estimated Cost (Prototype)

| Item | Approx. Cost (₹) |
|---|---|
| ESP32 | 500–700 |
| Strain Gauge + HX711 | 300–600 |
| ADXL345 | 250–400 |
| Piezo Sensor | 100–250 |
| Ultrasonic Sensor (HC-SR04) | 100–150 |
| Temperature Sensor (DS18B20) | 100–200 |
| OLED Display | 250–400 |
| Battery & Charger | 500–800 |
| Miscellaneous (wires, breadboard/PCB, resistors) | 500–800 |
| **Total** | **₹2,600–₹4,300** |

## Wiring Notes (fill in as you build)
- HX711 DOUT/SCK → ESP32 GPIO4 / GPIO5
- Piezo sensor (analog) → ESP32 GPIO34
- HC-SR04 TRIG/ECHO → ESP32 GPIO12 / GPIO13
- Buzzer → ESP32 GPIO25
- Status LED → ESP32 GPIO26
- DS18B20 → OneWire bus, needs 4.7kΩ pull-up resistor
- Accelerometer (I2C) → SDA/SCL pins

Add a wiring diagram image here once finalized (e.g. `wiring-diagram.png`).
