# Tutorial 4: Classical Navigation (Calibration, SLAM, AMCL & Nav2)

- **Lab Notebook:** Document all deliverables in your **individual** Google Doc Lab Notebook under a dedicated **`Tutorial 4`** tab.

How does a robot know where it is in the world? Mapping and localization are fundamental problems in robotics that enable autonomous navigation. In this tutorial, you will learn how to run a Simultaneous Localization and Mapping (SLAM) algorithm to build a map of the environment while keeping track of the robot's position within that map. Then, you will use Adaptive Monte Carlo Localization (AMCL) to localize the robot on the map you've collected and then use the [ROS2 Navigation Stack](https://docs.nav2.org/) to navigate the robot to a goal.

## Prerequisites

- Completed [Intro to Car Hardware and Sensor Bring-Up](intro_car_hardware.md), including building the workspace on the car with `scripts/build`. All three sessions in this tutorial are airfield plans, and their panes launch from that shared build.

> These are all provided in the plans you launch below.

- Lidar publishing `/scan` at ≥10 Hz
- The robot description node publishing the robot's static transforms
- The vesc driver node publishing odometry on the topic `/odom`

## Learning Objectives

- Students can build a map using SLAM and then use this map to allow their car to localize in the environment.
- Launch, inspect, and tear down the `car_calibration`, `record_map`, and `navstack` airfield plans.
- Edit a package's configuration on the host and rebuild it so the running nodes pick up the change.

## Tools and Packages

- We will be using the SLAM Toolbox package for mapping.
- The Hokuyo LIDAR is the primary sensor for both mapping and localization.
- The vesc_driver provides odometry information.
- Each of the three sessions is an airfield *plan* (`plans/car_calibration.yaml`, `plans/record_map.yaml`, `plans/navstack.yaml`), launched as a tmux session with one pane per node.

## Tutorial Steps

In this tutorial, you will perform car calibration, build a map using SLAM, and then run the navigation stack with AMCL for localization.

### 1. Car Calibration

Car calibration ensures that the vehicle's control commands correspond accurately to its physical movements by tuning steering and speed parameters.

Launch the `car_calibration` plan from an SSH terminal (not the touchscreen GUI, since the calibration script is interactive):

```bash
cd ~/roboracer_ws
airfield project up car_calibration
```

When tmux launches, the left pane guides you through four calibration steps. Each step automatically saves its result to **both** copies of `car.lua` — the source file (`~/roboracer_ws/packages/ut_automata/config/car.lua`) and the installed copy (`~/roboracer_ws/.airfield/workspace/install/...`) — so values persist across rebuilds and take effect as soon as you restart the VESC driver pane.

> **Restarting the VESC driver between steps:** When prompted after each calibration step, click the `vesc_driver` pane, press `Ctrl-C`, then press `UP ARROW` + `ENTER` to restart it. Confirm the newly saved value appears in its startup log and ends with `Connected to VESC with firmware version 3.62`.
>
> **Resuming later:** Progress is saved after every step. You can press `Ctrl-C` and re-run later, skipping completed steps by pressing `q` then `ENTER`.

#### Steering Offset Calibration

This calibration step will find the servo position that makes the car drive perfectly straight.

**Process:**

1. Accept the dialog confirmation and then hold the `R1` button. The car will drive forward at `0.5 m/s` for `10 seconds`

2. Use the LEFT JOYSTICK (horizontal) to keep the car going straight

3. The script records how much steering correction you apply

4. After each run, the script shows your average correction and adjusts the offset

5. Repeat until your average correction is near zero (< 0.6 degrees)

**How to Control:**

- **Left stick horizontal (left/right):** Apply steering corrections

- Use **small, smooth movements** to keep the car tracking straight

- **DO NOT press any buttons** during the test (triggers emergency stop)

- Imagine you're actively driving to keep it on a straight line

**Tips:**

- Use a long, straight line on the floor as reference (tape, hallway edge, etc.)

- Focus on keeping the car centered on the line

- Don't overcorrect - small adjustments work best

- The script will tell you the average correction angle after each run

- After 2-3 iterations, the car should need minimal correction

**What the Script Reports:**

- Average correction angle (should converge toward 0°)

- Standard deviation (how consistent your corrections were)

- Maximum correction (peak steering input during the run)

- Number of samples collected (~250 for a 5-second run)

**Expected Result:** `steering_angle_to_servo_offset` between 0.4 and 0.6

Restart the `vesc_driver` pane and verify the new offset matches your calibration output:

```
[INFO] [1762804610.629546091] [vesc_driver_node]:   steering_angle_to_servo_offset = 0.46
```

#### Steering Gain Calibration

This step will allow you to verify the relationship between steering angle and turn radius.

**Process:**

1. The car will make a full LEFT turn

2. After the turn, measure the DIAMETER of the circle it traced

3. Enter the diameter in meters

4. The car will then make a full RIGHT turn

5. Measure and enter the diameter again

**How to Measure:**

- Mark the starting point before the turn

- After the turn, measure across the widest part of the circle

- Use a measuring tape for accuracy

- Typical diameter: 2-4 meters

!!! Info "Record the Minimum Turning Radius"
    Record the minimum turning radius of the circle the car traced (in meters). You will use this value later in the tutorial in Section 3: Configure and Run the Navigation Stack with AMCL.
  
**Tips:**

- Clear obstacles from the turning area

- The car needs ~3-4 meters diameter space

- If the car doesn't complete a full circle in 15 seconds, that's OK

- Measure where the tires touched the ground

**Expected Result:** `steering_angle_to_servo_gain` around -0.9 to -1.1 (saved along with `max_steering_angle`)

Restart the `vesc_driver` pane and verify `steering_angle_to_servo_gain` matches your calibration output.

#### Speed Offset Calibration

This step will find the minimum motor command needed to overcome friction.

**Process:**

1. The car will gradually increase motor power

2. The script monitors when the car starts moving

3. This happens automatically - just watch for safety

**What to Watch:**

- The car should remain stationary initially

- Then begin to creep forward slowly

- Be ready to press a joystick button if needed

**Expected Result:** `speed_to_erpm_offset` between 150 and 400

Restart the `vesc_driver` pane and verify `speed_to_erpm_offset` matches your calibration output.

#### Speed Gain Calibration

This step will calibrate the relationship between velocity commands and actual speed.

**Process:**

1. The car will drive at 0.5 m/s, 1.0 m/s, and 2.0 m/s

2. Each test runs for 5 seconds

3. The script calculates distance from odometry

4. You can optionally measure actual distance with tape measure

**For Best Accuracy:**

- Mark a starting line

- Mark lines at 1m, 2m, 3m, 4m, 5m, 10m

- Watch which line the car reaches

- Enter the actual distance when prompted

**Tips:**

- **Physical tape-measure measurement is strongly recommended:** `/odom` itself is integrated from the uncalibrated `speed_to_erpm_gain`, so relying on odometry alone can preserve calibration bias

- A straight hallway or parking space works well

**Expected Result:** `speed_to_erpm_gain` around 5000-6000 (depends on gearing)

#### Keep your Calibration

Your calibration is now in both copies of `car.lua`. There's nothing to commit: `car.lua` holds this car's own values, so ut_automata's `.gitignore` leaves it out of git. The file stays on the car, and the [lab notebook record](#record-your-calibration-results) below is your backup if the car is ever reflashed.

> A `colcon build` regenerates the installed copy *from source*, so the source copy is the one that has to be right. If you ever hand-edit a calibration value, edit `~/roboracer_ws/packages/ut_automata/config/car.lua` and rebuild with `scripts/build ut_automata`, rather than editing the installed copy under `.airfield/`.

#### Calculate Final Parameters

Two components that we will explore later in this tutorial are the relationship between the turning rate and the turning radius of the car. Using the measured turning radius from your calibrated parameters, we can compute the max turning rate as the arctangent of the ratio between the wheelbase and the turning radius.

```
maxTurnRate = atan(wheelbase / desired_min_turning_radius)
```

Compute your max turn rate using your measured turning radius from the steering gain calibration step. The wheelbase of the car is `0.324 m`. Record your calculated max turn rate in your lab notebook, as described in the next step.

#### Test the Car's new Calibration

Drive the car around using the joystick and observe its behavior. In particular, when driving straight, it should maintain a straight trajectory with minimal steering corrections. If the car drifts to one side, make a small positive adjustment to `steering_angle_to_servo_offset` if it drifts left, or a small negative adjustment if it drifts right (or re-run the steering offset calibration step).

!!! Info "Minor Adjustments"
    If you find later that the car is not moving in a straight line, you can make minor adjustments by tapping the right and left arrows on the PS4 Joystick D-Pad. Each tap slightly adjusts the steering offset and saves it to the *installed* `car.lua`. Once you are happy with the trim, copy the final `steering_angle_to_servo_offset` into `~/roboracer_ws/packages/ut_automata/config/car.lua` as well so it survives rebuilds.

#### Record your Calibration Results

View your saved parameters:

```bash
cat ~/roboracer_ws/packages/ut_automata/config/car.lua
```

Which should look something like this:

```lua
car_name = "car12";
steering_angle_to_servo_offset = 0.4555;
steering_angle_to_servo_gain = -0.9676;
max_steering_angle = 0.3960;
speed_to_erpm_offset = 400.0;
speed_to_erpm_gain = 4082.8;
```

!!! success "Lab Notebook"
      Record your final calibration parameters in your lab notebook for future reference.

      It's important to keep a record of your experimental results independent of the code, in case you need to recalibrate or troubleshoot issues later. Write down the following parameters:
   
      - `steering_angle_to_servo_offset` = ___
      - `steering_angle_to_servo_gain` = ___
      - `max_steering_angle` = ___
      - `speed_to_erpm_offset` = ___
      - `speed_to_erpm_gain` = ___

Once you have recorded your calibration, tear down the session cleanly (`airfield project down`, or `airfield project down --prune` after a crash) so the VESC serial port is released.

### 2. Build a Map with SLAM Toolbox

Once your car is calibrated, you can build a map of your environment using SLAM.

The necessary nodes for mapping are configured in the `record_map` plan: SLAM Toolbox, the lidar, the vesc driver, the joystick, the robot description, the on-car GUI, the VNC desktop, and an `rviz2` window on that desktop. Launch it from the GUI on the car or ssh into your car and run the commands:

```bash
cd ~/roboracer_ws
airfield project up record_map
```

Once the plan is up, connect to the car with the [TurboVNC viewer](../tools/vnc.md) at `<your car>:5909`. The plan's `rviz2` pane has RViz open there, loaded with `~/roboracer_ws/rviz2/navstack.rviz`: it shows the map as it is built, the laser scan, and the TF tree, with no panels to configure.

Teleoperate the car around the environment using the joystick. As you drive, watch in RViz how the SLAM algorithm builds the map in real time.

> NOTE: Drive slowly and steadily to ensure accurate mapping. Fast and sudden movements can lead to poor map quality. If you find that the map is not building well, you may need to adjust the parameters of the SLAM algorithm, which are located in `~/roboracer_ws/packages/av_navigation/av_navigation/config/slam.yaml`. That file is loaded from the *installed* copy of the package, not the source tree you edit, so a change needs `scripts/build av_navigation` and a relaunch before it takes effect (see [the configuration step below](#update-the-navstack-configuration)).


Once your map is complete, save it with `map_saver_cli`. That tool lives in the `av_navigation` container, so run it through airfield, and write it into the package's source tree (`$HOME/workspace/src/av_navigation` inside the container is `~/roboracer_ws/packages/av_navigation` on the car):

```bash
airfield package cmd av_navigation -- bash -lc 'ros2 run nav2_map_server map_saver_cli -f $HOME/workspace/src/av_navigation/av_navigation/maps/track'
```

Replace `track` with your desired map name. Run this from the plan's empty first pane, or from a second ssh session, while the `record_map` plan is still up, because `map_saver_cli` subscribes to the `/map` topic that SLAM Toolbox is publishing, and the topic disappears when you tear the plan down.

> `$HOME` is in single quotes so the *container's* shell expands it, not your host shell. The two are not always the same path.

Ensure your map is saved by checking the maps directory on the car for the generated `.pgm` and `.yaml` files:

```bash
ls ~/roboracer_ws/packages/av_navigation/av_navigation/maps/
gdc_3n.pgm  gdc_3n.yaml  home.pgm  home.yaml  track.pgm  track.yaml
```

Your new map is now in the source tree, but the navigation launch file loads maps from the installed share directory, so build the package to install it:

```bash
cd ~/roboracer_ws
scripts/build av_navigation
```

Then tear the mapping session down cleanly with `airfield project down`.

### 3. Configure and Run the Navigation Stack with AMCL

Now that you have built a map, you can use it for localization with AMCL. Before running the navigation stack, you need to update the configuration files with your calibrated parameters.

#### Update the Navstack Configuration

Update the main nav2 configuration file `~/roboracer_ws/packages/av_navigation/av_navigation/config/nav2.yaml` with your calibrated parameters. Specifically, update the following sections, using your calibrated turning radius value from the previous step, the default is set to `0.8`:

   > Hint: Use the minimum turning radius you measured during the Steering Gain Calibration step. If you did not record it, just use the default value of 0.8.

```yaml
controller_server:
  ros__parameters:
    FollowPath:
      AckermannConstraints:
        min_turning_r: 0.8

planner_server:
  ros__parameters:
    SmacPlannerHybrid:
      minimum_turning_radius: 0.8
```

Then update the `max_curvature` value, which is the inverse of the turning radius. It is set where the `twist_to_ackermann` node is created, in `~/roboracer_ws/packages/av_navigation/av_navigation/launch/navigation.launch.py`:

```py
    twist_to_ackermann_node = Node(
        package='av_navigation',
        executable='twist_to_ackermann',
        name='twist_to_ackermann_converter',
        output='screen',
        parameters=[{
            'input_topic': 'cmd_vel',  # Nav2 controller output
            'output_topic': '/ackermann_curvature_drive',  # VESC driver input
            'wheelbase': 0.324,  # meters, should match vesc.lua config
            'max_curvature': 1.25,  # 1/x = 1.25 (x is your minimum turning radius)
        }]
    )
```

!!! warning "Edit `navigation.launch.py`, not `twist_to_ackermann.launch.py`"
    The package also ships a standalone `twist_to_ackermann.launch.py` with its own `max_curvature` launch argument. The `navstack` plan does not use it; it runs `navigation.launch.py`, which creates the node directly with the parameters shown above. Editing the standalone launch file has no effect on the plan.

Both of these files are read from the installed copy of the package, not from the source tree you just edited, so build `av_navigation` to install your changes:

```bash
cd ~/roboracer_ws
scripts/build av_navigation
```

> Note: `nav2.yaml` also configures `collision_monitor` (`scan.min_height: -0.2`) to monitor `/scan` obstacles on the `z = 0.0` `base_link` LiDAR plane. If you tune `collision_monitor`, keep `min_height <= 0.0` so planar 2D scans are not filtered out.

> This is the same reason `car.lua` needed a copy into the shared build. Every airfield container mounts the one shared workspace at `~/workspace` and the launch files resolve `config/`, `maps/`, and their own paths through `get_package_share_directory`, which points into `~/workspace/install`. Source edits reach the running nodes only after a build.

#### Run the Navigation Stack with AMCL

Launch the `navstack` plan from a plain SSH shell (not inside an existing tmux session, so `MAP` reaches the panes; omit `MAP` to use the default `gdc_3n` map):

```bash
cd ~/roboracer_ws
MAP=track airfield project up navstack
```

Connect to the car with [TurboVNC](../tools/vnc.md) (`<your car>:5909`) to open RViz (`navstack.rviz`).

![TurboVNC Client](../img/turbo_vnc.png)

To help AMCL identify the car's position on the map, publish an initial pose estimate: click **2D Pose Estimate** in the RViz toolbar and click + drag on the map to set the car's position and heading.

![Initial Pose Estimate](../img/initial_pose.png)

Once you've selected the correct position and orientation, AMCL will begin localizing the car and updating its pose in RViz.

You've now localized the car!

#### Classical Navigation

Now that the car is localized, we can use the classical navigation stack to make the car move to a specific location on the map.

First, check the planned path and commands before enabling motion: set a desired goal pose by clicking the "2D Nav Goal" button in the toolbar and click + drag on the map. **Before** holding `R1`, inspect the planned path in RViz and watch `ut_automata gui` (or `ros2 topic echo /ackermann_curvature_drive --once`) to confirm the commanded velocity and curvature sign match the planned turn.

![Nav Goal](../img/goal_pose.png)

Once the commanded direction matches your prediction, hold the `R1` button on the PS4 Joystick to allow the car to move.

!!! success "Lab Notebook: Map, Videos & Behavior Observations"
    1. Include a screenshot of your saved SLAM map (`.pgm`/RViz view) and list the map filename and resolution.
    2. Record videos of the car navigating to goals **in front** of the car and **behind** the car. Observe and explain how Ackermann `min_turning_r` constraints and AMCL particle convergence affect front vs. behind goals.
    3. Include your `ut_automata gui` pre-actuation check confirming commanded velocity/curvature matched the planned path before holding `R1`.

When you are done, tear the session down cleanly with `airfield project down`.

## Follow-up Questions & Researcher's Challenge

Respond to the following questions in your `Tutorial 4` Lab Notebook tab:

1. Show your exact derivation connecting your measured `min_turning_radius` ($r_{\min}$) and wheelbase ($L = 0.324\text{ m}$) to `maxTurnRate` ($\text{atan}(L / r_{\min})$) and `max_curvature` ($1 / r_{\min}$).
2. Now that your car can localize and navigate to specific points on a pre-recorded map, how would you make the car navigate a closed racetrack autonomously using the classical navigation stack? Sketch a Python script (using `nav2_simple_commander` / `FollowWaypoints` or `NavigateToPose` actions) that cycles through ordered waypoints.
3. What issues did you encounter while configuring SLAM, AMCL, or Nav2 (including any `scripts/build av_navigation` rebuild gotchas), and how did you diagnose and resolve them?

**Researcher's Challenge (Optional):** Implement and run a multi-waypoint autonomous lap script (`nav2_simple_commander`) on your saved hallway/track map and record lap time variance across 3 consecutive laps as your **Classical Baseline**.
