# Build System

The software on the car all lives inside the [ROS2](../tools/ros.md) workspace named `roboracer_ws`, which is located at the path `~/roboracer_ws`. It's built and launched with [airfield](airfield.md).

> If you're not familiar with ROS2, it is highly recommended that you complete the following [ROS 2 tutorials](../tools/ros.md#ros-2-tutorials). These tutorials should be completed on your computer, not on the car.

## Initial Setup

> If you haven't yet read the [Hardware Car Overview](../hardware/index.md), please read this first to familiarize yourself with the car components and controls.

There are a few steps you need to complete the first time you set up your car. The [setup script](../hardware/car_bringup.md) does most of them, and lists the rest when it finishes.

1. Configure the camera(s). The setup script does this; see [Raspberry Pi Camera Setup](../hardware/pi_camera.md).

2. Bind the Joystick to the car. Follow the Joystick setup instructions in [Joystick Setup](../hardware/joystick.md#pair-a-controller).

### Build the workspace

Before running any ROS 2 nodes on the car, build the `roboracer_ws` workspace to compile the packages. You only need to rebuild when source code or configuration files change (for example, after pulling updates or editing a package).

Open a shell on the car (directly or over SSH) and run:

```bash
cd ~/roboracer_ws
scripts/build
```

`scripts/build` builds each package's container image (if needed) and compiles the ROS 2 packages serially into the shared workspace at `~/roboracer_ws/.airfield/workspace/install`, keeping memory usage within the Orin Nano's 8 GB RAM limit.

After editing a single package, rebuild just that package, for example `scripts/build ut_automata`. See [Building](airfield.md#building) in the Airfield guide for details.
