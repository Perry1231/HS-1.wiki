## 📄 Сторінка 5: `Troubleshooting-and-Calibration.md` (Налаштування та усунення несправностей)


# 🛠 Troubleshooting & Sensor Calibration

---

## 1. BNO055 Calibration Procedure
The BNO055 requires initial calibration to maintain accurate orientation fusion without drift:

* **Gyroscope:** Place the sensor still on a flat surface for 2–3 seconds.
* **Accelerometer:** Rotate the sensor in 6 orthogonal orientations with a 2-second pause at each position.
* **Magnetometer:** Move the sensor in a figure-eight (`8`) motion through the air.
* **Validation:** Ensure `calibGyro` and `calibSys` values reach $\ge 2$ (maximum value is `3`).

---

## 2. Common Issues & Solutions

| Issue / Error | Potential Cause | Solution |
| :--- | :--- | :--- |
| `PermissionError: Access Denied` in Python | COM port is held open by another program | Close the **Serial Monitor** in VS Code / PlatformIO |
| JSON output freezes or outputs corrupted data | Broken ground reference or loose wire | Ensure a single **shared Ground (GND)** wire links all 3 boards |
| All BNO055 angles report `0.0` | I2C communication failure | Check jumper configuration (`PS0` and `PS1` must connect to GND) |
| 3D models detach during rotation | Incorrect pivot placement in CAD | Align model origin to joint centers in Fusion 360 |