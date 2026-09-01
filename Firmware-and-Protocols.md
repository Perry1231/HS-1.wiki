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

```
## 2. Inter-Module Binary Structure (`ArmPackets.h`)

To eliminate string parsing overhead and minimize transmission latency across the cascaded UART bus, nodes exchange memory-aligned C++ structures:

```cpp
#ifndef ARM_PACKETS_H
#define ARM_PACKETS_H

#include <stdint.h>

#pragma pack(push, 1)

// Compact 14-byte data structure for a single IMU node
struct SensorData {
    float yaw;          // 4 bytes: Heading / Euler Yaw (0.0 to 360.0 deg)
    float pitch;        // 4 bytes: Euler Pitch (-180.0 to 180.0 deg)
    float roll;         // 4 bytes: Euler Roll (-90.0 to 90.0 deg)
    uint8_t calibSys;   // 1 byte:  System calibration status (0 to 3)
    uint8_t calibGyro;  // 1 byte:  Gyroscope calibration status (0 to 3)
};

// Cascaded data container (example arm segment)
struct ArmSegmentPacket {
    SensorData hand;      // Node 3 (Hand)
    SensorData forearm;   // Node 2 (Forearm)
    SensorData shoulder;  // Node 1 (Shoulder)
};

#pragma pack(pop)

```

## 3. Host Communication Protocol (JSON Stream)
```
The Master ESP32-C3 node converts incoming binary packets into structured JSON formatted for the Python Ursina Engine visualizer.

Serial Settings:
Interface: USB CDC Serial

Baud Rate: 115200 bps

Update Rate: ~50 Hz (20 ms interval)

JSON Schema Example:
JSON
{
  "hand": { "y": 12.5, "p": -4.2, "r": 0.1, "c_sys": 3, "c_gyro": 3 },
  "forearm": { "y": 45.0, "p": 10.2, "r": -1.5, "c_sys": 3, "c_gyro": 3 },
  "shoulder": { "y": 88.1, "p": 120.0, "r": 15.3, "c_sys": 2, "c_gyro": 3 }
}

```

## 4. PlatformIO Project Structure
```
Plaintext
firmware/
├── include/
│   └── ArmPackets.h         # Common binary packet structures
├── src/
│   ├── main.cpp             # Main node entry point & state machine
│   └── BNO055Helper.cpp     # I2C driver & calibration handler
└── platformio.ini           # PlatformIO configuration file
platformio.ini Configuration:
Ini, TOML
[env:esp32-c3-supermini]
platform = espressif32
board = esp32-c3-devkitm-1
framework = arduino
monitor_speed = 115200
build_flags = 
    -D ARDUINO_USB_MODE=1
    -D ARDUINO_USB_CDC_ON_BOOT=1
lib_deps =
    adafruit/Adafruit BNO055 @ ^1.6.1
    bblanchon/ArduinoJson @ ^6.21.3