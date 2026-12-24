# AI Coding Agents for Robotics

AI coding tools (such as **GitHub Copilot Pro** in VS Code, Cursor, or CLI coding agents) can speed up ROS 2 development and debugging. Because robotics code runs on physical hardware with safety watchdogs, coordinate frames, and typed ROS 2 messages, unverified AI-generated code can easily break units, flip steering signs, or use outdated ROS 2 APIs.

In CS 309, use AI coding tools as an engineer rather than copy-pasting code you do not understand. You must be able to **explain every line of code, parameter, and ROS 2 topic in your work** when asked by course staff.

## 1. Setting Up VS Code + GitHub Copilot Pro

All UT students can get **GitHub Copilot Pro** at no cost:

1. Verify your UT `.edu` email on [GitHub](https://github.com).
2. Apply for the [GitHub Student Developer Pack](https://education.github.com/pack) and activate [Copilot Pro](https://github.com/github-copilot/free_signup).
3. Install [VS Code](vscode.md) and sign into the **GitHub Copilot** and **Remote - SSH** extensions so you can work directly on your UTCS lab machine or car workspace.

## 2. Writing Clear Workspace Instructions (`AGENTS.md`)

Avoid vague prompts like *"write a ROS 2 node for my car."* Instead, document your workspace setup and ROS 2 interfaces in a short `AGENTS.md` file at the root of your Airfield package (`~/roboracer_ws/packages/<your_package>/AGENTS.md`).

Copy and adapt this starter template for `roboracer_ws`:

```markdown
# AGENTS.md - Package Setup & Workspace Rules

## Platform & Build System
- Target ROS 2 distribution: **ROS 2 Jazzy** (Python 3.12 / `rclpy`). Do NOT use ROS 1 or ROS 2 Humble-only APIs.
- Build and run system: **Airfield** (`~/roboracer_ws`) — use `scripts/build`, `airfield package cmd`, and `airfield project up`/`down`.
  - Rebuild after edits: `cd ~/roboracer_ws && scripts/build <package_name>`
  - Run a node: `airfield package cmd <package_name> -- ros2 run <package_name> <executable>`
- Visualization: **RViz2** over TurboVNC (`:5909`), NOT Foxglove.

## Standard ROS 2 Topic Interfaces
- Camera raw: `/camera_0/image_raw` (`sensor_msgs/msg/Image`)
- Camera rectified: `/camera_0/image_rect` (`sensor_msgs/msg/Image`)
- Planar LiDAR: `/scan` (`sensor_msgs/msg/LaserScan`, 270 deg FOV, ~40 Hz)
- Odometry: `/odom` (`nav_msgs/msg/Odometry`, meters, m/s)
- Drive command: `/ackermann_curvature_drive` (`amrl_msgs/msg/AckermannCurvatureDriveMsg`)
  - `velocity`: float, `m/s`, **forward-positive**
  - `curvature`: float, `1/m` (`1 / turning_radius`), **left-positive**
  - Hardware safety: VESC auto-stops if no message arrives for `0.5 s`.

## Safety & Verification Rules
1. Never bypass `/autonomy_enabler` or joystick `R1`/`L1` safety gates.
2. Print or check predicted `(velocity, curvature)` in dry-run mode before enabling motors.
3. Keep parameters in `config/` or ROS 2 parameters; update `setup.py` `entry_points` for every new node.
```

## 3. Scoping Prompts to One Node

Good prompts focus on one node with clear inputs, outputs, units, and edge cases:

> *"Read `AGENTS.md`. Implement `node_c.py` in `team_tutorial` subscribing to `/hello` (`std_msgs/msg/String`) and publishing message counts and inter-arrival period (seconds) to `/hello_stats` (`std_msgs/msg/String`) at 1 Hz. Handle the case where zero messages have arrived without dividing by zero. Register `node_c` in `setup.py` and show the `airfield package cmd` test command."*

## 4. Reviewing AI-Generated Code

Before committing or running any AI-generated code on hardware:

1. **Check Environment & APIs:** Make sure the tool did not invent nonexistent packages, legacy shell wrapper scripts, `Foxglove` references, or ROS 1 (`rospy`) syntax.
2. **Verify Units, Signs, and Frames:** Check that angles are in radians, velocities in `m/s`, curvatures in `1/m` (left-positive), and frame IDs match `base_link`, `laser`, and `camera_frame`.
3. **Build & Test Live:** Run `scripts/build <package>` (or `colcon build --packages-select <package>`), launch the node, and inspect live topics with `ros2 topic hz` and `ros2 topic echo`.
4. **Dry Run & Code Walkthrough:** Check outputs in dry-run mode or on the [on-car GUI](gui.md) *while motors are disengaged*, and make sure **you** can explain every function and parameter to your peer mentor or instructor.
