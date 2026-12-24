# Tutorial 2: Building Robots in Teams (Git, ROS 2, Airfield & AI Coding Agents)

- **Lab Notebook:** Document all deliverables in your **individual** Google Doc Lab Notebook under a dedicated **`Tutorial 2`** tab.

In this tutorial you will work with your team to learn the basics of [ROS2](../tools/ros.md) and create a shared GitHub project. You'll make your first commits allowing you to share code via [git](../tools/git.md). You will set up VS Code + GitHub Copilot Pro, practice working with [AI coding tools](../tools/ai_agents.md) using clear ROS 2 topic specifications, and build and run a multi-node package with [Airfield](../tools/airfield.md).

## Learning Objectives

- Understand the basics of ROS2 architecture
- Understand basic Git commands and workflows
- Collaborate effectively using GitHub repositories
- Practice making commits, pushing, and pulling changes
- Set up your coding environment with your teammate
- Use an AI coding agent to assist with coding tasks
- Implement simple ROS2 nodes collaboratively
- Create, build, and run a package with airfield, the tool the car uses to build and launch its software

## Deliverables

- A shared GitHub repository with contributions from both students
- Several simple ROS2 nodes implemented collaboratively

## Prerequisites

- Have [Git](../tools/git.md) installed (`git --version` should work in the terminal).
- Both have [GitHub](https://github.com) accounts and are logged in.
- Have the [VSCode](../tools/vscode.md) editor installed.
- Have airfield available on the machine you build on (`airfield doctor` reports anything it is missing). You used airfield to build and launch the car in the [previous tutorial](intro_car_hardware.md); here you use it to create a package of your own.

## git

`git` is a command-line tool for version control that allows multiple people to work on the same codebase simultaneously. It is closely related to github.com, which is one of the most popular platforms for hosting Git repositories. While git can be self-hosted or hosted on other platforms, such as gitlab.com, we will use github.com in this tutorial and for the class. In this portion of the tutorial, you will create a shared repository on GitHub and practice basic git commands such as clone, add, commit, push, and pull.

> This portion of the tutorial should be done on your laptop.

### 1. _Student A_ creates the repository

- Go to [https://github.com](https://github.com) and click New repository.
- Check Add a README file.
- Click Create repository.

Now _Student A_ has a GitHub repo!

### 2. _Student A_ clones the repo to their computer

In a terminal:

```
git clone https://github.com/<studentA-username>/git-practice.git
cd git-practice
```

### 3. _Student A_ makes their first change and pushes it

1. Create a new file, for example:

    ```
    echo "Hello from Student A" > hello.txt
    ```

2. Check what’s new:

    ```
    git status
    ```

3. Stage and commit the file:

    ```
    git add hello.txt
    git commit -m "Add hello.txt from Student A"
    ```

4. Push to GitHub:

    ```
    git push
    ```

    Now, ensure the file is visible on the GitHub website: <https://github.com/><studentA-username>/git-practice

### 4. _Student B_ joins the project

1. Student A should go to the repo on GitHub, open: Settings, Collaborators, Add collaborator, enter Student B’s GitHub username and invite them.

2. Student B accepts the invitation (check email or notifications).

### 5. _Student B_ clones the repo and pulls the latest changes

```
git clone https://github.com/<studentA-username>/git-practice.git
cd git-practice
```

Now _Student B_ has the same files locally.

### 6. _Student B_ makes a new change and pushes it

1. Add another file:

    ```
    echo "Hello from Student B" > hello_b.txt
    ```

2. Stage and commit:

    ```
    git add hello_b.txt
    git commit -m "Add hello_b.txt from Student B"
    ```

3. Push the change:

    ```
    git push
    ```

### 7. _Student A_ pulls the new changes

Back on _Student A’s_ computer:

```
git pull
```

_Student A_ will now see both hello.txt and hello_b.txt locally.

!!! success "Lab Notebook"
    Include two screenshots of your terminal. One screenshot should show the contents of the project (run the `ls` command). One screenshot should show the output of the `git log` command displaying the commit history with both students' commits.

### git Summary

You just:

- Created a GitHub repo
- Made commits
- Pushed and pulled between collaborators

Version control systems are a powerful collaboration tool that allow multiple people to work on the same codebase without conflicts. They track changes, allow you to revert to previous versions, and provide a history of who made what changes.

For reference, recall the `git` workflow is:

`make changes` -> `git add` -> `git commit` -> `git push` -> `git pull` -> `make changes` -> ...

![git workflow](../img/git_workflow.jpg)

## Updating the Code in the Course Repositories

Keep your `~/roboracer_ws` workspace and course packages up to date regularly. Because Airfield manages each ROS 2 package as its own git repository under `packages/`, you can update everything in one command (or pass `-- --no-build` to skip rebuilding):

```bash
cd ~/roboracer_ws
airfield run update -- --no-build
```

You can also inspect or pull package repositories directly with `airfield subpackages status` and `airfield subpackages pull --auto` (see [Updating the Code](../tools/ros_workspace.md#updating-the-code) for details).

## The Robot Operating System (ROS) 2

The [robot operating system (ROS)](../tools/ros.md) is a flexible framework for writing robot software. It is a collection of tools, libraries, and conventions that aim to simplify the task of creating complex and robust robot behavior across a wide variety of robotic platforms. ROS2 is the second generation of ROS, which includes improvements in performance, security, and real-time capabilities.

!!! info "ROS2"
    If you're not familiar with ROS2, read [the ROS2 overview](../tools/ros.md).

### Creating A New  ROS 2 Package

Building systems in teams is a critical skill for robotics researchers. A key challenge in this process is organizing code so that multiple people can work on different parts of the system without conflicts. ROS 2 packages provide a modular way to encapsulate functionality, making it easier to manage and share code among team members.

In this section, you will work in a team to create a new ROS2 package (or two, your choice) in your shared repository. Your implementation should contain two nodes: node A and node B. Node A will publish a simple message, and Node B will subscribe to that message and print it to the console.

Read through the instructions and then decide with your teammate how the work will be fairly divided.

!!! Success "Lab Notebook"
    Note how you plan to divide the work between team members.

#### 1. ssh into your lab machine `ssh <csid>@<lab machine name>.cs.utexas.edu`

If you haven't checked out the `roboracer_ws` repository yet, you can do so by following the instructions on the [ROS Workspace](../tools/ros_workspace.md) documentation page.

#### 2. Create your Airfield package

In Airfield, a *package* is one buildable ROS 2 package, its own container image, and its own git repository under `~/roboracer_ws/packages/`. Only one team member should initialize it:

```bash
cd ~/roboracer_ws
airfield package init team_tutorial
```

Airfield creates `packages/team_tutorial/` with a starter `airfield.yaml` and an empty `src/` folder:

```yaml
kind: package
name: team_tutorial
dependencies: []
source_path: src
ros_distro: jazzy
```

> Airfield reads ROS dependencies (`rclpy`, `std_msgs`, etc.) directly from `package.xml`, so `dependencies` can stay empty unless you need extra non-ROS tools (see [Dependencies](../tools/airfield.md#dependencies)). On `x86_64` UTCS lab machines, Airfield automatically selects `osrf/ros:jazzy-desktop` while Jetson cars use the L4T image (make sure Apptainer is configured per [UTCS Linux Lab Machines](../tools/airfield.md#utcs-linux-lab-machines-apptainer-podman)).

#### 3. Where your source code lives

`source_path: src` in `airfield.yaml` tells airfield which folder holds your code. Airfield mounts that folder into the package's container at `~/workspace/src/team_tutorial` and starts every command there, so a file you create in the container appears in `packages/team_tutorial/src` on the host, and a file you edit on the host is immediately visible in the container. There is nothing to copy, and no image to rebuild after editing code.

```text
~/roboracer_ws/packages/team_tutorial/src   (host)
                    ↕  same files
~/workspace/src/team_tutorial               (inside the container)
```

> Note: the shared build output (`~/workspace/build`, `install`, and `log` in the container) is mounted the same way, from `~/roboracer_ws/.airfield/workspace` on the host. That is why you build a package once and every container that runs it sees the result.

#### 4. Create a new ROS2 package named `team_tutorial` with dependencies on `rclpy` and `std_msgs` using the `ros2 pkg create` command

`ros2` is installed in the package's container, not on the host, so run it through airfield. `airfield package cmd <package> -- <command>` builds the package image if it does not exist yet, then runs one command inside it:

```bash
airfield package cmd team_tutorial -- ros2 pkg create team_tutorial --build-type ament_python --license MIT --dependencies rclpy std_msgs
```

> The first run builds your container image and takes a few minutes. Later runs reuse it and start in about a second.

The output in your terminal should look like this:

```bash
jet$ airfield package cmd team_tutorial -- ros2 pkg create team_tutorial --build-type ament_python --license MIT --dependencies rclpy std_msgs
Loading package team_tutorial...
Build successful. Running command in airfield-pkg-team_tutorial:latest: ros2 pkg create team_tutorial --build-type ament_python --license MIT --dependencies rclpy std_msgs
going to create a new package
package name: team_tutorial
destination directory: /home/tsoi/workspace/src/team_tutorial
package format: 3
version: 0.0.0
description: TODO: Package description
maintainer: ['tsoi <nathan.tsoi@utexas.edu>']
licenses: ['MIT']
build type: ament_python
dependencies: ['rclpy', 'std_msgs']
creating folder ./team_tutorial
creating ./team_tutorial/package.xml
creating source folder
creating folder ./team_tutorial/team_tutorial
creating ./team_tutorial/setup.py
creating ./team_tutorial/setup.cfg
creating folder ./team_tutorial/resource
creating ./team_tutorial/resource/team_tutorial
creating ./team_tutorial/team_tutorial/__init__.py
creating folder ./team_tutorial/test
creating ./team_tutorial/test/test_copyright.py
creating ./team_tutorial/test/test_flake8.py
creating ./team_tutorial/test/test_pep257.py
```

The command ran in the container, but the files it wrote are on the host. Check with the `pwd` and `ls` commands:

```bash
jet$ cd ~/roboracer_ws/packages/team_tutorial
jet$ pwd
/u/tsoi/roboracer_ws/packages/team_tutorial
jet$ ls src/team_tutorial
LICENSE  package.xml  resource  setup.cfg  setup.py  team_tutorial  test
```

> If you want an interactive shell in the package's container instead of running a single command, use `airfield package shell team_tutorial` (type `exit` to leave it).

#### 5. Initialize git and share the package on GitHub

> Note: only one team member should initialize and push the initial git repository.

Initialize git at the root of the **Airfield** package (`~/roboracer_ws/packages/team_tutorial`), not inside `src/team_tutorial`, so the repository includes both your ROS 2 code and `airfield.yaml` (the generated `.gitignore` already excludes `build/`, `install/`, `log/`, `.airfield/`, and `.air`):

```bash
cd ~/roboracer_ws/packages/team_tutorial
git init .
git add .
git commit -m "Initial commit"
```

> If git asks for your name or email on a new lab machine, run `git config --global user.name "..."` and `git config --global user.email "..."`, then re-run `git commit`.

Next, create a new empty repository named `team_tutorial` on [github.com](https://github.com) (**do not** initialize it with a README) and add your teammate under **Settings → Collaborators**.

![team_tutorial](../img/team_tutorial.png)

Connect your local repo to GitHub and push (replace `<username>` with your GitHub username):

```bash
git remote add origin git@github.com:<username>/team_tutorial.git
git push --set-upstream origin master
```

Confirm your code appears on GitHub:

![team_tutorial_code](../img/team_tutorial_code.png)

Your partner then clones the repository into `~/roboracer_ws/packages/` on their machine:

```bash
cd ~/roboracer_ws/packages
git clone git@github.com:<username>/team_tutorial.git
```

Airfield automatically discovers every package in `packages/` by its `airfield.yaml`, so your partner can build and run `team_tutorial` immediately (and `airfield subpackages status`/`pull`/`push` will include it).

!!! warning "Don't run `airfield subpackages track` in the course workspace"
    `track` modifies `~/roboracer_ws/airfield.yaml`, which is tracked by the course repo and can cause conflicts on future updates. If you ran it by accident, undo it with `git -C ~/roboracer_ws checkout airfield.yaml`.

#### 6. Implement the two nodes in separate Python files within the `team_tutorial` package

> Remember to fairly divide the work between team members. Also, you can `git add`, `git commit`, and `git push` each step, practicing making small commits with logical changes.

The contents of your package will go inside of a folder called `team_tutorial` inside of the ROS2 package that `ros2 pkg create` made for you. Create the files `node_a.py` and `node_b.py` inside of that folder:

```bash
cd ~/roboracer_ws/packages/team_tutorial/src/team_tutorial/team_tutorial
touch node_a.py node_b.py
```

You can check the folder contents to see if the files were created:

```bash
cd ~/roboracer_ws/packages/team_tutorial/src/team_tutorial/team_tutorial
ls
__init__.py  node_a.py node_b.py
```

> You are editing these files on the host, with your normal editor. They are the same files the container sees at `~/workspace/src/team_tutorial/team_tutorial`, so there is nothing to sync.

#### 7. Edit `node_a.py` to publish a simple message

> Note: now is a great time to start up your editor, like [VSCode](../tools/vscode.md) and open your new project directory (`~/roboracer_ws/packages/team_tutorial`) to edit the project files.

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class NodeA(Node):
    def __init__(self):
        super().__init__('node_a')
        self.publisher_ = self.create_publisher(String, 'hello', 10)
        self.timer = self.create_timer(1.0, self.timer_callback)

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello from Node A'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: {msg.data}')

def main(args=None):
    rclpy.init(args=args)
    node_a = NodeA()
    rclpy.spin(node_a)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

#### 8. Register the node in `setup.py`

To run the node using `ros2 run`, you need to register the entry point in `setup.py`. Open `setup.py` and add the following line to the `entry_points` console_scripts list:

> The `setup.py` file

```python
    entry_points={
        'console_scripts': [
            'node_a = team_tutorial.node_a:main',
        ],
    },
```

#### 9. Build the workspace to install the new node

Build `team_tutorial` into the shared workspace (`~/roboracer_ws/.airfield/workspace/install`):

```bash
cd ~/roboracer_ws
scripts/build team_tutorial
```

> Under the hood, `scripts/build team_tutorial` runs `colcon build --packages-up-to team_tutorial` inside your package's container. Every subsequent `airfield` command automatically sources `~/workspace/install/setup.bash`, so you never need to `source install/setup.bash` manually. Remember to re-run `scripts/build team_tutorial` whenever you edit code or `setup.py`.

#### 10. Edit `node_b.py` to subscribe to the message and print it

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class NodeB(Node):
    def __init__(self):
        super().__init__('node_b')
        self.subscription = self.create_subscription(
            String,
            'hello',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'Received: {msg.data}')

def main(args=None):
    rclpy.init(args=args)
    node_b = NodeB()
    rclpy.spin(node_b)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

#### 11. Register the node in `setup.py`

Add the entry point for `node_b` to `setup.py`:

```python
entry_points={
    'console_scripts': [
        'node_a = team_tutorial.node_a:main',
        'node_b = team_tutorial.node_b:main',
    ],
},
```

#### 12. Rebuild the workspace

Rebuild so `node_b` and its `setup.py` entry point are installed:

```bash
cd ~/roboracer_ws
scripts/build team_tutorial
```

### Running the Nodes

Open 2 shell windows by using [tmux panes](../tools/tmux.md).

In the first pane, run Node A:

```bash
airfield package cmd team_tutorial -- ros2 run team_tutorial node_a
```

In the second pane, run Node B:

```bash
airfield package cmd team_tutorial -- ros2 run team_tutorial node_b
```

You should see Node A publishing messages and Node B receiving and printing them.

Each command starts its own container from your package's image. The containers share the host's network and inter-process communication, so the two nodes discover each other exactly as they would if you had run them directly on the machine. Stop either node with `Ctrl+C`; airfield removes its container when it exits.

!!! success "Lab Notebook"
    Include screenshots of both terminal panes showing Node A publishing messages and Node B receiving them.

#### Naming the commands in `airfield.yaml`

Typing the full command each time gets old, and a teammate who clones your package has no way of knowing how it is meant to be run. Record the commands in your package's `airfield.yaml` under a `run:` map:

```yaml
kind: package
name: team_tutorial
dependencies: []
source_path: src
ros_distro: jazzy
run:
  default: ros2 run team_tutorial node_a
  node_a: ros2 run team_tutorial node_a
  node_b: ros2 run team_tutorial node_b
```

Then run them by name:

```bash
airfield package run team_tutorial node_a
airfield package run team_tutorial node_b
```

Commit the change so your partner gets the commands along with the code. This is how every package in the workspace documents what it can do; `airfield package run team_tutorial` with no name lists the available commands.

#### Launching both nodes with a plan

In the [previous tutorial](intro_car_hardware.md) you launched the whole car with `airfield project up teleop`. A *plan* is just a file listing the panes to open and the command each one runs, so you can write one for your own two nodes. Create `~/roboracer_ws/plans/team_tutorial.yaml`:

```yaml
name: team_tutorial
windows:
  - name: nodes
    layout: even-horizontal
    panes:
      - package: team_tutorial
        cmd: ros2 run team_tutorial node_a
      - package: team_tutorial
        cmd: ros2 run team_tutorial node_b
```

Launch it, and tear it down when you are done:

```bash
airfield project up team_tutorial
airfield project down
```

This opens one tmux window with both nodes side by side. Always shut down with `airfield project down` so every container stops cleanly.

### Engineering a ROS 2 Diagnostics Node (`node_c`) with an AI Coding Agent

Now that you have built `node_a` and `node_b` by hand and understand how Airfield compiles and launches ROS 2 nodes, you will use **VS Code + GitHub Copilot Pro** (or your preferred AI coding assistant) by writing clear workspace rules in `AGENTS.md` first and reviewing every generated line.

1. Read the [AI Coding Agents guide](../tools/ai_agents.md).
2. Create `~/roboracer_ws/packages/team_tutorial/AGENTS.md` using the starter template from that guide, and add a section specifying **`node_c`**:
   - Subscribes to `/hello` (`std_msgs/msg/String`)
   - Tracks total received messages and inter-arrival period (seconds) without dividing by zero when 0 messages have arrived
   - Publishes a human-readable summary every `1.0 s` on `/hello_stats` (`std_msgs/msg/String`)
   - Registers `'node_c = team_tutorial.node_c:main'` in `setup.py`
3. Prompt GitHub Copilot Pro to implement `node_c.py` and update `setup.py` and `plans/team_tutorial.yaml` (3 panes: `node_a`, `node_b`, `node_c`).
4. **Audit the diff before building:** Verify it targets **ROS 2 Jazzy** (`rclpy`, `std_msgs`), avoids deprecated ROS 1/Humble idioms, and respects your topic names and zero-message guard.
5. Add a quick `pytest` unit test under `test/test_node_c.py` exercising the zero-message guard (`0` messages -> no `ZeroDivisionError`), then run `airfield package cmd team_tutorial -- bash -lc 'cd ~/workspace && colcon test --packages-select team_tutorial && colcon test-result --verbose'`.
6. Rebuild, launch `airfield project up team_tutorial`, and verify live output with `ros2 topic echo /hello_stats`. Tear down with `airfield project down`.

!!! success "Lab Notebook: AI Coding Workflow & Code Review"
    In your **individual** `Tutorial 2` tab:
    1. Paste your `AGENTS.md` specification and a screenshot of all 3 panes (`node_a`, `node_b`, `node_c`) running via `airfield project up team_tutorial`.
    2. Write a **short review paragraph**: What did the AI coding tool get right on the first try, what bug or assumption did you have to fix or verify, and how did `AGENTS.md` help keep the ROS 2 interface consistent? (Be ready to explain any line of `node_c.py` to your peer mentor or instructor.)

### Commit any remaining changes

Make sure your code is up to date on github by committing your changes and pushing to github.

When you're done, your `git status` should look like this:

```bash
jet$ git status
On branch master
Your branch is up to date with 'origin/master'.
```

Because the workspace is a collection of separate repositories, it is easy to leave changes behind in one of them. From the workspace root, check all of them at once:

```bash
cd ~/roboracer_ws
airfield subpackages status
```

> `airfield subpackages commit -m "your message"` and `airfield subpackages push` work across every package that has changes, which is useful once you are editing more than one. Both ask you to confirm each package before they touch it.

!!! success "Lab Notebook: Final Commit & Researcher's Challenge"
    Include a screenshot of `git log` / `airfield subpackages status` showing your final shared repository commits (`node_a`, `node_b`, `node_c`, and `AGENTS.md`).

    **Researcher's Challenge (Optional):** Modify `plans/team_tutorial.yaml` to add a 4th pane running `ros2 topic hz /hello_stats` and record the measured end-to-end latency distribution across 20 messages.

For example:

![team_tutorial_commits](../img/team_tutorial_commits.png)
