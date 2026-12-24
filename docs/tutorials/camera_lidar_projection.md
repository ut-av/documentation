# Tutorial 3: Camera Calibration and Lidar Projection

- **Lab Notebook:** Document all deliverables in your **individual** Google Doc Lab Notebook under a dedicated **`Tutorial 3`** tab.

In this tutorial, you will calibrate the onboard camera, undistort captured imagery, and overlay lidar points onto the rectified view. The calibration lets you fuse vision and range data for perception tasks like obstacle detection.

## Background

Camera calibration has two parts, intrinsic calibration and extrinsic calibration. Intrinsic calibration is the process of estimating the parameters of the camera matrix. The camera matrix includes focal length, optical center, and distortion coefficients.
This information is essential for correcting image distortion.
The second part, extrinsic calibration is the process of identifying the relative positions of sensors in order to accurately fuse information from those sensors.
In this tutorial, we will map 3D points from the [Hokuyo LIDAR](../hardware/hokuyo_lidar.md), into the camera's image plane.

## Prerequisites

- Completed [Intro to Car Hardware and Sensor Bring-Up](intro_car_hardware.md)
- The workspace built on the car with `scripts/build`, as described in that tutorial. Both sessions in this tutorial are airfield plans, and their panes launch from that shared build.

## Learning Objectives

- Students can process and combine data from the camera and laser scanner
- Capture a calibration dataset
- Compute intrinsic and distortion coefficients for the camera
- Generate undistorted images using ROS 2 image pipelines
- Transform lidar points into the camera optical frame using known extrinsics
- Launch, inspect, and tear down the `camera_calibration` and `teleop` airfield plans

## Deliverables

- Camera calibration files saved under `~/roboracer_ws/params/cameras/`
- A video of the live visualization of projected lidar points overlaid on rectified images

## Tutorial Steps

> Note that calibration should be performed at the resolution the camera is used. By default, the camera is set to use the resolution `320x240`. If you choose to run the camera at a different resolution, recalibrate at the new resolution.

### 1. Prepare the Calibration Board

1. Download the 8×6 checkerboard with 25 mm squares: [Checkerboard-A4-25mm-8x6.pdf](https://markhedleyjones.com/media/calibration-checkerboard-collection/Checkerboard-A4-25mm-8x6.pdf). If you generate a custom target, ensure the dimensions match the `--size 8x6 --square 0.025` arguments passed to the calibrator in `~/roboracer_ws/plans/camera_calibration.yaml`.
2. Print at 100% scale and secure the sheet to a rigid, flat surface such as a book or clipboard so it stays perfectly planar during data collection.

![Checkerboard Calibration Target](../img/checkerboard_calibration_target.jpg)

### 2. Launch the Calibration Session

The `camera_calibration` plan starts the VNC desktop (display `:9`), the camera node (`/camera_0/image_raw`), and the calibration GUI.

1. Power on the car and confirm the camera is connected to the desired Orin `cam0` port.
    ![CAM0](../img/pi_camera_cam0.jpg)
2. From a plain SSH shell (not inside an existing tmux session, so `SENSOR_ID` reaches the panes), launch the calibration plan:

    ```bash
    cd ~/roboracer_ws
    SENSOR_ID=0 airfield project up camera_calibration
    ```

    Use `SENSOR_ID=0` for `CAM0` or `SENSOR_ID=1` for `CAM1`. Wait ~15 seconds for the VNC desktop and camera node to initialize.

### 3. Collect Calibration Views

Connect to the car using [TurboVNC](../tools/vnc.md), at `<your car>:5909`. The plan's `vnc` pane is already serving that display, so there is no VNC server to start by hand. You should see the camera calibration GUI running:

![Calibration GUI](../img/calibration_gui.png)

> If no GUI appears, look at the calibrator pane. It waits for display `:9` before starting, so it sits silently until the `vnc` pane has the display up, and it keeps waiting if a previous session left a dead display behind. If it is stuck there, or it exited with an error about connecting to display `:9`, tear down with `airfield project down` (add `--prune` if containers were left running after a crash or power loss) and launch the plan again.

1. Watch the calibration GUI and move the checkerboard across the field of view. You'll see the rainbow overlay on the checkerboard when it is being detected.
    ![Calibration Detected](../img/calibration_detected.png)
2. Tilt the board, vary its distance, and reach all image corners. The calibration tool only collects data when the checkerboard is detected. If you do not see the rainbow overlay, move the checkerboard closer to the camera or tilt it until it is detected.
    ![Calibration Not Ready](../img/calibration_not_detected.png)

    The progress bars above the **Calibrate** button will turn green once enough diverse samples are captured.
3. Once all the indicators turn green, stop moving the board and proceed to the next step.
    ![Calibration Done](../img/calibration_ready.png)

> Tip: Due to the position of the camera relative to the screen on the car, this step is best conducted with one team member holding and moving the calibration board while another team member monitors the calibration GUI and directs the person with the calibration board.

### 4. Compute and Persist Intrinsics

1. Click **Calibrate** and wait several minutes for the solver to finish. When the calibration is complete, you'll see output like:

    ```
    mono pinhole calibration...
    D = [0.10166465392228333, -0.1535165177627402, 0.022056182296122145, -0.005469796503365781, 0.0]
    K = [302.2040787524777, 0.0, 157.2380561691573, 0.0, 404.0513407332305, 158.10543185171142, 0.0, 0.0, 1.0]
    R = [1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]
    P = [308.6962585449219, 0.0, 155.39091561775058, 0.0, 0.0, 407.4623718261719, 161.38296729964168, 0.0, 0.0, 0.0, 1.0, 0.0]
    ```

    Click **Save** to persist the calibration results, you'll see output such as `('Wrote calibration data to', '/tmp/calibrationdata.tar.gz')`, which is where the calibration data will be saved.

    > That tarball is written inside the calibrator pane's container, not onto the car's filesystem, and airfield removes the container when the plan comes down. The numbers printed in the pane are what you need, so copy them out before tearing the session down. If you do want the tarball itself, copy it while the session is still running: `docker cp "$(docker ps -q --filter ancestor=airfield-pkg-ut_automata:latest | head -1)":/tmp/calibrationdata.tar.gz ~/`.

2. When the results appear, copy the reported matrices directly into `~/roboracer_ws/params/cameras/0/calibration.txt` (or `.../1/` for CAM1) **on the car itself**, from your ssh shell. You will probably have to create this file. A representative output looks like:

    ```
    D = [0.10166465392228333, -0.1535165177627402, 0.022056182296122145, -0.005469796503365781, 0.0]
    K = [302.2040787524777, 0.0, 157.2380561691573, 0.0, 404.0513407332305, 158.10543185171142, 0.0, 0.0, 1.0]
    R = [1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]
    P = [308.6962585449219, 0.0, 155.39091561775058, 0.0, 0.0, 407.4623718261719, 161.38296729964168, 0.0, 0.0, 0.0, 1.0, 0.0]
    ```

    > Hint: Use `vim ~/roboracer_ws/params/cameras/0/calibration.txt` to create and edit the file.

3. Tear down the calibration session cleanly (`airfield project down`) so the camera device is released.
4. Confirm `~/roboracer_ws/.air` mounts `~/roboracer_ws/params` so the camera container can read `calibration.txt` on the next launch (otherwise `/camera_0/image_rect` will not publish — see [The `.air` file](../tools/airfield.md#the-air-file)):

    ```bash
    grep params ~/roboracer_ws/.air
    ```

    If that prints nothing, add `- ~/roboracer_ws/params` under `mounts:` in `~/roboracer_ws/.air`. The camera reads `calibration.txt` at startup, so it takes effect when you launch `teleop` in Step 8.

### 5. Calibrate Additional Cameras

If you have a second camera, repeat steps 2-4 with `SENSOR_ID=1` and save the output under `~/roboracer_ws/params/cameras/1/calibration.txt`. Make sure the first session is fully down before relaunching, so the new `SENSOR_ID` reaches the panes:

```bash
airfield project down
SENSOR_ID=1 airfield project up camera_calibration
```

> Check the camera pane after it launches: `mono_processor` prints the capture pipeline it opened, which starts with `nvarguscamerasrc sensor-id=`. If that reads `sensor-id=0` when you asked for camera 1, the environment did not reach the pane (see the tip in step 2).

### 6. Camera and Lidar Extrinsics

Now that you've completed intrinsic calibration, we review the extrinsic calibration (the rigid-body transform between the lidar and camera frames). Because the LiDAR and camera are rigidly mounted to the chassis, this relationship is published as a [static transform](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Tf2.html) in ROS 2.

The extrinsic transform is specified in the [robot description package (`av_description`)](https://github.com/ut-av/av_description/blob/master/urdf/roboracer.urdf.xml#L93-L97) as the `camera_connect` joint between `base_link` and `camera_frame` (`mono_processor` defaults `frame_id` to `camera_frame` when `sensor_id:=0`, and `camera_<sensor_id>_frame` for additional cameras unless overridden via `-p frame_id:=...`).

`av_description` runs automatically in the `teleop` and `navstack` plans. To run it standalone:

```bash
airfield package cmd av_description -- ros2 launch av_description description.launch.py
```

### 7. Physical Sensor Mount & Extrinsic Yaw Sanity Check

Even with an exact URDF extrinsic transform (`camera_connect` in `av_description`), real robots experience physical wear: loose screws or bumped brackets can introduce a few degrees of **yaw** or **pitch** error on the LiDAR or camera mount. Before trusting sensor fusion:

1. Visually inspect the Hokuyo LiDAR and CSI camera bracket on your chassis to confirm both sit squarely and screws are snug.
2. In Step 8 (`Lidar on camera` in RViz), point the car straight at a distinct vertical feature such as a hallway corner or doorframe ~2 meters away.
3. Verify that the `/scan` range inflection (the corner in the laser scan) aligns horizontally with the visual doorframe in `/camera_0/image_rect`. If straight walls near the edges of the image still look curved, re-check your **intrinsic** `D` vector and `.air` mount; if straight lines are crisp but *all* LiDAR points are shifted uniformly left or right, you have an **extrinsic/mount yaw offset** (note this in your Lab Notebook and ask a peer mentor before altering hardware).

### 8. Project Lidar into the Image

1. Launch the `teleop` plan to start the camera (now loading `params/cameras/0/calibration.txt`), lidar, robot description, teleop nodes, and RViz:

    ```bash
    cd ~/roboracer_ws
    airfield project up teleop
    ```

    > If the camera pane logs `proceeding without rectification`, confirm `~/roboracer_ws/params` is in `~/roboracer_ws/.air` (Step 4).

2. Connect to the car with the [TurboVNC viewer](../tools/vnc.md) at `<your car>:5909`. RViz is already open there.
3. In RViz's **Displays** panel, tick the **Lidar on camera** display. A new panel opens with the rectified camera image (`/camera_0/image_rect`) and projected lidar points overlaid on top.
    - Compare it with the raw image in the **Image** panel: straight edges near the corners are undistorted.
    - To make the points easier to see, expand the **LaserScan** display and increase **Size (m)**.
    - To resize the panel, drag its edge or double-click its title bar to float it.
    ![LiDAR points drawn on the camera image in RViz](../img/rviz_lidar_on_camera.png)
4. When you are done, tear the session down cleanly with `airfield project down`.

!!! success "Lab Notebook: Calibration, Projection & Visual Diagnosis"
    1. Paste your saved `~/roboracer_ws/params/cameras/0/calibration.txt` matrices (`K`, `D`, `R`, `P`) and the output of `grep params ~/roboracer_ws/.air`.
    2. Include a screenshot and short video showing the projected `/scan` lidar points overlaid on `/camera_0/image_rect` in RViz titled **"Lidar Points Projected onto Camera Image"**.
    3. **Short Explanation:** Explain in 3-4 sentences the physical meaning of `K`, `D`, and `[R | t]` in $P = K[R \mid t]$, and diagnose whether any remaining misalignment you saw came from lens distortion, calibration view coverage, or LiDAR mount yaw.

    **Researcher's Challenge (Optional):** Place a flat cardboard box at `1.0 m`, `2.0 m`, and `4.0 m` in front of the car, measure the horizontal pixel offset between the box edge and projected LiDAR edge at each distance, and report whether pixel error grows or shrinks with range (and why).
