### 📄 Сторінка 4: `3D-Visualizer-and-CAD.md` (Візуалізатор та Fusion 360)


# 🎨 3D Visualization Engine & CAD Guidelines

---

## 1. Kinematic Parenting Hierarchy
The Python visualizer (`Ursina Engine`) constructs the arm using parent-child transforms:

```text
shoulder (Parent: World / Grid)
   └── forearm (Parent: shoulder, Offset: Elbow Pivot)
          └── hand (Parent: forearm, Offset: Wrist Pivot)
2. CAD Export Rules (Autodesk Fusion 360)Components: Export each arm segment as an isolated mesh file (shoulder.obj, forearm.obj, hand.obj).Pivot Origin Locations:shoulder.obj — Origin $(0,0,0)$ must be placed at the center of the shoulder sphere joint.forearm.obj — Origin $(0,0,0)$ must be placed at the elbow hinge axis.hand.obj — Origin $(0,0,0)$ must be placed at the wrist rotational axis.Axis Orientation:$+Y$ — Downward along the bone axis.$+Z$ — Forward.$+X$ — Rightward.