# AI Coding Agents for Robotics

AI coding agents (such as **GitHub Copilot Pro** in VS Code, Cursor, or CLI coding agents) can dramatically accelerate boilerplate ROS 2 development and debugging. However, robotics code interacts with physical hardware, real-time watchdogs, coordinate frames, and typed ROS 2 interfaces: unverified AI-generated code can silently break units, flip coordinate signs, or invent legacy ROS 2 Humble APIs.

In CS 309, you are encouraged to use AI coding agents **as a systems engineer**, not by copy-pasting black-box snippets. You are expected to be able to **verbally explain every line of code, parameter, and ROS 2 topic in your work** when asked by course staff.

## 1. Setting Up VS Code + GitHub Copilot Pro

All UT students can get **GitHub Copilot Pro** at no cost:

1. Verify your UT `.edu` email on [GitHub](https://github.com).
2. Apply for the [GitHub Student Developer Pack](https://education.github.com/pack) and activate [Copilot Pro](https://github.com/github-copilot/free_signup).
3. Install [VS Code](vscode.md) and sign into the **GitHub Copilot** and **Remote - SSH** extensions so you can work directly on your assigned UTCS lab machine or car workspace.

## 2. Specifying Typed Contracts Before Prompting (`AGENTS.md`)

Never prompt an AI agent with a vague request like *"write a ROS 2 node for my car."* Instead, ground the agent in your package's **Sense–Plan–Act interface contract** by placing a concise `AGENTS.md` file at the root of your Airfield package (`~/roboracer_ws/packages/<your_package>/AGENTS.md`).

Copy and adapt this starter template for `roboracer_ws`:

```markdown
# AGENTS.md — Package Contract & Workspace Rules

## Platform & Build System
- Target ROS 2 distribution: **ROS 2 Jazzy** (Python 3.12 / `rclpy`). Do NOT use ROS 1 or ROS 2 Humble-only APIs.
- Build & run orchestration: **Airfield** (`~/roboracer_ws`), NOT `./container` or `tmuxinator`.
  - Rebuild after edits: `cd ~/roboracer_ws && scripts/build <package_name>`
  - Run a node: `airfield package cmd <package_name> -- ros2 run <package_name> <executable>`
- Visualization: **RViz2** over TurboVNC (`:5909`), NOT Foxglove.

## Sense-Plan-Act Topic Contracts (Interface Parity)
- Camera raw: `/camera_0/image_raw` (`sensor_msgs/msg/Image`)
- Camera rectified: `/camera_0/image_rect` (`sensor_msgs/msg/Image`)
- Planar LiDAR: `/scan` (`sensor_msgs/msg/LaserScan`, 270 deg FOV, ~40 Hz)
- Odometry: `/odom` (`nav_msgs/msg/Odometry`, meters, m/s)
- Actuation command: `/ackermann_curvature_drive` (`amrl_msgs/msg/AckermannCurvatureDriveMsg`)
  - `velocity`: float, `m/s`, **forward-positive**
  - `curvature`: float, `1/m` (`1 / turning_radius`), **left-positive**
  - Hardware safety: VESC auto-stops if no message arrives for `0.5 s`.

## Safety & Verification Rules
1. Never bypass `/autonomy_enabler` or joystick `R1`/`L1` hardware safety gates.
2. Print or log predicted `(velocity, curvature)` in dry-run mode before enabling motors.
3. Keep all parameters in `config/` or ROS 2 parameters; update `setup.py` entry_points for every new node.
```

## 3. Scoping Prompts to One Node or Slot

Good prompts isolate **one Sense–Plan–Act slot** with explicit inputs, outputs, units, and edge cases:

> *"Read `AGENTS.md`. Implement `node_c.py` in `team_tutorial` subscribing to `/hello` (`std_msgs/msg/String`) and publishing message counts + inter-arrival period (seconds) to `/hello_stats` (`std_msgs/msg/String`) at 1 Hz. Handle the case where zero messages have arrived yet without dividing by zero. Register `node_c` in `setup.py` and show the `airfield package cmd` verification command."*

## 4. The 4-Step Agent Diff Audit Checklist

Before committing or running any AI-generated code on hardware:

1. **Check Environment & API Accuracy:** Did the agent invent nonexistent packages, `./container` commands, `Foxglove` references, or ROS 1 (`rospy`) syntax?
2. **Verify Units, Signs, and Reference Frames:** Are angles in radians (not degrees), velocities in `m/s`, curvatures in `1/m` (left-positive), and frame IDs matching `base_link`, `laser`, and `camera_frame`?
3. **Compile & Introspect:** Run `scripts/build <package>` (or `colcon build --packages-select <package>`), launch the node, and inspect live topics with `ros2 topic hz` and `ros2 topic echo`.
4. **Understand-Before-It-Acts & Oral Check Readiness:** Verify outputs in dry-run mode or on the [on-car GUI](gui.md) *while motors are disengaged*, and make sure **you** can explain every function and parameter aloud to your Pod Mentor.
