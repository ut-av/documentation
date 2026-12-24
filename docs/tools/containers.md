# Containers

Containers are lightweight, portable, and self-sufficient environments that encapsulate an application and its dependencies. They provide a consistent runtime environment across different systems, making it easier to develop, test, and deploy applications.

Why use a container? Typically, when software is developed, it relies on specific versions of libraries, tools, and configurations. This can lead to "it works on my machine" problems when the software is run on different systems. Containers solve this problem by packaging the application along with all its dependencies into a single unit that can run consistently across various environments.

## Containers on the Autonomous Driving Platform

The platform runs software in [Docker](docker.md) (or Apptainer on UTCS lab machines) containers managed by [Airfield](airfield.md). Each ROS 2 package gets its own container image with the exact dependencies it declares, and each program in an Airfield plan runs in its own container. You do not need to start or enter a container manually before building or launching: `scripts/build`, `scripts/up`, and `airfield project up` start the containers they need automatically.

To open an interactive shell inside a specific package's container:

```bash
cd ~/roboracer_ws
airfield package shell ut_automata
```

> Note: Edit files with [VS Code](vscode.md) or [vim](vim.md) and run [git](git.md) commands *outside* the container on the host. Airfield mounts the package's source folder into the container, so edits made on the host appear inside the container immediately.

To add software to a package's container, declare it in the package's `package.xml` if your ROS code depends on it, or under `dependencies:` in that package's `airfield.yaml` for extra tools/libraries, then rebuild. See [Dependencies](airfield.md#dependencies).

## Troubleshooting

### Docker command not found

> Note: UTCS lab machines use Apptainer instead of Docker; see [UTCS Linux Lab Machines (Apptainer & Podman)](airfield.md#utcs-linux-lab-machines-apptainer-podman).

If `airfield doctor` reports that Docker is missing on a car or Linux machine, install Docker (`sudo apt install -y docker-ce`) or re-run the [car setup script](../hardware/car_bringup.md).
