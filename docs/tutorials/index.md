# Tutorials

These tutorials provide an introduction to using the Autonomous Driving Platform. Work through them in order to bring your hardware online, collaborate effectively, and iterate on increasingly advanced autonomy stacks.

- [Camera Calibration and LiDAR Projection](camera_lidar_projection.md) — Calibrate the camera, undistort imagery, and overlay LiDAR points for multi-sensor perception.
- [Data Collection for Track Drive](data_collection_track_drive.md) — Capture synchronized sensor and control logs while driving expert laps for imitation learning.
- [GitHub Team Tutorial](git_tutorial.md) — Practice collaborative Git workflows by creating a shared repo and exchanging pull/push cycles.
- [Using Your Car](hello_car.md) — Build the onboard workspace, enter the container, and teleoperate the vehicle with the PS4 joystick.
- [IMU Processing with a 1D Kalman Filter](imu_kalman_filter.md) — Clean IMU data and fuse it with range readings to estimate wall distance robustly.
- [Intro to Car Hardware and Sensor Bring-Up](intro_car_hardware.md) — Bring the platform online, connect over WireGuard, and stream core sensors through Foxglove.
- [Rule-Based Lane Following](lane_following_rule_based.md) — Convert lane detections into steering commands using a hand-engineered policy.
- [Train and Deploy an MLP Steering Policy](mlp_steering_policy.md) — Train a neural network on collected data and deploy it for onboard autonomous driving.
- [Obstacle Avoidance and AMCL Localization](obstacle_avoidance_amcl.md) — Combine a reactive avoidance loop with AMCL to localize and navigate safely.
- [Reinforcement Learning for Lane Following](rl_lane_following_sim.md) — Build a simulation loop and train an RL agent to stay centered in the lane.