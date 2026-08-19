# 🌐 SHM Website (Tailwind CSS)

Single-page marketing + live-demo frontend for the **Structural Health Monitoring** project, built with **Tailwind CSS** (Play CDN — no build step required).

## ▶️ Run it

Any of these work:

```bash
# 1. just open it
open website/index.html

# 2. or serve it locally
cd website
python3 -m http.server 8000
# → http://localhost:8000

# 3. or with npx
npx serve website
```

## 🧩 What's inside

| Block | Description |
|-------|-------------|
| Hero | Project pitch + **live simulated dashboard** (5 sensor tiles, sparklines, alert feed, system panel) |
| Stats strip | Modalities, sensing duty, BOM cost, cloud options |
| Overview | Problem → solution, with the firmware threshold-gate snippet |
| Sensing layer | The 5 sensor modalities + location mapping |
| Pipeline | Sensors → ESP32 → Wi-Fi/MQTT → Cloud → Dashboard → Admin alert |
| Stack | Hardware / firmware / connectivity / cloud chips |
| Get started | 3-step onboarding + BOM cost banner |
| Roadmap | Future improvements from the README |
| CTA + footer | GitHub links |

## ⚡ Interactivity (vanilla JS, no framework)

- Sensor readings update every 2 s with realistic noise around calibrated baselines
- Canvas sparklines redraw live, with the amber dashed threshold line
- **SIMULATE ANOMALY** button pushes vibration past its threshold → tile flips to `ALERT`,
  an entry lands in the alert feed, and a toast shows the admin notification
- Sticky nav, mobile menu, and scroll-reveal animations

> All telemetry shown is simulated. When a real ESP32 node publishes readings, wire this
> page's data layer to your Firebase / ThingsBoard / Blynk endpoint to make it live.
