# Debugging Guide

When something breaks on the car, a lab machine, or in simulation, avoid guessing or blindly re-running commands. Follow this debugging loop:

1. **Observe the exact symptom** (copy the full terminal traceback or GUI state).
2. **Isolate the layer** (Network/VPN -> Airfield Container -> ROS 2 Topic/TF -> Algorithm/Model).
3. **Verify visually** using `ut_automata gui`, `rviz2`, or `ros2 topic hz` / `echo`.

Use the symptom table below before posting on **Ed Discussion** or Slack.

---

## Quick Symptom Index

| Symptom | Likely Layer | First Command / Fix |
|---|---|---|
| `ssh utavXX` hangs or times out | WireGuard VPN / Power | Check VPN tunnel; confirm car IP & battery power |
| `airfield project up` fails with stale container / VNC lock | Airfield / Display `:9` | `airfield project down --prune` or `scripts/down` |
| Camera pane says `Captured image is invalid or empty` | CSI Camera / L4T / `.air` | Tear down with `scripts/down`; check `nvarguscamerasrc` & `.air` |
| `/camera_0/image_rect` never publishes | Calibration / `.air` | Add `~/roboracer_ws/params` to `~/roboracer_ws/.air` |
| `Failed to find a free participant index for domain 0` | CycloneDDS / Network change | Wait 5s, `scripts/down`, or reboot car |
| VESC driver fails to open `/dev/ttyACM0` | Leftover container holding serial | `airfield project down --prune` |
| `VESC FIRMWARE OR CONFIGURATION DOES NOT MATCH UT-AV PARITY` | VESC FW / Config | `airfield project down`, then `~/roboracer_ws/scripts/vesc_provision.py --all` on host with battery connected |
| PS4 controller won't pair, shows `[NOT BONDED]`, or gives no input in teleop | Host Bluetooth / Airfield | `cd ~/roboracer_ws && airfield run joystick-status` (re-pair via `airfield run pair-joystick`, then restart plan) |
| `file not found in share directory of package` | Missing build after edit | `cd ~/roboracer_ws && scripts/build <package>` |
| `Using device: cpu` in `av_imitation` on lab machine | PyTorch recipe | Pull `roboracer_ws` (`dependencies/x86_64/torch.yaml`) & rebuild `av_imitation` |
| Disk quota exceeded in `$HOME` on UTCS lab machine | Home quota (`rosbags` / caches) | Store data under `/var/local/$USER/data` and point caches to `/scratch` |
| `Error creating MainPlayerWindow: No available video device` | Missing `DISPLAY` | Confirm `rl_ppo` VNC pane is up and run `export DISPLAY=:9` |

---

## 1. Connectivity, WireGuard & SSH

- **Cannot ping or SSH into `utavXX` (`10.1.0.1XX`):**
  1. Confirm your WireGuard tunnel is active and the handshake timestamp is updating.
  2. Verify the car is powered on and connected to Wi-Fi (check the IP displayed on the car's HDMI touchscreen).
  3. Confirm your SSH public key was registered during onboarding (`ssh -v utavXX` shows which key is offered).

## 2. Airfield Containers, Plans & Stale Locks

- **Always tear down with `airfield project down` (or `scripts/down`), not by closing tmux.** Closing tmux leaves containers running in the background holding `/dev/ttyACM0` (VESC), `/dev/video*` (camera), and display `:9`.
- **Recovering after a crash or battery pull:**

  ```bash
  cd ~/roboracer_ws
  airfield project down --prune
  ```

- **Code edits don't take effect:** Launch files and configs (`car.lua`, `nav2.yaml`, `navigation.launch.py`, saved maps) are read from `~/roboracer_ws/.airfield/workspace/install/`. Rebuild the edited package:

  ```bash
  cd ~/roboracer_ws
  scripts/build <package_name>
  ```

- **Environment variable ignored (`MAP=...`, `SENSOR_ID=...`, `EXPERIMENT=...`):** Never run `airfield project up` from *inside* an existing tmux session, because tmux panes inherit environment variables from the tmux server. Exit tmux (or run `airfield project down`) and launch from a plain SSH shell.
- **Updating outdated Airfield or recipes:**

  ```bash
  cd ~/roboracer_ws
  airfield run update              # or: airfield run update -- --check
  ```

  Or manually:

  ```bash
  airfield system update --force
  airfield package dependencies pull
  ```

## 3. Display, TurboVNC & RViz

- **TurboVNC asks for a password or fails to connect on `:5909`:** See [VNC Troubleshooting](vnc.md#troubleshooting), ensure the plan's `vnc` pane is running, and clear stale locks with `scripts/down` then `scripts/up <plan>`.
- **On-car GUI (`ut_automata gui`) fails to open on `:0`:** Check `~/roboracer_ws/.air` contains `/tmp/.X11-unix` and `/run/user/$UID/gdm` (keep `$UID` literally, do not hardcode a UID number).

## 4. ROS 2 Graph, Sensors & Computational Geometry

- **Check whether topics are alive and at the expected rate:**

  ```bash
  cd ~/roboracer_ws
  airfield package shell ut_automata
  ros2 topic list
  ros2 topic hz /scan                   # expect ~40 Hz
  ros2 topic hz /camera_0/image_raw     # expect ~30 Hz
  ros2 topic echo /ackermann_curvature_drive --once
  ```

- **Check the TF Tree:**

  ```bash
  ros2 run tf2_tools view_frames
  ros2 run tf2_ros tf2_echo base_link camera_frame
  ```

- **LiDAR points miss doorway/object edges in RViz (`/camera_0/image_rect`):**
  - If straight lines near image edges are still curved → intrinsic `calibration.txt` missing or mounted wrong (`grep params ~/roboracer_ws/.air`).
  - If straight lines are rectified but all LiDAR dots shift uniformly left/right -> physical LiDAR yaw rotation or loose sensor mount (`av_description/urdf/roboracer.urdf.xml`). Ask a peer mentor to inspect the mount.

## 5. VESC, Calibration & Safe Actuation

- **Car does not move when holding `R1`:**
  1. Check the top **motor enable switch** is UP (ON).
  2. Check `ut_automata gui`: are all status boxes green? Are velocity & curvature non-zero?
  3. Remember the **0.5 s safety watchdog**: if your node publishes slower than ~2 Hz or stops publishing, the VESC auto-stops.
- **Car drifts left/right when commanded straight:** Tap the PS4 D-pad left/right to trim `steering_angle_to_servo_offset`, then copy the updated value from `.airfield/workspace/install/ut_automata/share/ut_automata/config/car.lua` back into `packages/ut_automata/config/car.lua` and run `scripts/build ut_automata`.
- **PS4 controller not detected or unresponsive:** Run `cd ~/roboracer_ws && airfield run joystick-status` on the host to verify bonding and the `/dev/input/js*` node; re-pair with `airfield run pair-joystick` if needed, and restart the plan if the controller was paired after launch (see [Joystick](../hardware/joystick.md#check-status-and-debug)).

## 6. Lab-Machine GPU Training, Disk Quotas & Simulator

- **UTCS `$HOME` disk quota exceeded when copying rosbags (`Tutorial 5`):** Store bags and datasets in local scratch instead of `$HOME`, and mount it via `.air`:

  ```bash
  mkdir -p /var/local/$USER/data
  # Ensure ~/roboracer_ws/.air mounts /var/local/$USER/data or symlink ~/roboracer_ws/data -> /var/local/$USER/data
  ```

- **`nvidia-smi` shows no free GPU memory or `CUDA out of memory`:** Check `nvidia-smi` (lab machine) or `jtop` (Orin) for leftover processes; lower `--batch-size` if needed.
- **Simulator (`rl_ppo`) fails with `No available video device`:** Ensure `rl_ppo` is running (`airfield project up rl_ppo`) and run `export DISPLAY=:9` inside `airfield package shell simulator`.

## 7. Getting Help Effectively on Ed Discussion

When asking a question on **Ed Discussion**, always include:
1. Which tutorial/step you are on and whether you are on the **car**, **lab machine**, or **laptop**.
2. The exact command you ran.
3. The full terminal error/traceback (copied as text, not a blurry phone photo) + what you already tried from this runbook.
