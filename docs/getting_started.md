# Configure Your Computer for Development

This section provides instructions on how to set up your computer for development and interaction with the Autonomous Driving Platform. It covers essential tools and configurations needed to work effectively with the platform.

## 1. Development Environment

Set up the core tools you will need to write code and manage your projects.

### Code Editors

Your code editor is the primary tool you'll use to write and edit code.

- [VSCode](tools/vscode.md): A popular code editor that supports a wide range of programming languages and extensions, and is our **course standard** for AI-assisted robotics development.
  > Note: Students can sign up for a free [GitHub Student Developer Pack](https://education.github.com/pack) to access various development tools and services at no cost, including **GitHub Copilot Pro** ([free signup](https://github.com/github-copilot/free_signup)). See the [AI Coding Agents guide](tools/ai_agents.md) for our `AGENTS.md` contract template.

- [Cursor](https://cursor.com/): A modern, AI-powered code editor.

- [Vim](tools/vim.md): A powerful text editor that is widely used in programming and system administration. Useful if you find yourself on a machine without a GUI.

### Version Control

- [Git](tools/git.md): A version control system that helps you manage changes to your code and collaborate with others.

### Containerization

- [Docker](tools/docker.md): Essential for running the robot software stack and simulator. Follow the installation guide for your operating system.

### ROS 2 & Airfield

- [ROS 2](tools/ros.md): Our vehicles and lab machines run **ROS 2 Jazzy** inside per-package containers orchestrated by [Airfield](tools/airfield.md). You do **not** need to install ROS 2 natively on your personal laptop; instead, follow the [ROS Workspace guide](tools/ros_workspace.md) on your assigned UTCS lab machine or car.

## 2. Week 1 Course Onboarding Checklist (CS 309)

Complete these items during Week 1 before Tutorial 2 begins:

1. **Individual Lab Notebook (Google Doc):** Create your own Google Doc organized with **one Document Tab per Tutorial** (`Tutorial 1`–`Tutorial 7`), share view/comment access with course staff, and register its link on Canvas.
2. **UTCS Account & Assigned Lab Machine:** Verify your UTCS login works (`ssh <csid>@<lab-machine>.cs.utexas.edu`).
3. **WireGuard Key:** Generate your WireGuard keypair ([WireGuard guide](tools/wireguard.md)) and send your public key to course staff.
4. **GitHub + Copilot Pro:** Activate the [GitHub Student Developer Pack](https://education.github.com/pack) for free GitHub Copilot Pro.
5. **TACC Account:** Create your [TACC](https://tacc.utexas.edu/) account using your UT EID email during Week 1 so compute allocations activate well before Phase 2.

## 3. Connectivity

These tools will allow you to connect to your robot car remotely.

- [WireGuard](tools/wireguard.md): A modern VPN solution that allows you to securely connect to the FRI network from anywhere.
- [SSH](tools/ssh.md): A secure protocol for connecting to remote machines, essential for accessing your robot car remotely.

## 4. Visualization & Remote Access

Tools to see what the robot sees.

- [VNC and RViz](tools/vnc.md): RViz, the ROS visualization tool, runs on the car, on a remote desktop that you open from your laptop with the TurboVNC viewer. The simulator's screen works the same way.

## 5. Verification

Now that you've configured your computer, test the simulator to ensure that everything is working correctly.

- [Test the Simulator](tools/simulation.md)

## 6. Next Steps

Once your environment is set up and verified, you are ready to start the tutorials.

- [Go to Tutorials](tutorials/index.md)