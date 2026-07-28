# Dashboard / Cloud Setup

Choose one of the following stacks for the alert dashboard:

## Option A: Blynk IoT
- Create a Blynk template with widgets for strain, vibration, displacement, temperature.
- Use the Blynk library in `firmware/main.ino` to push readings and trigger virtual pin events on anomalies.

## Option B: ThingsBoard
- Set up a device profile matching `NODE_ID` in the firmware.
- Use MQTT to publish telemetry (`v1/devices/me/telemetry`).
- Configure alarm rules in ThingsBoard's rule chain for threshold breaches.

## Option C: Firebase
- Use Firebase Realtime Database or Firestore to log sensor readings.
- Use Firebase Cloud Functions + Cloud Messaging (FCM) for push notifications to a mobile app.

Add your actual config/keys here (use environment variables or a
`.env` file that is git-ignored — never commit API keys).
