# Tutorial 1: Intro to Car Hardware and Sensor Bring-Up

- **Lab Notebook:** Document all deliverables in your **individual** Google Doc Lab Notebook under a dedicated **`Tutorial 1`** tab.

## Overview
Get your autonomous racecar powered on, connected to the network, and streaming sensor data. By the end you will recognize each onboard component, teleoperate the car, and visualize the camera, lidar, and robot state in RViz.

## Prerequisites
- Install WireGuard on your computer by following the [WireGuard setup guide](../tools/wireguard.md)
- Set up your SSH keys for accessing the car by following the [SSH key setup guide](../tools/ssh.md)
- Install the TurboVNC viewer on your computer by following the [VNC guide](../tools/vnc.md#install-the-viewer)
- The car powered off, with a charged battery

## Learning Objectives
- Be able to identify core components and run scripts to interact with the platform
- Establish an [ssh](../tools/ssh.md) connection over [WireGuard](../tools/wireguard.md) to the car
- Identify major compute, sensing, and actuation subsystems
- Teleoperate the car
- View camera, lidar, and robot TF data in RViz

## Tutorial

### 1. Identifying the Physical Components

Familiarize yourself with the main hardware components on the car by reviewing the [Hardware Overview](../hardware/index.md) documentation.

Important components include:

1. The onboard computer ([NVIDIA Jetson Orin Nano](../hardware/orin_nano.md)) which runs the Robot Operating System (ROS2) and all autonomy software

    ![Orin](../img/orin.jpg)

2. [HDMI display](../hardware/hdmi_display.md) and touchscreen used to monitor system status and interact with the car

    ![Display](../img/display.jpg)

3. The [power system](../hardware/power_system.md) which distributes power from the battery to the various components on the car

    ![Power Board](../img/power_board.jpg)

4. [Hokuyo LiDAR UST-10LX](../hardware/hokuyo_lidar.md), which has a 270-degree field of view

    ![Lidar](../img/lidar.jpg)

5. IMU (Inertial Measurement Unit) mounted near the center of the car to measure acceleration and angular velocity

    ![IMU](../img/imu.jpg)

6. Raspberry PI camera module 2 with an IMX219 sensor plugged into the CSI port `CAM0` of the Jetson Orin

    ![Camera](../img/pi_camera.jpg)

7. The [VESC motor driver](../hardware/vesc_motor_driver.md) which controls the throttle and steering actuators on the car

    ![VESC](../img/vesc.jpg)

8. The two power switches on the car, the motor enable switch (top) and the master power switch (bottom). The motor enable switch allows power to the motor driver to be enabled or disabled, while the master power switch controls power to the entire vehicle. The motor enable switch should be left in the ON (up) position during normal operation. If you need to quickly stop the car, you can flip the motor enable switch to the OFF (down) position to cut power to the motor driver without turning off the onboard computer.

    ![Switches](../img/power_switches.jpg)

    > Note that the top switch enables or disables the motor driver, providing a way to emergency stop the car if it goes out of control without turning off the onboard computer. The bottom switch is the master power switch that controls power to the entire vehicle.

9. Battery placed properly in the compartment located on the left side of the car

    ![Battery Compartment](../img/battery.jpg)

### 2. Safety

It is critical that you understand the potential safety risks of operating the autonomous racecar platform.

#### Battery Safety

Your car uses a lithium polymer (LiPo) battery to power the onboard computer and sensors. LiPo batteries can be dangerous if mishandled, overcharged, punctured, shorted, or over-discharged. Always follow these safety guidelines:

- Never leave the battery unattended while charging or discharging. This means:
      - Do not leave the battery unattended while it is connected to a charger.
      - Do not leave the car unattended while it is powered on.
- Charge the battery on a non-flammable surface away from flammable materials.

> To ensure your car is not left unattended while powered on, it will beep periodically as a reminder. When the battery voltage drops below a safe threshold, the car will emit a continuous alarm until powered off. When this occurs, first shut down the car via the power button on the display or the `sudo shutdown -h now` command if connected to the car via an SSH session, then flip the master power switch to the off position. When the master power switch is turned off, the car _can_ be left unattended, even if there is a battery plugged in.

Your car uses a 3-cell (called a "3S") LiPo battery. The safe voltage range for the 3S LiPo battery used in the car is 9.6V to 12.6V. The car is designed to protect the battery from over-discharge by monitoring the voltage and alerting the user when the voltage drops below a safe threshold.

#### Battery Emergency Procedures

LiPo batteries can swell, emit smoke, or catch fire if they are damaged or improperly handled. Should they catch fire, they emit toxic fumes and can be very difficult to extinguish. Therefore, the [Battery Safety](#battery-safety) guidelines must be followed at all times.

Should your battery begin to swell, emit smoke, or catch fire, follow these emergency procedures:

1. If safe to do so, immediately disconnect the battery from the car.
2. If safe to do so, move the battery to a safe location, away from flammable materials. If a battery bag is available, place the battery in the battery bag and seal the bag. If possible, place the battery outdoors on a non-flammable surface such as concrete.
3. Move away from the battery and call emergency services if necessary.

> Note that LiPo battery fires cannot be extinguished with water or a standard fire extinguisher. Use a Class D fire extinguisher if available.

### 3. Charging your Battery

1. Plug the battery charger into a wall outlet.
2. Connect the battery to the charger. There is only one way to connect the battery to the charger, so ensure the connectors are aligned properly.
3. Press and hold the power button on the charger for 2 seconds to start charging. The charger will indicate that the battery is charging by blinking the middle, green color LED.
4. When the battery is fully charged, the charger will make a chime noise and the middle LED will turn solid green.

> Do not leave the battery charging unattended. Should you need to leave, disconnect the battery from the charger first.

!!! Question "Quiz"
    [Complete the graded Car & Battery Safety Quiz on Canvas](https://utexas.instructure.com/courses/1471975/quizzes) (`2.0 pts`, individual, open-documentation, no AI). **You must score 100% before powering on a vehicle.**

### 4. Enable your WireGuard VPN

On your laptop, ensure [WireGuard](../tools/wireguard.md) is installed and configured with the profile for your car. Then, enable the tunnel. If the tunnel is properly configured and connected, you will see data flowing in both directions.


### 5. Starting up Your Car

1. With your charged battery, slide it into the battery compartment with the battery leads facing towards the front of the car. There is no latch for the battery, it should just rest in this slot.
2. Plug in the battery connector to the power distribution board.
3. Turn on the master power and wait for the onboard computer (Jetson Orin) to boot.

### 6. Build your Workspace

The car builds and launches its software with [Airfield](../tools/airfield.md), which gives each ROS 2 package its own container image and shares one compiled workspace across all of them.

1. SSH into your car (`ssh utav07`, replacing `07` with your car number — see the [SSH guide](../tools/ssh.md) if needed).
2. Change into the workspace and build it:

    ```bash
    cd ~/roboracer_ws
    scripts/build
    ```

> `scripts/build` compiles each package serially into `.airfield/workspace/install` to stay within the Orin Nano's 8 GB shared RAM. The first build takes a while; afterwards you only need to rebuild when source code changes.

### 7. Run Teleoperation via SSH

Airfield groups the nodes needed for a task into a *plan* and launches it as a [tmux](../tools/tmux.md) session with one pane per node. Teleoperation is the `teleop` plan (`~/roboracer_ws/plans/teleop.yaml`).

1. From your SSH session in `~/roboracer_ws`, turn on your paired PlayStation controller by pressing the `PS` button **before** launching the plan (the light bar should turn solid once connected; if it isn't paired yet, run [Pair a controller](../hardware/joystick.md#pair-a-controller) first).
2. Launch the teleop plan:

    ```bash
    cd ~/roboracer_ws
    airfield project up teleop
    ```

    > If you connected the controller *after* launching the plan and the GUI shows no input, verify bonding with `airfield run joystick-status`, then restart the plan (`airfield project down && airfield project up teleop`).

    This opens a tmux session with panes for the camera, leg detector, lidar, VESC motor driver, joystick, robot description, on-car GUI, VNC desktop, and RViz.

    ![Teleop tmux session](../img/tmuxinator_teleop.png)

    The [GUI](../tools/gui.md) also opens on the car's touchscreen display. All status boxes should turn green once the nodes are running and the controller is connected.

    ![On-car GUI](../img/gui_green_ps4.jpg)

    !!! success "Lab Notebook: On-Car GUI Check"
        Include a photo of the GUI in your `Tutorial 1` tab titled **"On-car GUI"**, showing all green status boxes. Alongside the photo, check the live command readout before driving: move the steering stick with `L1` released vs. held (car on a stand) and note how the GUI displays commanded velocity and steering before motion occurs.

3. To drive your car, hold the `L1` button. Use the right joystick to control linear velocity and the left joystick to control steering angle.

> Keep the `teleop` plan running for Steps 8 and 9 below. You can also start and stop plans directly from the car's [touchscreen GUI](../tools/gui.md).

### 8. View the Sensors in RViz

The `teleop` plan also starts a remote desktop on the car with [RViz](../tools/vnc.md) already open.

1. Make sure your WireGuard tunnel is on.
2. Open the TurboVNC viewer on your laptop and connect to `10.1.0.107:5909` (substitute `07` for your car's ID). There is no password.

    ![TurboVNC Client](../img/turbo_vnc.png)

3. You'll see RViz pre-configured for this plan: a 3D model of your car with its coordinate frames, red `/scan` lidar dots, and the camera feed on the left.

    ![RViz showing the car, the lidar, the camera, and the TF frames](../img/rviz_sensors.png)

    > If the desktop appears without RViz, wait up to a minute or check [VNC troubleshooting](../tools/vnc.md#troubleshooting).

### 9. Validate Sensor Health

Because `ros2` lives inside the package containers rather than on the host OS, open a shell in `ut_automata` from the empty first pane of the `teleop` session (or a second SSH session) while the plan is running:

```bash
cd ~/roboracer_ws
airfield package shell ut_automata
```

The shell sources the workspace automatically and shares the car's network, so it sees all active topics. Type `exit` when finished.

- Check the lidar is publishing at ~40 Hz:
    ```bash
    $ ros2 topic hz /scan
    average rate: 39.971
            min: 0.017s max: 0.034s std dev: 0.00190s window: 41
    average rate: 39.956
            min: 0.017s max: 0.034s std dev: 0.00138s window: 81
    average rate: 39.951
            min: 0.017s max: 0.034s std dev: 0.00114s window: 121
    ```

- Check the camera is publishing at ~30 Hz:
    ```bash
    $ ros2 topic hz /camera_0/image_raw
    average rate: 29.969
            min: 0.031s max: 0.036s std dev: 0.00116s window: 31
    average rate: 29.784
            min: 0.029s max: 0.046s std dev: 0.00221s window: 61
    average rate: 29.988
            min: 0.027s max: 0.046s std dev: 0.00214s window: 92
    ```

- Inspect the TF tree: in RViz's **Displays** panel, unfold **TF → Tree** and confirm that `camera_frame` and `laser` are both connected to `base_link` (`laser` through `hokuyo`).

![The TF tree in RViz: camera_frame and laser under base_link](../img/rviz_tf_tree.png)

When you are done driving and inspecting sensors, tear the `teleop` plan down cleanly from the host shell:

```bash
cd ~/roboracer_ws
airfield project down
```

> Always stop plans with `airfield project down` (not by closing tmux), so all package containers stop and release the camera, lidar, and VESC.

!!! success "Lab Notebook: Sensor Streams in RViz (2 Deliverables)"
    1. Include screenshots of **RViz** showing the camera image, `/scan` lidar points, and unfolded TF tree (`base_link -> camera_frame` and `base_link -> hokuyo -> laser`) titled **"Sensor Streams in RViz"**.
    2. Paste the terminal output of `ros2 topic hz /scan` and `ros2 topic hz /camera_0/image_raw`, and explain in 2 sentences why both sensors must publish at steady rates for closed-loop autonomy.

### 10. Safe Shutdown

Perform a safe shutdown of the car by closing the [GUI](../tools/gui.md) and pressing the red power button on the display. Wait for the car to fully power down (the display will turn off) before flipping the master power switch to the off position.

<iframe width="560" height="315" src="https://www.youtube.com/embed/pLYVHZlN2k0?si=eu9gdP9aXuxaqnHQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

!!! success "Lab Notebook: Safe Shutdown"
    Include a photo of the safely powered-off car (display off, master switch OFF) in your `Tutorial 1` tab titled **"Powered-Off Car"**.