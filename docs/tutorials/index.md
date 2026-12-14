# Tutorials

These seven tutorials guide you from bringing up your UT-AUTOmata 1/10th-scale vehicle and engineering ROS 2 nodes with AI coding agents to deploying classical navigation, imitation learning, reinforcement learning, and vision-language-action foundation models.

> **Individual Lab Notebooks:** Maintain **your own Google Doc Lab Notebook** organized with **one Document Tab per Tutorial** (`Tutorial 1`–`Tutorial 7`). You will work in pairs/trios on hardware, so you may share car logs and screenshots with your partner, but every explanation, plot analysis, and debugging reflection must be written in your own words.

## Sense–Plan–Act Curriculum Map

| # | Tutorial | SPA Slot | Span | Regime |
|---|---|---|---|---|
| 1 | [Intro to Car Hardware](intro_car_hardware.md) | `Sense` / `Act` Bring-Up | Infrastructure | Hardware, Airfield & RViz |
| 2 | [Building Robots in Teams](building_robots_in_teams.md) | Cross-Slot (`R1`) | Infrastructure | Git, ROS 2, Airfield & AI Agents |
| 3 | [Camera Calibration and LiDAR Projection](camera_lidar_projection.md) | `Sense` | Span 1 | Analytic Geometry (`P = K[R\|t]`) |
| 4 | [Navigation](navigation.md) | `Sense`, `Plan`, `Act` | Span 1 per slot | Analytic (Car Calib, SLAM, AMCL, Nav2) |
| 5 | [Imitation Learning](imitation_learning.md) | `Sense → Act` | Span 3 | Behavior Cloning (+ EC1 DAgger) |
| 6 | [Reinforcement Learning for Lane Following](reinforcement_learning.md) | `Sense → Act` | Span 3 | PPO in Simulation (+ EC2 Car Deploy) |
| 7 | [Foundation Models (Cosmos 3 / DriveDC)](foundation_models_cosmos.md) | `Sense → Act` | Span 3 | Fine-Tuning, Distillation & VLA (+ EC3) |

- For troubleshooting any step, consult the [Visual & Systems Debugging Runbook](../tools/debugging.md).
- For prompting guidelines and `AGENTS.md` contracts, see [AI Coding Agents](../tools/ai_agents.md).
