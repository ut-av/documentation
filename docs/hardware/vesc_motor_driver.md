# VESC Motor Driver

The VESC (Vedder Electronic Speed Controller) motor driver is an open-source electronic speed controller designed for electric vehicles, including electric skateboards, bikes, and cars. The VESC is used instead of a traditional motor controller due to its ability to stop the motor when no command is received, enhancing safety.

The VESC is mounted on the bottom side of the main car board and is responsible for controlling the car's motor and steering servo.

![VESC Motor Driver](../img/vesc.jpg)

The VESC connects to the 3-phase brushless DC motor via three thick wires, which provide the necessary power and control signals to drive the motor.

![VESC Motor Connections](../img/vesc_motor.jpg)

In our implementation the VESC is responsible for translating control signals from the vehicle's main computer into precise motor control. It also controls the servo motor that transforms steering commands into physical steering actions. Importantly, the VESC stops the motor when no command is received, ensuring safety.

## Configuration

The VESC driver reads its settings from two files in `~/roboracer_ws/packages/ut_automata/config/`:

- `vesc.lua` holds the defaults, shared by every car and kept in git.
- `car.lua` holds this car's own values, and isn't in git. The driver creates it the first time it runs, with the car's name. Anything set in `car.lua` takes the place of the same setting in `vesc.lua`.

[Car Calibration](../tutorials/navigation.md#1-car-calibration) measures the steering and speed values and writes them to `car.lua`, and the controller's D-pad trims them (see [Joystick](joystick.md#driving-with-the-controller)). Restart the VESC driver's pane after changing a file by hand.

| Setting | Default | What it depends on |
|---|---|---|
| `speed_to_erpm_gain` | `5356` | The motor and gearing (Arrma 3800, 17T pinion, P48 T83 spur) |
| `speed_to_erpm_offset` | `180` | The motor, usually 160 to 200 |
| `steering_angle_to_servo_gain` | `-0.9015` | The steering servo and linkage |
| `steering_angle_to_servo_offset` | `0.5` | The servo's center, usually 0.4 to 0.6 |
| `servo_min` / `servo_max` | `0.05` / `0.95` | How far the servo can travel |
| `max_steering_angle` | `0.425` rad | The steering geometry |
| `wheelbase` | `0.324` m | The chassis |
| `joystick_normal_speed` / `joystick_turbo_speed` | `1.0` / `2.0` m/s | Top speed when driving with the controller, without and with turbo |
| `serial_port` | `/dev/ttyACM0` | Which USB device the VESC appears as. It can change if other USB serial devices are plugged in. |
| `i2c_bus_number` | `7` | The [IMU](mpu6050_imu.md)'s bus |
| `fuse_imu` | `false` | Set to `true` to combine the IMU with the wheel odometry |
| `imu_up_axis` | `"auto"` | Which of the IMU chip's axes points up; `"auto"` finds it from gravity at startup. See [IMU](mpu6050_imu.md#software). |
| `calibrate_imu` | `true` | Measure the gyro's zero offset at startup, and again whenever the car stands still |

If `serial_port` changes, also change the device in `packages/ut_automata/airfield.yaml` so the container can reach it; see [Device groups](../tools/airfield.md#device-groups).

## Firmware and configuration parity

Every hardware plan (`teleop`, `navstack`, `car_calibration`, `record_map`, `record_sensors`, and `imitation_inference`) automatically runs `$HOME/roboracer_ws/params/vesc/vesc_provision.py --check --bringup` before starting `vesc_driver`. It verifies that the connected VESC runs firmware `3.62` (hardware `410`, `411`, or `412`) and matches the pinned `mcconf`/`appconf` blobs in `~/roboracer_ws/params/vesc/hw410_fw3.62/` (ignoring each car's `controller_id` byte). If the VESC is absent or unpowered, the check logs a warning and lets the pane continue; if it detects a firmware or configuration mismatch, it prints an error banner and stops `vesc_driver` from starting.

To run a read-only parity check from the car host (outside containers):

```bash
~/roboracer_ws/scripts/vesc_provision.py --check
```

To flash firmware `3.62` and apply the parity configuration blobs on a mismatched VESC:

1. Stop any running Airfield plan (`airfield project down`).
2. With a charged battery connected (minimum `9.5 V` guard), run on the car host outside containers:

    ```bash
    ~/roboracer_ws/scripts/vesc_provision.py --all
    ```

The script backs up the existing VESC state to `~/vesc_backups/<host>_<timestamp>/` before writing. **Do not disconnect battery power** for ~15 seconds while the VESC bootloader finishes flashing firmware.
