# Car Bringup

This document describes the steps required to bring up a new car for the first time after assembling the hardware.

!!! warning "These steps have been completed for you"
    Prior to the FRI course, these steps have been completed for you, but are included here for completeness.

## Flash the Orin

Using NVIDIA's SDK Manager, flash the Jetson Orin module with the appropriate JetPack version as described in the [Jetson Orin Nano Flashing Guide](https://developer.nvidia.com/embedded/learn/jetson-orin-nano-devkit-user-guide/software_setup.html).

## Checkout the Workspace on the Car

> Note: Prior to using git on the car, ensure you have your SSH keys set up for [GitHub access](../tools/github.md) and [Key Forwarding](../tools/ssh.md).

```bash
cd
git clone git@github.com:ut-av/roboracer_ws.git
```

> Note: this public repository tracks an upstream repository: [github.com/ut-amrl/roboracer_ws](https://github.com/ut-amrl/roboracer_ws). For course developers: to pull updates from the upstream, `git remote add upstream git@github.com:ut-amrl/roboracer_ws.git` and then `git merge upstream/main`.

## Checkout the Code in the Workspace

```bash
cd roboracer_ws/
./scripts/checkout.sh
```

## Build the Container

```bash
cd roboracer_ws/
./container build
```

## Build the Workspace

```bash
cd roboracer_ws/
./container shell
make
```

## Configure the camera with the Raspberry Pi Camera

```bash
sudo /opt/nvidia/jetson-io/jetson-io.py
```

> For more details, see the camera setup instructions in [Raspberry Pi Camera Setup](pi_camera.md).