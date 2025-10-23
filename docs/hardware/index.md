# Hardware

Your car is composed of several hardware components that work together to enable autonomous driving. This section provides an overview of the main hardware components, their functions, and how they are integrated into the car.

## Main Hardware Components

Read more about each of these components in their respective documentation pages.

- [**Power System**](power_system.md): The power system includes the battery, voltage regulator, and power distribution components that supply electrical power to all the hardware components of the car.

- [**NVIDIA Jetson Orin Nano**](orin_nano.md): The main computing unit of the car, responsible for running the ROS2 software stack, processing sensor data, and executing autonomous driving algorithms. This single board computer is equipped with a powerful NVIDIA Ampere architecture GPU, making it suitable for real-time computer vision and machine learning tasks.

- [**Raspberry Pi Camera**](pi_camera.md): The Raspberry Pi v2 camera module with a Sony IMX219 8-megapixel sensor is used for capturing video and images of the car's surroundings, enabling computer vision tasks.

- [**LiDAR Sensor**](hokuyo_lidar.md): A Hokuyo UST-10LX 270-degree single-line laser scanner uses light-ranging to measure distances which allows mapping, localization, obstacle detection, and navigation.

- [**IMU (Inertial Measurement Unit)**](mpu6050_imu.md): The MPU6050 is an 6-axis accelerometer and gyroscope that provides data on the car's acceleration and angular velocity, helping to determine its position and orientation.

- [**Joystick**](joystick.md): A PS4 joystick is used for manual control of the car during teleoperation, allowing a human driver to control the car's movements. Teleoperation is useful for testing, data collection, and as a fallback option when autonomous driving is not feasible.

- [**HDMI Display**](hdmi_display.md): An HDMI display is connected to the Jetson Orin Nano to provide a visual interface for monitoring the car's status, viewing camera feeds, and debugging software.

- [**Motor Driver**](vesc_motor_driver.md): The motor driver controls the speed and direction of the car's motors, allowing for precise movement and maneuvering.