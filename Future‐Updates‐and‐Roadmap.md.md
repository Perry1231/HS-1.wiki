#  Future Updates & Roadmap

This page outlines the strategic development plan and upcoming technical enhancements for the **HS-1 Kinematic Suit** hardware, firmware, and host visualization software.

---

##  Short-Term Roadmap (v1.1.0 — v1.2.0)

### 1. Firmware & Communication
*  **Quaternion Support ($W, X, Y, Z$):** Transition from Euler angles (Yaw, Pitch, Roll) to raw unit quaternions direct from the BNO055 fusion engine to completely eliminate **Gimbal Lock** during 360-degree rotations.
*  **High-Speed Baud Rate:** Upgrade serial transmission speed from `115200` to `921600` bps over USB CDC to support full 13-node telemetry at $\ge 100\text{ Hz}$.
*  **Wireless Wi-Fi / ESP-NOW Telemetry:** Implement ESP-NOW protocol between Node 1 (Shoulder) and the Master Hub for untethered wireless data transmission.

### 2. Software & Visualizer
*  **GLTF/GLB Native Support:** Migrate from raw `.OBJ` files to `.GLTF` mesh assets with embedded skeletal rigs and joint pivot nodes.
*  **Motion Capture Recording (BVH Export):** Add a recording module in Python to export live performance tracking directly into standard `.BVH` files for Blender and Maya animation pipelines.

---

##  Long-Term Vision (v2.0.0+)

### 1. Hardware Hardware Expansion
*  **Full Body Suit Deployment:** Scale the system from single-arm tracking to full-body motion capture utilizing all **13–14 ESP32-C3 nodes** across the torso, legs, and both arms.
*  **Power Management PCB:** Design a custom distribution PCB with built-in LiPo battery management, overcurrent protection, and active power rails for 20m cabling run.
*  **Flex Sensor & Haptic Feedback Integration:** Add resistive flex sensors to track individual finger bending alongside vibration motors for haptic feedback in VR environments.

##  Long-Term Vision (v2.0.0+)

### 1. Hardware Expansion
*  **Full Body Suit Deployment:** Scale the system from single-arm tracking to full-body motion capture utilizing all **13–14 ESP32-C3 nodes** across the torso, legs, and both arms.
*  **Power Management PCB:** Design a custom distribution PCB with built-in LiPo battery management, overcurrent protection, and active power rails for 20m cabling run.
*  **Flex Sensor & Haptic Feedback Integration:** Add resistive flex sensors to track individual finger bending alongside vibration motors for haptic feedback in VR environments.

### 2. CAD, Visualizer, Code & Physical Integration
*  **Full-Suit CAD Modeling in Autodesk Fusion 360:** Complete a full 3D assembly model of the entire suit, including custom enclosures for all 14 nodes, ergonomic wire routing, mounts, and joint constraint definitions.
*  **Full Code & Visualizer Integration:** Seamlessly connect the complete 13-node physical hardware telemetry stream to the real-time 3D visualization engine (supporting full-body mesh deformation and bone chain synchronization).
*  **Physical Suit Assembly:** Finalize physical tailoring, mount all perfboards/enclosures onto the wearable textile base, run the 20m 20 AWG wiring harness, and execute clean cable management.
*  **Verification, Benchmarking & Testing:** Conduct multi-stage validation including IMU noise/drift tests, stress-testing cascaded UART packet loss over long cable runs, power consumption profiling, and full-body movement range testing.

### 3. Game Engine Integration
*  **ROS 2 (Robot Operating System) Bridge:** Provide official ROS 2 nodes for teleoperating robotic arms and humanoid exoskeletons.

---

##  Milestones Overview

## 📅 Milestones Overview

| Milestone | Key Objective & Hardware Breakdown | Target Phase | Status |
| :--- | :--- | :--- | :---: |
| **Phase 1** | Single-arm tracking over UART cascade + basic Ursina Visualizer | v1.0.0 | 🟢 Completed |
| **Phase 2** | • Quaternion stream integration ($W, X, Y, Z$)<br>• Assembly & integration of the **Main Processing Hub**<br>• Assembly & wiring of the **Second Arm** to the Main Hub<br>• BVH Animation Exporter for Blender/Maya | v1.1.0 | 🟡 In Progress |
| **Phase 3** | • Assembly & wiring of **Leg Tracking Modules** to the Main Hub<br>• Assembly & integration of the **Long-Range Wireless Data Module** (ESP-NOW / Wi-Fi)<br>• Initial full-suit physical assembly (suit layout, cable runs & textile mounts)<br>• Comprehensive system testing & sensor calibration benchmarking | v1.5.0 | ⚪ Planned |
| **Phase 4** | • Final 13-Node Full-Body Suit deployment<br>• Custom Power Distribution PCB design<br>• UE5 / Unity LiveLink Plugins | v2.0.0 | ⚪ Planned |

