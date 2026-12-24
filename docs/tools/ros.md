# Robot Operating System (ROS)

The Robot Operating System (ROS) is a flexible framework for writing robot software. It is a collection of tools, libraries, and conventions that aim to simplify the task of creating complex and robust robot behavior across a wide variety of robotic platforms.

> Note: "The robot operating system" is actually not an operating system in the traditional sense, but rather middleware that runs on top of Ubuntu Linux. Each version of ROS depends on a specific version of Ubuntu. In this course, we use **ROS 2 [Jazzy Jalisco](https://docs.ros.org/en/jazzy/index.html)** (running on Ubuntu 24.04 / JetPack 7.2.1), orchestrated inside per-package containers with [Airfield](airfield.md).

## Install ROS 2 (via Airfield)

The recommended way to develop and run ROS 2 is to use the [roboracer_ws](ros_workspace.md) repository with [Airfield](airfield.md), which handles all dependencies and builds per-package Docker containers automatically.

> Note: On Windows laptops, install [Docker and WSL2](docker.md) if running containers locally. Most heavy training and simulation runs on your assigned UTCS GPU lab machine over SSH.

Learn more about checking out and keeping the [ROS Workspace](ros_workspace.md) up to date.

```bash
# clone the roboracer_ws repository into ~/roboracer_ws
cd ~
git clone https://github.com/ut-av/roboracer_ws.git

# checkout all subpackages listed in airfield.yaml
cd roboracer_ws
airfield subpackages checkout
git -C packages/ut_automata submodule update --init --recursive

# build all navstack packages and container images
scripts/build

# open an interactive ROS 2 shell inside a package container
airfield package shell ut_automata
```

### ROS 2 Concepts

- [**Nodes**](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html): The basic building blocks of a ROS 2 system. Each node is a separate process that performs a specific function. For example, a node might read data from a sensor, process that data, or control an actuator.
- [**Topics**](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html): A publish/subscribe messaging system that allows nodes to communicate with each other asynchronously. For example, a sensor node might publish data to a topic, and a processing node might subscribe to that topic to receive the data. Topic names are typically in the format of `/namespace/topic_name`.
- [**Messages**](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html): The data structures used for communication between nodes.
- [**Services**](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html): A request/reply messaging system that allows nodes to communicate synchronously.
- [**Packages**](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html): A collection of nodes, messages, services, and other resources that are organized together.

#### TF (Transform) Tree

The TF (Transform) library in ROS2 is used to keep track of multiple coordinate frames over time. It allows you to transform data between different coordinate frames, which is essential for tasks such as sensor fusion, localization, and navigation.

#### What is a coordinate frame?

A coordinate frame is a reference system that defines the position and orientation of objects in space. In robotics, we often have multiple coordinate frames, such as the robot's base frame, the camera frame, and the world frame.

#### Debugging and Viewing the TF Tree

To visualize the TF tree, you can use the `view_frames` tool from the `tf2_tools` package:

```bash
ros2 run tf2_tools view_frames
```

### Working with ROS 2

ROS projects are organized into packages inside a workspace. The workspace we use for the car is `~/roboracer_ws`. Within this Airfield workspace, each ROS 2 package lives in its own repository under `~/roboracer_ws/packages/` and contains nodes, message definitions, and configuration files needed for a specific functionality.

## ROS 2 Tutorials

If you're not familiar with ROS 2, it is highly recommended that you complete the following [ROS 2 Jazzy tutorials](https://docs.ros.org/en/jazzy/Tutorials.html). These tutorials should be completed on your computer, not on the car.

- [Understanding Nodes](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)
- [Understanding Topics](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)
- [Launching Nodes](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Launching-Multiple-Nodes/Launching-Multiple-Nodes.html)
- [Recording and Playing Back Data](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html)

## Alternative ROS 2 Installation Methods

The recommended way to run ROS 2 is through [roboracer_ws](#install-ros-2-via-airfield) with [Airfield](airfield.md). Using containers ensures all dependencies are installed consistently across macOS, Windows, UTCS Linux workstations, and the Jetson Orin Nano.

If you need a native installation of **ROS 2 [Jazzy Jalisco](https://docs.ros.org/en/jazzy/index.html)** (Ubuntu 24.04 Noble Numbat):

- [Install ROS 2 on Ubuntu 24.04](#install-ros-2-on-ubuntu-2404)
- [Install ROS 2 on macOS](#install-ros-2-on-macos)
- [Install ROS 2 on Windows](#install-ros-2-on-windows)

## Install ROS 2 on Ubuntu 24.04

Follow the official ROS 2 Jazzy installation instructions for Ubuntu 24.04: [Install ROS 2 on Ubuntu 24.04](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html). The steps are summarized below:

```bash
# setup locale
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# add the repository
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb

# install ROS 2 packages
sudo apt update
sudo apt upgrade
sudo apt install ros-jazzy-desktop ros-dev-tools
```

### Using ROS 2 on Ubuntu

To use a native ROS 2 installation, source its setup script in each terminal session:

```bash
source /opt/ros/jazzy/setup.bash
```

## Install ROS 2 on macOS

Using [Airfield and Docker](#install-ros-2-via-airfield) is the recommended way to run ROS 2 on macOS. Alternatively, you can create an [Ubuntu 24.04 Desktop](https://releases.ubuntu.com/noble/) virtual machine in [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) and follow the Ubuntu 24.04 instructions above.

## Install ROS 2 on Windows

Using [Airfield and Docker with WSL 2](docker.md#windows) is the recommended way to run ROS 2 on Windows. Alternatively, follow the official [Install ROS 2 Jazzy on Windows](https://docs.ros.org/en/jazzy/Installation/Windows-Install-Binary.html) guide or install Ubuntu 24.04 in WSL 2 and follow the Ubuntu instructions above.
