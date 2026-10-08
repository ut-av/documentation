# Car Bring-Up

This page takes a new car's Jetson Orin Nano from a blank disk to a car that drives. There are two parts: flash JetPack onto the Orin, then run one setup script that does everything else.

!!! warning "These steps may have been completed for you"
    Prior to the FRI course, these steps have been completed for you, but are included here for completeness.

The setup script lives in the [ut-av/ot_orin_ros2](https://github.com/ut-av/ot_orin_ros2) repository, which is private to the course staff. You need access to it to set up a car.

## Names and addresses

Each car has a number, and its name comes from that number:

| | Car 1 | Car 20 |
|---|---|---|
| Car name, hostname and login account | `utav01` | `utav20` |
| WireGuard VPN address | `10.1.0.101` | `10.1.0.120` |

Cars set up before this naming use the account `orin` and hostnames like `orin07` (the examples in the tutorials), with the same VPN addresses.

## 1. Flash the Orin

Every car runs **JetPack 7.2.1**. The whole fleet has to be on the same version; see [JetPack version](#jetpack-version) for why.

### Prepare the flashing computer

Flashing needs an x86 computer running Ubuntu, with NVIDIA's SDK Manager.

1. Install SDK Manager:
    ```bash
    wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
    sudo dpkg -i cuda-keyring_1.1-1_all.deb
    sudo apt-get update
    sudo apt-get -y install sdkmanager
    ```
2. Install the tools the flash uses:
    ```bash
    sudo apt install -y python-is-python3 jq
    ```
3. Turn off the firewall, which blocks the flashing tools:
    ```bash
    sudo ufw disable
    ```
4. If you don't have an SSH key on this computer yet, make one with `ssh-keygen -t ed25519`. The setup script copies it to the car.
5. Clone the setup repository:
    ```bash
    git clone git@github.com:ut-av/ot_orin_ros2.git
    ```

### Flash

1. Put a jumper between the Orin's `FC_REC` and `GND` pins, which starts it in recovery mode.
2. Connect the Orin's USB-C port to the flashing computer.
3. Start SDK Manager: `sdkmanager &`
4. Insert the SD card or NVMe disk into the Orin, then plug in the Orin's round power plug.
5. Configure the flash in SDK Manager:
    - **Step 1:** target hardware *Jetson Orin Nano [8GB developer kit]*, **JetPack 7.2.1**, plus *DeepStream* and *GXF Runtime*.
    - **Step 2:** check every box, including *Jetson Platform Services*, and accept the terms.
    - **Step 3:** choose *Pre-Config*. The username is the car's name (`utav01` for car 1) and the password is the one the course staff use for the cars. Choose the storage, then click *Flash*.
6. When the flash finishes, the Orin boots. Log in on its desktop, then click *Continue* in SDK Manager so it installs JetPack's SDK components.
7. SDK Manager may stop here with an error such as "no internet connection", because the Orin isn't on a network yet. Put it on Wi-Fi over the USB-C cable, from the `ot_orin_ros2` folder on the flashing computer:
    ```bash
    ./scripts/remote_setup.sh utav01 -- --only system
    ```
    Then click *Retry* in SDK Manager, and *Finish and Exit* when it's done.
8. Remove the `FC_REC` jumper.

## 2. Run the setup script

`scripts/bootstrap.sh` sets up everything after the flash: the operating system, the desktop, the VPN, Docker, [airfield](../tools/airfield.md), the `roboracer_ws` code, the car's hardware, and the build.

Every step checks first and only changes what's missing or wrong, so it's safe to run on a new car, on a half-set-up car, or again later to repair one. The first run takes an hour or more, mostly for the build at the end.

### On the car

This works from any laptop, Windows included, for example through [VS Code](../tools/vscode.md) Remote-SSH. Run it inside [tmux](../tools/tmux.md), so that a dropped connection doesn't stop it:

```bash
ssh utav01@<car-ip>
git clone git@github.com:ut-av/ot_orin_ros2.git ~/ot_orin_ros2
tmux new -s setup
sudo ~/ot_orin_ros2/scripts/bootstrap.sh utav01
```

The repository is private, so the clone needs your GitHub access on the car: SSH agent forwarding (`ForwardAgent yes` for the car in your laptop's `~/.ssh/config`; see the [SSH guide](../tools/ssh.md)), or HTTPS with a token.

If you get disconnected, reconnect and run `tmux attach -t setup`.

### From a Linux or macOS laptop

`remote_setup.sh` copies the repository to the car and runs `bootstrap.sh` there. It works over the USB-C cable right after flashing, before the car is on any network. Run it from the `ot_orin_ros2` folder:

```bash
./scripts/remote_setup.sh utav01                  # over USB (192.168.55.1)
./scripts/remote_setup.sh utav01 10.1.0.101       # later, over the VPN
```

On Windows, use WSL or run it on the car as above.

### What it sets up

The script runs in stages, in this order:

| Stage | What it does |
|---|---|
| `system` | Hostname, Wi-Fi (`utexas-iot`), each network card on its own MAC address, DNS, clock sync, keeps JetPack at the flashed version, host packages, passwordless sudo, no crash pop-ups, fast SSH logins, a 16 GB swap file, the `MAXN_SUPER` power mode, `jetson_clocks` at boot, and the `dialout`/`i2c` groups. |
| `desktop` | Logs in automatically on the touchscreen, shows the car's name, IPs and load, adds the "UT Automata GUI" and "Shutdown" buttons, turns the screen upside down, and turns off screen lock and pop-ups. |
| `vpn` | The car's [WireGuard](../tools/wireguard.md) connection to robofleet, at the address that comes from its name. |
| `docker` | [Docker](../tools/docker.md), NVIDIA's container runtime (so containers can use the GPU and cameras), and the `docker` group. |
| `airfield` | [airfield](../tools/airfield.md), its dependency recipes, tab-completion, then `airfield doctor`. |
| `workspace` | Clones `~/roboracer_ws` and its ROS package repositories with their submodules, writes the [`.air` file](../tools/airfield.md#the-air-file), and checks every repository against GitHub. |
| `hardware` | The [Hokuyo lidar's network port](hokuyo_lidar.md#network-setup), the [game-controller driver](joystick.md#install-the-driver), the [camera connector](pi_camera.md#setup), and a check of the [device group numbers](../tools/airfield.md#device-groups) the containers use. It also looks for the lidar, the motor controller and a paired controller. |
| `build` | The car's [base image](../tools/airfield.md#the-base-image-and-jetpack), then `scripts/build` for the ROS packages. |

### Options

```
sudo ~/ot_orin_ros2/scripts/bootstrap.sh [<car-name>] [--check] [--only a,b] [--skip a,b] [--update] [--user NAME]
```

| Option | What it does |
|---|---|
| `<car-name>` | `utavXX` or `atXX`. Sets the hostname and the VPN address. You can leave it out when the hostname or the login account already has that form. |
| `--check` | Changes nothing. Runs every check and prints what would change. |
| `--only a,b` / `--skip a,b` | Runs only these stages, or all but these. |
| `--update` | Also brings airfield, its recipes, `~/roboracer_ws` and the ROS package repositories up to the newest commit of their branch, then rebuilds the ROS packages. A repository with uncommitted changes or commits of its own is left alone. |
| `--user NAME` | The car's login account. The default is the account that ran `sudo`. |

### Reading the output

The end of the output has up to four lists:

- **Steps that changed something.**
- **Reboot when it's convenient**, with the reason for each.
- **Still to do by hand:** things the script found but couldn't fix itself.
- **Once per car:** the jobs in [step 4](#4-finish-the-per-car-jobs).

Everything a real run prints is also saved on the car in `/var/log/ot_orin_ros2.log`. `/var` is a system folder, not part of `roboracer_ws`. To see the end of the last run:

```bash
tail -40 /var/log/ot_orin_ros2.log
```

or open it in VS Code with `code /var/log/ot_orin_ros2.log` and press `Ctrl+End`.

## 3. Reboot

If the power mode changed, reboot with the command the summary prints, for example:

```bash
sudo nvpmodel -m 2 --force
```

This switches to the new power mode and reboots in one go. A plain `sudo reboot` keeps the old power mode. Otherwise `sudo reboot` is fine. The reboot also applies the camera connector, auto-login and group changes.

## 4. Finish the per-car jobs

These need a person. The setup script lists them at the end of every run, leaving out the ones it can see are done: a paired controller, and a lidar and motor controller it found.

### Register the car on robofleet

The car's VPN connection is set up, but the robofleet server only accepts cars it knows. Send the course staff member who runs robofleet:

- the car's name,
- its VPN address (`10.1.0.1XX`),
- its WireGuard public key, from `sudo cat /etc/wireguard/wg-public.key` on the car.

The script prints the address and key at the end of its run. Every device on the VPN has its own key pair: the car's public key is not the one in your laptop's WireGuard app, and it's safe to send because the private half never leaves the car.

Once the car is registered, `sudo wg show` on the car lists a `latest handshake`, and you can reach it from your laptop at its VPN address.

### Pair each game controller

See [Pair a controller](joystick.md#pair-a-controller).

### Calibrate the driving

Follow [Car Calibration](../tutorials/navigation.md#1-car-calibration) in the Navigation tutorial. It measures the steering and speed values for this car and saves them in `~/roboracer_ws/packages/ut_automata/config/car.lua`. The [VESC page](vesc_motor_driver.md#configuration) explains what each value means.

### Check the lidar and motor controller

The Hokuyo lidar and the motor controller (VESC) run off the car's battery, so the setup itself doesn't need them. Run the long first setup on the Orin's wall power, then connect the battery, turn the car on, and run the script again with `--check`. Its `Lidar and motor controller` step should find:

- the lidar: an RPLIDAR C1 on USB, or a Hokuyo answering at `192.168.0.10`,
- the motor controller at `/dev/ttyACM0`.

A car with an RPLIDAR C1 usually needs its scan turned around; see [Scan direction](rplidar_c1.md#scan-direction). A Hokuyo needs nothing.

## 5. Check and launch

Run the setup script again with `--check`. It changes nothing, and every line should say `ok` apart from anything you still have to do by hand:

```bash
sudo ~/ot_orin_ros2/scripts/bootstrap.sh --check
```

Then launch the navigation stack:

```bash
cd ~/roboracer_ws
scripts/up
```

See [Airfield](../tools/airfield.md#launching-and-stopping) for what `scripts/up` starts and how to stop it.

## Keeping a car up to date

To bring a car's code up to the newest version and rebuild it:

```bash
sudo ~/ot_orin_ros2/scripts/bootstrap.sh --update
```

Code that's behind GitHub can fail to build, and a normal run warns when it finds some. `--update` never throws away work: a repository with uncommitted changes or commits that aren't on GitHub is left as it is, with a warning.

The script never switches the branch of a repository that already exists, because someone's work might be on it. It prints the command to switch instead.

## JetPack version

Every car runs JetPack 7.2.1 (Jetson Linux / L4T 39.2.1). The build makes a [base image](../tools/airfield.md#the-base-image-and-jetpack) that copies the car's exact L4T version, and `roboracer_ws`'s `airfield.yaml` names that one image, so the whole fleet has to match.

To check a car's version:

```bash
dpkg-query -W -f='${Version}\n' nvidia-l4t-core     # 39.2.1-...
```

The setup script holds the JetPack packages so `apt` never upgrades them. Don't run `sudo apt upgrade` to work around that: a newer point release no longer matches the base image.

## MAC addresses

Each car's network cards use their own MAC addresses, and nothing in the setup sets one. Older versions of the setup script made the Wi-Fi card claim another device's MAC address (spoofing). The `system` stage removes that setting if a car still has it. If a car then can't join `utexas-iot`, register its own Wi-Fi MAC address for the network rather than borrowing another device's.

## Troubleshooting

### The script stopped with an error

It prints `ERROR: command failed ... during: <step>`, then any to-dos it had noted before the failure. The first error message above that line says why, and everything is also in `/var/log/ot_orin_ros2.log`. If the failure is in the build and the run warned that code is behind GitHub, run again with `--update`.

### "Host key for ... has changed" after a reflash

Reflashing gives the car a new SSH identity, and your laptop remembers the old one for that address. If you're sure it's the car you just flashed, make your laptop forget the old one, then connect again and accept the new one:

```bash
ssh-keygen -R 10.1.0.101
```

### Reaching a car before it's registered on robofleet

A new car isn't on the VPN until it's [registered](#register-the-car-on-robofleet). Until then, reach it through a car that is: both cars are on the same Wi-Fi, so the registered one can see the new one. In your laptop's `~/.ssh/config`:

```
Host utav01
    HostName <utav01's Wi-Fi address>
    User utav01
    ProxyJump utav19
```

Once it's registered, change `HostName` to its VPN address and delete the `ProxyJump` line.

For other problems with a running car, see the [Troubleshooting Guide](troubleshooting.md).
