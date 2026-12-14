# Hardware

Your car is composed of several hardware components that work together to enable autonomous driving. This section provides an overview of the main hardware components, their functions, and how they are integrated into the car.

## Main Hardware Components

Read more about each of these components in their respective documentation pages.

- [**Platform Assembly**](platform_assembly.md): Complete guide to assembling the RoboRacer hardware platform, including chassis setup, sensor mounting, wiring, and mechanical integration.

- [**Car Bring-Up**](car_bringup.md): Flashing the Orin, then running the setup script that prepares a new car for its first run.

- [**NVIDIA Jetson Orin Nano**](orin_nano.md): The main compute platform responsible for running ROS 2, processing sensor data, and executing autonomy stacks, with setup and maintenance notes.

- [**HDMI Display**](hdmi_display.md): Connect and configure the HDMI display for monitoring status, viewing camera feeds, and debugging software directly on the car.

- [**Power System**](power_system.md): Components of the battery, regulation, and distribution subsystem that deliver stable power throughout the vehicle.

- [**Hokuyo LiDAR**](hokuyo_lidar.md): Details on the UST-10LX 270-degree single-line laser scanner, including wiring, configuration, and usage for mapping and localization.

- [**RPLIDAR C1**](rplidar_c1.md): The USB lidar some cars use instead of the Hokuyo, and how to make its scan face forward.

- [**Joystick**](joystick.md): Instructions for pairing and configuring the PS4 joystick for teleoperation, testing, and manual control.

- [**MPU6050 IMU**](mpu6050_imu.md): Overview of the 6-axis accelerometer and gyroscope, including mounting, calibration, and interpreting orientation data.

- [**Raspberry Pi Camera**](pi_camera.md): Configuration steps and best practices for the Sony IMX219 module used for vision-based perception.

- [**VESC Motor Driver**](vesc_motor_driver.md): Guide to configuring the motor controller for precise throttle and steering actuation.

- [**Intel RealSense (optional)**](realsense.md): Scripts for adding a RealSense depth camera.
