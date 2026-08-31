# 🦾 HS-1 Kinematic Suit — Wiki & Base Knowledge

Welcome to the official knowledge base for the **HS-1 (Motion Tracking System)** project.

**HS-1** is a modular wearable motion tracking system designed to capture human arm kinematics and joint orientation angles in real time using IMU sensors and an ESP32-C3 microcontroller cascade, with real-time 3D visualization.

---

### 🗺 Wiki Navigation:

* 🔌 **[Hardware & Wiring Specification](Hardware-and-Wiring)** — Schematics, soldering layout, pinout matrix, and passive components.
* 💻 **[Firmware & Protocols](Firmware-and-Protocols)** — ESP32-C3 firmware architecture, cascaded UART transmission, binary structs, and JSON schema.
* 🎨 **[3D Visualizer & CAD Guidelines](3D-Visualizer-and-CAD)** — Ursina Engine setup, Fusion 360 model export, and joint pivot configurations.
* 🛠 **[Troubleshooting & Calibration](Troubleshooting-and-Calibration)** — BNO055 sensor calibration, COM port conflicts, and I2C debugging.

---

### 🚀 System Summary:
* **Tracked Nodes (Right Arm):** 3 (Hand, Forearm, Shoulder/Master).
* **Sensors:** 9-DOF IMU Adafruit BNO055 (Absolute Orientation Fusion).
* **Microcontrollers:** ESP32-C3 SuperMini (3x units in a serial UART cascade).
* **Update Frequency:** ~50 Hz (50 FPS).
* **PC Output Interface:** USB CDC Serial (JSON Stream).