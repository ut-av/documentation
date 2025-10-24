# Intro to Car Hardware and Sensor Bring-Up

## Overview
Get your autonomous racecar powered on, connected to the network, and streaming sensor data. By the end you will recognize each onboard component, run a simple "hello world" ROS 2 script, and visualize the camera, lidar, and robot state in Foxglove Studio.

## Prerequisites
- Install WireGuard on your computer by following the [WireGuard setup guide](../tools/wireguard.md)
- Install the Foxglove visualization tool on your computer by following the [Foxglove installation guide](../tools/foxglove.md)
- The car powered off, on a stand, with batteries charged

## Learning Objectives
- Be able to identify core components and run scripts to interact with the platform
- Establish a secure WireGuard VPN link to the car
- Identify major compute, sensing, and actuation subsystems
- Deploy and confirm a minimal ROS 2 node on the vehicle
- Stream camera, lidar, and robot TF data into Foxglove Studio

## 1. Prepare the Car
1. Inspect cabling: confirm power leads, Ethernet, and sensor connectors are seated.
2. Mount the car on blocks so the wheels can spin freely.
3. Turn on the master power and wait for the onboard compute (Jetson/Orin) to boot.

> ⚠️ **Safety**: Always keep the vehicle on stands during bench bring-up. Disable the motor controller (`vesc_tool --motor-disable`) if you need to work near the wheels.

## 2. Join the WireGuard VPN
1. Copy the WireGuard profile to your laptop and import it (`wg-quick up fri-car`).
2. Verify the tunnel:
   ```bash
   wg show
   ping -c 3 10.10.0.2  # Replace with the car's VPN IP
   ```
3. Add the car's hostname to `/etc/hosts` for convenience (e.g., `car-01`).

## 3. Identify Onboard Components
Create a quick reference table of hardware you see on the car. Fill in the worksheet below as you trace wiring and labels.

| Subsystem | Hardware | Notes |
|-----------|----------|-------|
| Compute   | NVIDIA Orin Nano | Runs ROS 2 nodes and perception |
| Motor Control | VESC | Interfaces with drivetrain |
| Sensors | Realsense / ZED, Hokuyo UST-10LX, MPU6050 | Camera, lidar, IMU |
| Networking | Ethernet switch, Wi-Fi AP | Provides robot-local network |

Take pictures or diagram the harness so future debugging is faster.

## 4. Run the Hello World Node
1. SSH into the car (`ssh fri@car-01`).
2. Source the workspace: `source ~/fri_ws/install/setup.zsh`.
3. Launch the sample publisher:
   ```bash
   ros2 run demos hello_world
   ```
4. On your laptop, listen for the topic:
   ```bash
   ros2 topic echo /hello
   ```
5. Stop the node with `Ctrl+C` once you confirm messages are flowing.

## 5. Stream Sensors into Foxglove
1. Start the standard sensor bring-up launch file on the car:
   ```bash
   ros2 launch fri_bringup sensors.launch.py
   ```
2. On your laptop, forward the Foxglove WebSocket port:
   ```bash
   ssh -N -L 8765:localhost:8765 fri@car-01
   ```
3. Open Foxglove Studio, add a ROS 2 connection to `ws://localhost:8765`.
4. Add panels for:
   - Camera (select `/camera/image_rect`)
   - Lidar (select `/scan`)
   - Transform Tree (confirm `/base_link` broadcasts)

Take screenshots for your lab notebook.

## 6. Validate Sensor Health
- Check framerates in Foxglove (camera ≥ 15 FPS, lidar 10 Hz).
- Inspect TF tree for warnings.
- Run diagnostics:
  ```bash
  ros2 topic echo /diagnostics --qos-reliability best_effort
  ```

## Wrap-Up
Document any anomalies (e.g., intermittent lidar readings) and file tickets if hardware needs service. Before moving on, shut down running nodes and power-cycle the car cleanly.

**Next Tutorial:** Proceed to [Camera Calibration and Lidar Projection](camera_lidar_projection.md).
