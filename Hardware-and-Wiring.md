# 🔌 Hardware Architecture & Wiring Specifications

This page provides the complete Hardware Specification, Bill of Materials (BOM), full-suit connectivity topology, and exact wiring schematics for the **HS-1 Kinematic Suit**.

---

## 1. Hardware Specification

### 1.1 Bill of Materials (BOM)
* **ESP32-C3 SuperMini:** 14 pcs
* **Adafruit / GY BNO-055 (9-DOF IMU):** 13 pcs
* **Silicone Wire (20 AWG):** 20 meters
* **Pull-up Resistors:** 10 kOhm (optional / as needed)
* **Perfboards (5x7 cm):** 14 pcs
* **Auxiliary Components:** Connectors, header pins, passive decoupling capacitors

---

### 1.2 Internal Node Bus Pinout (I2C)
Each node connects its local ESP32-C3 SuperMini to a dedicated BNO-055 sensor over I2C:

| Signal | ESP32-C3 SM Pin | BNO-055 Pin | Description / Notes |
| :--- | :--- | :--- | :--- |
| **SDA** | `GPIO 3` | `SDA` | I2C Data Line |
| **SCL** | `GPIO 2` | `SCL` | I2C Clock Line |
| **3.3V** | `3V3` | `VIN` / `3.3V` | 3.3V Power Line |
| **GND** | `GND` | `GND` | Common Ground Line |
| **Mode 0** | — | `PS0` $\rightarrow$ `GND` | Hardwires I2C Mode |
| **Mode 1** | — | `PS1` $\rightarrow$ `GND` | Hardwires I2C Mode |

> **Hardware Requirement:** To enforce I2C protocol execution on the BNO-055 breakout board, ensure `PS0` and `PS1` are pulled directly to `GND`.

---

## 2. Inter-Module Cascaded UART Bus

Data flows sequentially across arm nodes via hardware UART before arriving at the Main ESP32-C3 Multiplexer controller:

| Sender Node | Receiver Node | Physical Connection Routing |
| :--- | :--- | :--- |
| **Node 3 (Hand)** | **Node 2 (Forearm)** | `GPIO 4` (Tx) $\rightarrow$ `GPIO 1` (Rx) |
| **Node 2 (Forearm)** | **Node 1 (Shoulder)** | `GPIO 4` (Tx) $\rightarrow$ `GPIO 1` (Rx) |
| **Node 1 (Shoulder)** | **Main ESP32-C3** | `GPIO 4` (Tx) $\rightarrow$ Multiplexer input on Main ESP32-C3 |

---

## 3. Full System Connection Topology & Power Distribution

The entire HS-1 system consists of 13 tracking nodes and 1 Main Processing Controller (ESP32-C3 + Multiplexer). All nodes share a common power backbone and ground reference.

```text
========================================================================================================
                                     POWER & GROUND BACKBONE
                    [ Main Power Supply / Battery Pack: 5V VBUS & Common GND ]
========================================================================================================
       |                                       |                                       |
       +---> [Node 13 (Hand)]                  +---> [Node 12 (Forearm)]               +---> [Node 1 (Shoulder)]
       |     • VCC / GND                       |     • VCC / GND                       |     • VCC / GND
       |     • ESP32-C3 + BNO-055              |     • ESP32-C3 + BNO-055              |     • ESP32-C3 + BNO-055
       |                                       |                                       |
       |  UART Cascade Line                    |  UART Cascade Line                    |  Master Output
       +--[Tx: GPIO4] --------> [Rx: GPIO1]----+--[Tx: GPIO4] --------> [Rx: GPIO1]----+--[Tx: GPIO4] ---+
                                                                                                          |
                                                                                                          v
                                                                                           +--------------------------+
                                                                                           |  Main ESP32-C3 Hub       |
                                                                                           |  (Multiplexer Controller)|
                                                                                           +--------------------------+
                                                                                                          |
                                                                                                          v [USB CDC Serial / JSON]
                                                                                                   +--------------+
                                                                                                   | Host PC / App|
                                                                                                   +--------------+

```

## 4. Node Schematics & Wiring Layout

```text
       ESP32-C3 SuperMini                          BNO-055 IMU
     +--------------------+                    +------------------+
     |                3V3 |--------------------| VIN              |
     |                GND |----+---------------| GND              |
     |             GPIO 3 |----|---------------| ATX / SDA        |
     |             GPIO 2 |----|---------------| LRX / SCL        |
     |             GPIO 4 |----|---------------| INT / I2C Signal |
     |             GPIO 0 |----|---------------| RES / BOOT       |
     +--------------------+    |               |                  |
                               +---------------| PS0 (To GND)     |
                               +---------------| PS1 (To GND)     |
                                               +------------------+



```



## 5. Hardware Notes & Assembly Rules
I2C Protocol Lock: Soldering I2C line to GND forces the sensor to operate strictly in I2C mode.

Unused Pins: Unused protocol selection lines (PS0, PS1) must be pulled to GND to prevent floating logic levels.

Cascaded Nodes: All remaining nodes on the suit follow an identical layout pattern.