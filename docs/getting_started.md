# Configure Your Computer for Development

This section provides instructions on how to set up your computer for development and interaction with the Autonomous Driving Platform. It covers essential tools and configurations needed to work effectively with the platform.

## Install Essential Tools

- [Vim](tools/vim.md): A powerful text editor that is widely used in programming and system administration.
- [WireGuard](tools/wireguard.md): A modern VPN solution that allows you to securely connect to the FRI network from anywhere.
- [SSH](tools/ssh.md): A secure protocol for connecting to remote machines, essential for accessing your robot car remotely.
- [Git](tools/git.md): A version control system that helps you manage changes to your code and collaborate with others.
- [VNC](tools/vnc.md): A remote desktop protocol that allows you to connect to the simulator or car remotely.
- [Foxglove Studio](tools/foxglove.md): A visualization tool for robotics data that allows you to monitor and debug sensor data and robot states.
- [VSCode](tools/vscode.md): A popular code editor that supports a wide range of programming languages and extensions.
> Students can sign up for a free [GitHub Student Developer Pack](https://education.github.com/pack) to access various development tools and services at no cost. Importantly, this includes free access to [Copilot Pro](https://github.com/github-copilot/free_signup).

## Install Docker

In order to run the ROS, the car software stack, and the simulator, you need to have Docker installed on your computer. Follow the instructions below based on your operating system.

Follow the [Docker installation guide](tools/docker.md) to set up Docker on your computer.

## Install ROS 2

In order to develop and run software for the Autonomous Driving Platform, you need to have ROS 2 Humble installed on your computer. Follow the instructions below based on your operating system.

Follow the [ROS 2 installation guide](tools/ros.md) to set up ROS 2 Humble on your computer.

## Network Configuration

Read the [Network Configuration](tools/networking.md) guide to set up your computer to connect to your car by name. Then, configure [Wireguard](tools/wireguard.md) and [SSH](tools/ssh.md) to connect to your car.

## Test the simulator

Now that you've configured your computer, test the [simulator](tools/simulation.md) to ensure that everything is working correctly.