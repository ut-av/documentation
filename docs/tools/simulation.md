# Simulation Tools

Simulation is useful for testing and validating models in a controlled environment. It can also be used for training learned models. This document provides setup instructions for the [Autonomous Driving Simulator](https://github.com/ut-av/simulator). It also allows you to run ROS2 on your computer for testing. A further advantage of setting up the simulator is to enable you to connect from RVIZ on your local computer to the car.

## Setup

The simulator is a Unity game built for **x86_64 Linux**, so it runs on a lab machine or a Linux desktop, not on the car. It doesn't run on an Apple Silicon Mac either, even under Docker's x86 emulation: the game's Mono runtime crashes at startup. Use a machine with an NVIDIA GPU if you plan to train policies on it, as in the [Reinforcement Learning](../tutorials/reinforcement_learning.md) tutorial.

The simulator is a package of the `roboracer_ws` [airfield](airfield.md) project, `packages/simulator`. Its image has its own x86_64 base image, [uv](https://docs.astral.sh/uv/) for the Python dependencies, and the [TurboVNC server](vnc.md) that graphical programs draw on.

1. Set up airfield and the workspace on the machine, following [Setting up another machine](airfield.md#setting-up-another-machine) up to and including `airfield subpackages checkout`. That clones the simulator into `~/roboracer_ws/packages/simulator`. Skip the Jetson base image step.

2. To give the containers the GPU, install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), then add this line to your `~/.bashrc` and open a new terminal:

    ```bash
    export AIRFIELD_TORCH_INSTALL_TARGET=gpu
    ```

    > Off the Jetson, airfield only passes the GPU into a container when this is set. Without it, training still runs, but on the CPU, and much more slowly.

    !!! tip "UTCS Linux workstations (`nuummite`, `special-k`, ...)"
        On UTCS lab machines, set `AIRFIELD_CONTAINER_ENGINE=apptainer` and place `APPTAINER_TMPDIR`/`APPTAINER_CACHEDIR` in `/var/local` (avoiding `/usr/bin/docker` Podman wrappers and NFS `$HOME`). See [UTCS Linux Lab Machines (Apptainer & Podman)](airfield.md#utcs-linux-lab-machines-apptainer-podman).

3. Build the simulator's image:

    ```bash
    cd ~/roboracer_ws
    airfield package build simulator
    ```

4. Test it. Open a shell in the simulator's container, download the simulator binary and the Python dependencies, and start the VNC server:

    ```bash
    cd ~/roboracer_ws
    airfield package shell simulator
    cd ~/workspace/src/simulator
    ./scripts/download_sim.sh
    uv sync
    ~/roboracer_ws/scripts/vnc
    ```

    > `download_sim.sh` downloads the simulator only the first time. `uv sync` installs PyTorch and the other Python dependencies into `.venv`, in the package folder, so they are kept after the container exits. The first sync takes a few minutes. It also bundles `imageio-ffmpeg`, so MP4 video recording in `ppo_pufferlib.py` works without a system `ffmpeg` installation.
    >
    > Inside Apptainer/Docker containers with `/dev/nvidia0` or `/dev/dri/renderD128`, `src/utils/sim_starter.py` automatically launches Unity under VirtualGL (`vglrun -d egl`) for hardware-accelerated GPU rendering instead of software `llvmpipe`. Set `SIM_USE_VGL=0` (or `1`) to override this behavior.

5. Download and install the [TurboVNC viewer](vnc.md) on your computer, and connect it to the machine's address followed by `:5909` (`localhost:5909` if you're sitting at it).

6. Back in the `simulator` shell, launch the simulator on the VNC display:

    ```bash
    DISPLAY=:9 ./simulator/build/linux/sim.x86_64 --scene circuit_launch --port 9999
    ```

    You should see the simulator window in the viewer. Press `Ctrl-C` to stop it, and `exit` to leave the shell.

### Launch the Simulator with ROS

The `sim_teleop` plan runs the Unity simulator together with the ROS bridge (`av_sim`), `av_description`, `ut_automata` (`gui` + `joystick`), and `rviz2` on `x86_64` Linux workstations (via the `simulator` and `sim_teleop` packages):

```bash
cd ~/roboracer_ws
airfield project up sim_teleop
```

Connect your TurboVNC viewer to `<machine>:5909` to see the simulator, GUI, and RViz windows, and press `Ctrl-b d` to detach or run `airfield project down` to shut down cleanly.

### (Optional) Setup Unity

If you want to modify the simulator, you will need to setup Unity.

1. Install [Unity Hub](https://unity.com/download)

2. Create a free Unity account if you do not already have one. Login to Unity Hub

3. Open the simulator project in Unity Hub

- Click "Add", "Add project from disk", then choose the directory `~/roboracer_ws/packages/simulator/simulator/unity`

- When prompted, Install the latest LTS version of Unity.

1. Wait for the the unity editor to download and install.

2. Open the simulator project in Unity Hub by double clicking the project named "unity" in the "Projects" tab of the Unity editor.
