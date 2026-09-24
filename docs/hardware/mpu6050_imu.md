# MPU6050 IMU

The MPU6050 is a popular 6-axis Inertial Measurement Unit (IMU) that combines a 3-axis gyroscope and a 3-axis accelerometer. It is commonly used in robotics and autonomous vehicles for measuring orientation, acceleration, and angular velocity.

![MPU6050 IMU](../img/imu.jpg)

The breakout board used on the car is [the GY-521 module](https://amzn.to/43vbguO). It's mounted on the main riser:

![MPU6050 GY-521 Module](../img/imu_solo.jpg)

The wiring for the MPU6050 connects to the I2C pins on the NVIDIA Jetson Orin Nano:

![MPU6050 Wiring](../img/imu_wiring.jpg)

## Software

On the Orin Nano developer kit, the IMU is on I2C bus 7 (`/dev/i2c-7`). The VESC driver reads it, using these settings in `vesc.lua` (see [VESC configuration](vesc_motor_driver.md#configuration)):

- `i2c_bus_number = 7`: the bus. If it's different on a car, also change `/dev/i2c-7` in `packages/ut_automata/airfield.yaml`, so the container can reach it.
- `fuse_imu = false`: set it to `true` to combine the IMU with the wheel odometry. The IMU then has to be working.

The container reaches the bus through the `i2c` group; see [Device groups](../tools/airfield.md#device-groups). To check that the IMU answers, on the car:

```bash
sudo i2cdetect -y -r 7      # the MPU6050 shows up as 68
```

If `i2cdetect` isn't installed, install it with `sudo apt install i2c-tools`.
