# Intel RealSense (optional)

Standard F1TENTH cars do not come with an Intel RealSense depth camera. `roboracer_ws` still includes experimental helper scripts (`scripts/install_realsense_kernel_patch.sh` and `scripts/install_realsense_library.sh`) and the `librealsense` subproject pinned for JetPack 6 / L4T 36.4.4, so expect to adapt them if you integrate a RealSense on a JetPack 7 car.

1. Build and install the kernel modules on the car host (outside containers):
    ```bash
    cd ~/roboracer_ws
    ./scripts/install_realsense_kernel_patch.sh
    ```
2. Build and install `librealsense` inside your target Airfield package image or dependency recipe (using `scripts/install_realsense_library.sh` as a reference).
