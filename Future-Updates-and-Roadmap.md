## Future Updates & Roadmap

This page outlines the strategic development plan, integration milestones, and future technical vision for the HS-1 Kinematic Suit hardware, firmware, and telemetry ecosystem.
 Teleoperation & Robotic Control VisionThe ultimate goal of the HS-1 Kinematic Suit is to serve as an intuitive human-machine teleoperation interface (HMI). By capturing precise full-body joint orientation in real time at $\ge 100\text{ Hz}$, HS-1 will allow an operator to remotely control an external robotic exoskeleton or humanoid robotic platform with zero control lag.


```
+-----------------------+      Sensor Data      +------------------------+      Control Signal     +-------------------------+
|   HS-1 Kinematic      |  -------------------> |  Master Processing Hub |  -------------------->  |   DeadGrip X-01         |
|   Motion Tracking     |   (Quaternions / UDP) |  & Teleoperation Unit  |   (Servo/Actuator Commands) | Robotic Platform / Arm  |
|   Wearable Suit       |                       |                        |                         |                         |
+-----------------------+                       +------------------------+                         +-------------------------+
```


## Prototype & Concept Visualizations
Below are conceptual renders representing the physical implementation of the HS-1 wearable suit and the controlled robotic avatar unit.

1. HS-1 Wearable Motion Tracking Suit Concept
Note: Generated concept visualization representing the 13-node HS-1 wearable sensor suit layout with distributed microcontrollers and wiring harness.

2. Teleoperated Robotic Platform Concept (DeadGrip X-01)
Note: Generated concept visualization representing the external DeadGrip X-01 robotic prototype controlled via live motion telemetry.

## Short-Term Roadmap (v1.1.0 — v1.2.0)
###  1. Firmware & Communication
* Quaternion Support ($W, X, Y, Z$): Transition from Euler angles (Yaw, Pitch, Roll) to raw unit quaternions direct from the BNO055 fusion engine to completely eliminate Gimbal Lock during 360-degree rotations.
* High-Speed Baud Rate: Upgrade serial transmission speed from 115200 to 921600 bps over USB CDC to support full 13-node telemetry at $\ge 100\text{ Hz}$.
* Wireless Wi-Fi / ESP-NOW Telemetry: Implement ESP-NOW protocol between Node 1 (Shoulder) and the Master Hub for untethered wireless data transmission.

### 2. Software & Visualizer
* GLTF/GLB Native Support: Migrate from raw .OBJ files to .GLTF mesh assets with embedded skeletal rigs and joint pivot nodes.

* Motion Capture Recording (BVH Export): Add a recording module in Python to export live performance tracking directly into standard .BVH files for Blender and Maya animation pipelines.
## Long-Term Vision (v2.0.0+)
### 1. Hardware Expansion & Physical Assembly
* Full Body Suit Deployment: Scale the system from single-arm tracking to full-body motion capture utilizing all 13–14 ESP32-C3 nodes across the torso, legs, and both arms.

* Power Management PCB: Design a custom distribution PCB with built-in LiPo battery management, overcurrent protection, and active power rails for 20m cabling run.

* Flex Sensor & Haptic Feedback Integration: Add resistive flex sensors to track individual finger bending alongside vibration motors for haptic feedback in VR environments.


### 2. Full-Suit Teleoperation & Robot Control
* Complete Robotic Teleoperation Assembly: Assemble and integrate a full-body mechanical avatar / robotic unit that is directly driven and controlled by the operator wearing the full HS-1 Motion Tracking Suit.

* Full-Suit CAD Modeling in Autodesk Fusion 360: Complete a full 3D assembly model of the entire suit, including custom enclosures for all 14 nodes, ergonomic wire routing, mounts, and joint constraint definitions.

* Full Code & Telemetry Integration: Seamlessly connect the complete 13-node physical hardware telemetry stream to both the real-time 3D visualization engine and the physical actuator controllers of the robot.

* Physical Suit Assembly: Finalize physical tailoring, mount all perfboards/enclosures onto the wearable textile base, run the 20m 20 AWG wiring harness, and execute clean cable management.

* Verification, Benchmarking & Tests: Conduct multi-stage validation including IMU noise/drift tests, stress-testing cascaded UART packet loss over long cable runs, power consumption profiling, teleoperation responsiveness, and latency benchmarking.

### 3. Control Bridge Integration
* Build native C++ / C# LiveLink plugins over UDP/WebSockets for realtime avatar manipulation in Unreal Engine 5 and Unity.

* Provide official ROS 2 nodes for teleoperating robotic arms, humanoids, and exoskeletons.



---

## 📅 Milestones Overview

| Milestone | Key Objective & Hardware Breakdown | Target Phase | Status |
| :--- | :--- | :--- | :---: |
| **Phase 1** | Single-arm tracking over UART cascade + Ursina Visualizer | v1.0.0 | 🟢 Completed |
| **Phase 2** | • Quaternion stream integration ($W, X, Y, Z$)<br>• Assembly & integration of the **Main Processing Hub**<br>• Assembly & wiring of the **Second Arm** to the Main Hub<br>• BVH Animation Exporter for Blender/Maya | v1.1.0 | 🟡 In Progress |
| **Phase 3** | • Assembly & wiring of **Leg Tracking Modules** to the Main Hub<br>• Assembly & integration of the **Long-Range Wireless Data Module**<br>• Initial full-suit physical assembly (textile mounts, wire routing)<br>• Comprehensive integration testing & sensor benchmarking | v1.5.0 | ⚪ Planned |
| **Phase 4** | • Final 13-Node Full-Body Suit deployment<br>• Custom Power Distribution PCB design<br>• UE5 / Unity LiveLink Plugins | v2.0.0 | ⚪ Planned |

