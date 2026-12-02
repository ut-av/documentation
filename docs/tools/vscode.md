# Visual Studio Code (VSCode)

VSCode provides two important features. First, AI integration through extensions like GitHub Copilot can assist you in writing code faster and with fewer errors. Second, VSCode has built-in support for remote development, allowing you to connect to and work directly on your car's ROS 2 workspace over SSH.

The reccommended way to use VSCode with the Autonomous Driving Platform is to install it on your local machine and use the Remote - SSH extension to connect to the car's Jetson Orin Nano. This setup allows you to edit files, run commands, and debug code directly on the car while leveraging the powerful features of VSCode.

Once you've configured [ssh](../tools/ssh.md), follow these steps to set up VSCode for remote development:

1. **Install VSCode**: Download and install Visual Studio Code from the [official website](https://code.visualstudio.com/).

2. **Install the Remote - SSH Extension**:
    - Open VSCode.
    - Go to the Extensions view by clicking on the Extensions icon in the Activity Bar on the side of the window.
    - Search for "SSH", pick "Remote - SSH" and click "Install".

3. **Connect to the Car**:
    - Press `F1` to open the Command Palette.
    - Type `Remote-SSH: Connect to Host...` and select it.
    - Enter the SSH connection string for your car (e.g., `utav12`).
    - VSCode will open a new window connected to the car.

4. **Open the ROS 2 Workspace**:
    - When the remote window opens, the command palette will prompt you to open a folder.
    - Navigate to and select your ROS 2 workspace directory (e.g., `/home/utav12/roboracer_ws`).

5. **Code**
    - You can now edit files, run terminal commands, and debug code directly on the car.
    - Use the integrated terminal in VSCode to run ROS 2 commands and launch files as needed.

Be sure to commit your code regularly to your GitHub repository to keep your work backed up and synchronized with your team.
