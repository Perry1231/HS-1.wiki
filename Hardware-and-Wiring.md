Markdown# 🔌 Hardware Architecture & Wiring Specifications

This page details the physical wiring, bill of materials (BOM), and inter-module connection schematics for **HS-1**.

---

## 1. Bill of Materials (BOM)
* **ESP32-C3 SuperMini** — 3 pcs.
* **Adafruit BNO055 / GY-BNO055 IMU Sensor** — 3 pcs.
* **Decoupling Capacitors:** `0.1 uF (100 nF)` Ceramic Capacitors (1 per BNO055 node on VCC/GND).
* **I2C Pull-up Resistors:** `10 kOhm` (optional if missing on the IMU board).
* **Connecting Wires:** 28–30 AWG flexible silicone stranded wire for moving joints.

---

## 2. Internal Node Bus (I2C)
The interface between the ESP32-C3 and BNO055 is identical across all three nodes:

| ESP32-C3 Pin | BNO055 Pin | Function / Description |
| :--- | :--- | :--- |
| `GPIO 3` | `SDA` | I2C Data Line |
| `GPIO 2` | `SCL` | I2C Clock Line (100 kHz) |
| `3V3` | `VIN` | 3.3V Power Line |
| `GND` | `GND` | Common Ground Line |
| `GND` | `PS0`, `PS1` | Hardware I2C Mode Selection |

---

## 3. Cascaded UART Bus Architecture

```text
+-------------------+           +-------------------+           +-------------------+
|   NODE 3 (HAND)   |           |  NODE 2 (FOREARM) |           |  NODE 1 (SHOULDER)|
|   ESP32-C3        |           |   ESP32-C3        |           |   ESP32-C3 MASTER |
|                   |  UART3-2  |                   |  UART2-1  |                   |
|  [TX0] (GPIO0) ---+---------->| [RX1] (GPIO1)     |           |                   |
|                   |           | [TX0] (GPIO0) ----+---------->| [RX1] (GPIO1)     |
|                   |           |                   |           | [USB CDC] --------+---> [ PC / JSON ]
+-------------------+           +-------------------+           +-------------------+
4. Node 1 (Master / Shoulder) Wiring DiagramPlaintext  [ From TX (GPIO 0) Node 2 (Forearm) ] 
                   |
                   v
       ESP32-C3 SuperMini  [GPIO 1 (RX)]     BNO055 Sensor Board
     +--------------------+                 +--------------------+
     |                3V3 |-----------------| VIN                |
     |                GND |----+------------| GND                |
     |                    |    |            | PS0 --------------+|
     |     (SDA)   GPIO 3 |----+------------| PS1 --------------+| (To GND on board)
     |     (SCL)   GPIO 2 |---|-------------| SDA                |
     |                    |   |             | SCL                |
     |            [USB-C] |---|-------------|--------------------+
     +--------------------+   |
               |              +------------- [100nF Cap] (between VIN and GND)
               v
        [ USB-C Cable ] --------> [ PC / Host (JSON Stream @ 50Hz) ]

---

### 📄 Сторінка 3: `Firmware-and-Protocols.md` (Протоколи та структура даних)

```markdown
# 💻 Firmware Architecture & Communication Protocols

To maximize packet transmission throughput, the system uses a **binary packet cascade** between microcontrollers and converts the aggregated data to **JSON** at the Master node for PC reception.

---

## 1. Inter-Module Binary Packet (`ArmPackets.h`)
Binary structs with 1-byte packing alignment avoid string parsing overhead between ESP32 nodes:

```cpp
#ifndef ARM_PACKETS_H
#define ARM_PACKETS_H

#include <stdint.h>

#pragma pack(push, 1)

struct SensorData {
    float yaw;          // 4 bytes (0.0 .. 360.0 deg)
    float pitch;        // 4 bytes (-180.0 .. 180.0 deg)
    float roll;         // 4 bytes (-90.0 .. 90.0 deg)
    uint8_t calibSys;   // Calibration status (0..3)
    uint8_t calibGyro;  // Calibration status (0..3)
};

struct FullArmPacket {
    SensorData hand;      // Node 3 Data
    SensorData forearm;   // Node 2 Data
    SensorData shoulder;  // Node 1 Data
};

#pragma pack(pop)

#endif
2. Host System Serial JSON ProtocolThe Master Node outputs continuous line-delimited JSON objects over USB CDC at 115200 Baud:JSON{"hand":{"y":12.5,"p":-4.2,"r":0.1},"forearm":{"y":45.0,"p":10.2,"r":-1.5},"shoulder":{"y":88.1,"p":120.0,"r":15.3}}

---

### 📄 Сторінка 4: `3D-Visualizer-and-CAD.md` (Візуалізатор та Fusion 360)

```markdown
# 🎨 3D Visualization Engine & CAD Guidelines

---

## 1. Kinematic Parenting Hierarchy
The Python visualizer (`Ursina Engine`) constructs the arm using parent-child transforms:

```text
shoulder (Parent: World / Grid)
   └── forearm (Parent: shoulder, Offset: Elbow Pivot)
          └── hand (Parent: forearm, Offset: Wrist Pivot)
2. CAD Export Rules (Autodesk Fusion 360)Components: Export each arm segment as an isolated mesh file (shoulder.obj, forearm.obj, hand.obj).Pivot Origin Locations:shoulder.obj — Origin $(0,0,0)$ must be placed at the center of the shoulder sphere joint.forearm.obj — Origin $(0,0,0)$ must be placed at the elbow hinge axis.hand.obj — Origin $(0,0,0)$ must be placed at the wrist rotational axis.Axis Orientation:$+Y$ — Downward along the bone axis.$+Z$ — Forward.$+X$ — Rightward.
---

### 📄 Сторінка 5: `Troubleshooting-and-Calibration.md` (Налаштування та усунення несправностей)

```markdown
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
| 3D models detach during rotation | Incorrect pivot placement in CAD | Align model origin to joint centers in Fusion 