# Working Principle

Sensors mounted on the structure continuously feed data to an ESP32 microcontroller.
The ESP32 processes readings locally, compares them against calibrated thresholds,
and — when an anomaly is detected — sends an alert (with sensor location) to a
cloud server, which pushes it to a dashboard and notifies the admin via app,
SMS, or email.

## Smart Features Roadmap
- [ ] Live monitoring dashboard
- [ ] Crack severity estimation
- [ ] Multiple sensor nodes
- [ ] Sensor location mapping
- [ ] Historical data graphs
- [ ] AI-based anomaly detection
- [ ] SMS/WhatsApp alerts
- [ ] Email notifications
- [ ] Battery health monitoring

## Future Enhancements (industrial-grade)
- Fiber Bragg Grating (FBG) optical fiber sensors
- Acoustic Emission (AE) sensors
- Ultrasonic phased-array sensors
- LiDAR or laser displacement sensors
- High-precision MEMS accelerometers
