# 🔌 Hardware Architecture & Wiring Specifications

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


4. Node 1 (Master / Shoulder) Wiring Diagram
Plaintext
  [ From TX (GPIO 0) Node 2 (Forearm) ] 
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