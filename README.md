# Zeus Dual Arm

![real setup](./media/real_setup.jpg)

Description of **Zeus**, the dual-arm manipulator of the [RPM Lab](https://rpm-lab.github.io/) at the University
of Minnesota, as it is set up in December 2026: a Vention frame and table, and two Universal Robots UR5e arms,
**Thunder** and **Lightning**, each with a Robotiq 2F-85 gripper.

![model](./media/model.png)

## Contents

| Path | What |
| --- | --- |
| `urdf/zeus_dual_arm.urdf` | The whole cell as one URDF: frame, table, both arms, both grippers. Generated from the xacro below. |
| `urdf/zeus_dual_arm.urdf.xacro` | Source of the URDF. |
| `urdf/vention_frame.xacro` | The Vention frame and table as 33 boxes, used by the xacro above. |
| `calibration/thunder_kinematics.yaml`, `calibration/lightning_kinematics.yaml` | Factory kinematics calibration of each arm, the same files as in [spark-data-collection](https://github.com/RPM-lab-UMN/spark-data-collection) (`Hardware/robot_calibration/ur5e/`). |
| `legacy/2023/` | The description of the 2023 setup. It does not match the current cell. |

## The cell

All poses are in the **lab world**, the root link `world` of the URDF: metres, z up, origin on the floor. Seen
from the operator's side of the table, x points right (towards Thunder) and y points away from the operator
(towards the pillars).

**Arms.** Both arms are mounted sideways on the outer faces of the two pillars, mirrored, with the base cable
pointing down. Pose of each arm's `base_link`:

| Arm | Position (m) | Quaternion (w, x, y, z) | Roll, pitch, yaw (rad) |
| --- | --- | --- | --- |
| Thunder | `[0.17766, 0.377695, 1.466]` | `[0.5, 0.5, 0.5, 0.5]` | `[π/2, 0, π/2]` |
| Lightning | `[-0.36234, 0.377695, 1.466]` | `[0.5, 0.5, -0.5, -0.5]` | `[π/2, 0, -π/2]` |

The arm bases are 0.540 m apart. Each arm uses its own factory calibration, so link lengths differ slightly
between the two (by up to 0.24 mm).

**Table.** The tabletop is 1.485 m × 0.72 m, with its top surface at z = 0.842 m and its centre at
x = -0.092 m, y = -0.072 m.

**Frame.** The frame comes from the Vention design 511882 (v60). Each CAD part (extrusion, plate, tabletop,
wheel) is one box, used for both display and collision. The overhead camera mast is not part of the model.

**Grippers.** Each arm carries a stock Robotiq 2F-85 on the Robotiq coupling. The fingers close along the x axis
of `tool0`. With the gripper closed, the fingertips are 174 mm from the tool flange, as in Robotiq's table of
tool centre points.

## Frames and names

Every link and joint of an arm starts with the arm's name, for example `thunder_base_link`,
`thunder_shoulder_pan_joint`, `lightning_tool0`.

- **`<arm>_base_link`** is the base frame used by ROS. **`<arm>_base`** is the `Base` frame of the UR controller,
  the frame of poses read from the teach pendant or over RTDE. The two differ by 180° about z. On a sideways
  mount this swaps up and down, so check which of the two a pose is given in.
- **`<arm>_tool0`** is the tool flange (the controller's tool frame with an all-zero TCP).
- **`<arm>_robotiq_85_left_knuckle_joint`** opens and closes the gripper: 0 rad is open, about 0.8 rad is closed. The
  other gripper joints follow it.

The URDF has 14 driven joints: six per arm and one per gripper.

## Using the URDF

The URDF refers to the meshes of two ROS 2 packages:

- `ur_description`, from Universal Robots (`sudo apt install ros-jazzy-ur-description`). Generated with
  version 3.5.1.
- `robotiq_description`, from [PickNikRobotics/ros2_robotiq_gripper](https://github.com/PickNikRobotics/ros2_robotiq_gripper).
  It has no Jazzy binary release, so build it from source in your workspace. Generated with commit `a74d007`.

With both packages in your ROS 2 environment, `urdf/zeus_dual_arm.urdf` loads as it is. Outside ROS (for
example in a simulator or a motion planner), point `package://ur_description` and
`package://robotiq_description` to the folders of those two packages.

To regenerate the URDF after a change:

```bash
xacro urdf/zeus_dual_arm.urdf.xacro > urdf/zeus_dual_arm.urdf
```

## How the description was checked

- Each arm, from `base_link` to the tool flange, agrees with its factory calibration file to less than
  0.000001 mm and 0.00001° over 2,000 random joint settings.
- The closed gripper's reach (173.9 mm) matches Robotiq's value (174.0 mm).
- The URDF passes ROS's `check_urdf`.

## Not included

Cameras and their calibration, custom fingertips and camera mounts. These change from project to project and
belong in the project's own repository.

# Citation
```
@software{Winge_Zeus_Dual-arm_Manipulator,
author = {Winge, Carl and Desingh, Karthik},
license = {MIT},
title = {{Zeus Dual-arm Manipulator Setup by Robotics: Perception and Manipulation (RPM) Lab at the University of Minnesota}},
url = {https://github.com/RPM-lab-UMN/zeus-dual-arm}
}
```
