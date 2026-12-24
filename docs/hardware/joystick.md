# PS4 Controller Setup

A [PS4 Joystick](https://amzn.to/42YEBOb) is used for car control and teleoperation. Most of the fleet's controllers are AceGamer clones that identify themselves as Sony DualShock 4s, and some cars have genuine Sony DualShock 4 controllers. This guide describes how to set up both to work with the car.

Everything here runs on the car itself (over SSH or on its touchscreen), not inside a container.

## Install the driver

> This only needs to be done once per car. The [setup script](car_bringup.md) does it.

JetPack's kernel leaves out Linux's PlayStation controller driver. Without it, the controllers get the wrong button mapping, report no battery level, and the clones won't pair over Bluetooth at all. `roboracer_ws` builds the driver from source and keeps it installed across reboots and kernel updates:

```bash
cd ~/roboracer_ws
airfield run install-ds4-driver
```

`~/roboracer_ws/scripts/install_ds4_driver.sh` runs the same script from any directory (requires `sudo` and installs `hid-playstation` via DKMS).

## Pair a controller

> This only needs to be done once per car and controller combination. *(Leaving a PS4 controller plugged in over USB also works directly without Bluetooth pairing.)*

Run the pairing command on the car (in a plain SSH shell, not inside a container) and follow the prompts:

```bash
cd ~/roboracer_ws
airfield run pair-joystick
```

The script first checks host `bluetoothctl` and confirms the `hid_playstation` kernel module is loaded, then walks through:

1. **Plug the controller in via USB** (runs the required activation handshake for PS4 clones and automatically detects your controller's MAC). If you already know an activated controller's MAC, you can also run `~/roboracer_ws/scripts/bluetooth_controller_manager.sh pair <MAC>`.
2. **Unplug the USB cable** when prompted. If the controller is already bonded (`Bonded: yes`), connected, and has an active `/dev/input/js*` device, the script detects that and exits immediately without re-pairing.
3. **Hold Share + PS (~5 s)** until the light bar flashes in quick double blinks. The script enables Bluetooth pairable mode, scans, trusts, pairs, and verifies both `Paired: yes` and `Bonded: yes` (retrying once if bonding did not finish; keep the light bar double-flashing until it completes). It then connects, waits for `/dev/input/js*`, and reports the battery level.

> **Wait for the final `Success!` summary after `Pairing successful`.** Do not press `Ctrl-C` early while the script finishes trusting, connecting, and verifying `/dev/input/js*`. (If you want to cancel during scanning, `Ctrl-C` stops scanning cleanly.)

From then on, pressing the **PS** button alone reconnects the controller. It shows up as `/dev/input/js*` whether it's connected by Bluetooth or by cable. If an Airfield plan is already running, restart it so the new controller is picked up:

```bash
airfield project down && airfield project up <plan>
```

??? note "Manual pairing with bluetoothctl"
    1. Plug the controller into the car with a USB cable to run the clone activation handshake and note its MAC address:
        ```bash
        ls /sys/class/power_supply/        # ps-controller-battery-<MAC>
        ```
    2. Unplug the cable. Start `bluetoothctl` and turn scanning on:
        ```bash
        bluetoothctl
        ```
        ```
        [bluetooth]# scan on
        ```
    3. Hold the **Share** and **PS** buttons for about 5 seconds, until the light bar flashes in quick double blinks. Within a few seconds a line with the controller's address appears:
        ```
        [NEW] Device <MAC> Wireless Controller
        ```
    4. Pair, trust and connect it while it's still flashing, then leave `bluetoothctl`:
        ```
        [bluetooth]# pair <MAC>
        [bluetooth]# trust <MAC>
        [bluetooth]# connect <MAC>
        [bluetooth]# scan off
        [bluetooth]# quit
        ```
        After the first couple of characters of an address, Tab fills in the rest. `pair` ends with `Pairing successful` and `connect` with `Connection successful`, and the light bar stops flashing. Keep the scan on until then: `pair` can only find a controller the scan has just seen.

        `bluetoothctl` also prints a line like `Controller CC:47:40:...`. That's the car's own Bluetooth, not the game controller, so don't pair with that address. Lines about other devices nearby, such as phones and badges, are normal.

??? note "Pairing from the touchscreen instead of steps 2 to 4"
    After step 1 and holding **Share** and **PS** until the light bar flashes, you can also pair from the car's Bluetooth settings. Plug a keyboard into the car, press the Windows key, and search for "Bluetooth".

    Look for the controller in the list of available devices:

    ![Bluetooth Settings Disconnected Joystick](../img/bluetooth_1.jpg)

    Select the Wireless Controller and click pair:

    ![Bluetooth Settings Connected Joystick](../img/bluetooth_2.jpg)

Things that are easy to get wrong:

- **PS alone never starts pairing.** On a controller that hasn't been paired, it blinks for a few seconds while it looks for a known car, then turns off. That's normal and says nothing about the battery. Pairing needs **Share + PS** held for about 5 seconds.
- **The USB step is required for the clones**, and does nothing on a car without the driver.
- Battery level, with the controller connected either way: `cat /sys/class/power_supply/ps-controller-battery-*/capacity`
- To check connected controllers, bonding state, and the active `/dev/input/js*` device (plus list, unpair, and reset), see [Check status and debug](#check-status-and-debug).

## Driving with the controller

The controller drives the car whenever the teleop or navigation plan is running, for example `airfield project up teleop` (see [Intro to Car Hardware](../tutorials/intro_car_hardware.md#7-run-teleoperation-via-ssh)). The joystick and the VESC driver each run in their own pane.

| Control | What it does |
|---|---|
| Hold **L1** | Drive with the controller. Let go and the car stops. |
| Left stick, left/right | Steering |
| Right stick, up/down | Speed |
| **L2** pressed all the way, while holding L1 | Turbo: a higher top speed |
| Hold **R1** | Let the autonomy stack drive. Let go and the car stops. |
| Press **R2** | Let the autonomy stack drive without holding a button. Any other button or stick stops the car. |
| D-pad left/right | Trim the steering center, saved to the car's `car.lua` |
| D-pad up/down | Trim the speed offset, saved to the car's `car.lua` |

### Stick layout

`joystick_mode` in `~/roboracer_ws/packages/ut_automata/config/joystick.lua` picks which sticks steer and drive:

- `"both"` (default): left stick left/right steers, right stick up/down drives.
- `"left"`: the left stick does both.
- `"right"`: the right stick does both.

```lua
joystick_mode = "left";  -- or "right" or "both"
```

## Check status and debug

Run the status command on the car (in a plain SSH shell, not inside a container):

```bash
cd ~/roboracer_ws
airfield run joystick-status
```

It reports:

- **Connected Bluetooth devices** (`<MAC> - <Name>`).
- **Bonding warnings:** any controller that connected without saving a LinkKey is flagged as `[NOT BONDED - re-run 'airfield run pair-joystick']`. Unbonded controllers will not reconnect when you press **PS** alone.
- **Active joystick device node:** `Joystick device: /dev/input/js1 (Wireless Controller)` or `(none)`. It automatically filters out the touchscreen (`ILITEK`), mice, keyboards, and trackpads.

For additional Bluetooth management tasks, call `~/roboracer_ws/scripts/bluetooth_controller_manager.sh` directly:

| Command | What it does |
|---|---|
| `airfield run pair-joystick` (`bluetooth_controller_manager.sh pair [MAC]`) | Interactive USB-to-Bluetooth pairing workflow |
| `airfield run joystick-status` (`bluetooth_controller_manager.sh connected`) | Connected Bluetooth devices, bonding check, and active `/dev/input/js*` node |
| `bluetooth_controller_manager.sh list` | List all paired Bluetooth devices (`[CONNECTED]` vs `[paired]`) |
| `bluetooth_controller_manager.sh unpair` | Remove all paired controllers from `bluetoothctl` |
| `bluetooth_controller_manager.sh reset` | Clear saved controller binding and unpair all controllers for a clean re-pair |

## Troubleshooting

### Controller shows `[NOT BONDED]` or will not reconnect with `PS`

If `airfield run joystick-status` flags the controller with `[NOT BONDED - re-run 'airfield run pair-joystick']`, the Bluetooth LinkKey was not saved during pairing, so pressing **PS** alone will not reconnect it.

1. Re-run `cd ~/roboracer_ws && airfield run pair-joystick`.
2. Keep the light bar double-flashing until the final `Success!` summary prints.
3. If Bluetooth state appears stuck, clear it first with `~/roboracer_ws/scripts/bluetooth_controller_manager.sh reset`, then pair again.

### Bluetooth is connected, but `Joystick device: (none)`

1. Confirm the `hid_playstation` kernel driver is loaded:

    ```bash
    grep hid_playstation /proc/modules
    ```

    If nothing is printed, install and load it on the host:

    ```bash
    cd ~/roboracer_ws
    airfield run install-ds4-driver
    ```

2. Check recent Bluetooth logs and re-run pairing:

    ```bash
    journalctl -u bluetooth -n 30
    cd ~/roboracer_ws && airfield run pair-joystick
    ```

### The wrong device is used as the joystick

The car's touchscreen can also appear as `/dev/input/js0`. Run `airfield run joystick-status` to see which `/dev/input/js*` device belongs to the controller. If the joystick pane reads the wrong device, change `joystick_port="/dev/input/js0"` to `joystick_port="/dev/input/js1"` in `joystick.lua`.

### The controller isn't found when the plan starts

`ros2 run ut_automata joystick` runs inside an Airfield container, which **cannot** pair Bluetooth controllers via the host's `bluetoothctl` daemon (and on older Airfield/Docker setups without cgroup `/dev/input` hot-plugging, newly connected devices do not appear inside an already running container).

1. Connect and pair the controller in a plain SSH shell on the car using `cd ~/roboracer_ws && airfield run pair-joystick` (see [Pair a controller](#pair-a-controller), or plug it in via USB).
2. Confirm the controller is bonded and a device node (usually `/dev/input/js1`, since `/dev/input/js0` is the touchscreen) appeared on the host:

    ```bash
    cd ~/roboracer_ws && airfield run joystick-status
    ls -l /dev/input/js*
    ```

3. Restart the Airfield plan so the new controller is picked up:

    ```bash
    airfield project down
    airfield project up <plan>
    ```
