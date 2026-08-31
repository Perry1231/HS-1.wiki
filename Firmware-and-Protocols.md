### 📄 Сторінка 3: `Firmware-and-Protocols.md` (Протоколи та структура даних)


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
2. Host System Serial JSON Protocol
The Master Node outputs continuous line-delimited JSON objects over USB CDC at 115200 Baud:

JSON
{"hand":{"y":12.5,"p":-4.2,"r":0.1},"forearm":{"y":45.0,"p":10.2,"r":-1.5},"shoulder":