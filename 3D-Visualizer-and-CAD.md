# 🎨 3D Visualizer & CAD Guidelines

This page documents the 3D visualization host application built with the Ursina Engine, the CAD rules used for modeling and exporting arm segment meshes in Autodesk Fusion 360, and the upcoming development roadmap.

---

## 1. 3D Visualizer Stack & Setup

The real-time motion tracking visualizer runs on Python 3 using the **Ursina Engine** framework for rapid 3D rendering and **PySerial** for parsing JSON streams from the Master ESP32-C3 node.

### System Requirements & Dependencies:
* **Python Version:** 3.10+
* **Dependencies:** `ursina`, `pyserial`

```bash
pip install ursina pyserial

