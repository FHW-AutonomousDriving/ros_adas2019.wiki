Welcome to the ros_adas2019 wiki!

Table of contents:

1. Routes - Subscribers and Publishers
2. Own Message Types
3. Launch Configuration

## Topics

### Subscribers

- `/adas2019/actuator/speed`
    - Type: `std_msgs/Float32`
    - accepts values from -100.0 to 100.0
    - sets the raw speed values of the drive motor
    - **NOTE:** After hardware reset, software must explicitly send a speed of 0.0 for at least one second. Only then motor will be powered at all.
- `/adas2019/actuator/steering`
    - Type: `std_msgs/Float32`
    - accepts values from -100.0 to 100.0
    - sets the raw steering values of the servo motor (-100 full lock left)

- `/adas2019/actuator/emergency_stop`
    - Type: `std_msgs/Bool`
    - **USE WITH CAUTION** - shuts down the relay on the front plate (restart drive arduino to recover). The car does not brake, so the car still might crash into its surroundings! (Take a look at `/adas2019/desired/emergency_brake` supplied by the wheel speed controller in the examples repository)

- `/adas2019/lights/head`, `/adas2019/lights/brake`, `/adas2019/lights/indicator_left`, `/adas2019/lights/indicator_right`, `/adas2019/lights/reverse`
    - Type: `std_msgs/Bool`
    - control the specified light integrated into the hood (true means light is on)

- `/adas2019/lights/hazard`
    - Type: `std_msgs/Bool`
    - when active, the hazard lights are turned on and therefore the input of `/adas2019/lights/indicator_left` and `/adas2019/lights/indicator_right` are ignored


### Publishers

- `/adas2019/battery/actuator`, `/adas2019/battery/sensor`
    - Type: `sensor_msgs/BatteryState`
    - provides the voltage readings of the battery cells (actuator and sensor/pc battery respectively)

- `/adas2019/odometry/distance`
    - Type: `std_msgs/Float32`
    - provides overall driven distance (both forward and backward movements increment this value)
    - value is averaged from individual wheel distances

- `/adas2019/odometry/speed`
    - Type: `std_msgs/Float32`
    - provides current speed
    - value is averaged from individual wheel speeds
    - signed: positive means forward
    - unit: meters per second (configurable)
    - resolution: dependant on encoder tics

- `/adas2019/odometry/wheel_left/distance`, `/adas2019/odometry/wheel_right/distance`
    - Type: `std_msgs/Float32`
    - individual distance of each wheel

- `/adas2019/odometry/wheel_left/speed`, `/adas2019/odometry/wheel_right/speed`
    - Type: `std_msgs/Float32`
    - individual speed of each wheel (signed: positive means forward)

- `/adas2019/odometry/imu`
    - Type: `ros_adas2019/Imu` (have a look at the own messages section below)
    - provides the current readings of the onboard imu, i.e. 3D acceleration, 3D rotation (as euler angles) and 3D magnetometer values

- `/adas2019/ultrasonic/side/left`, `/adas2019/ultrasonic/rear/left`, `/adas2019/ultrasonic/rear/center`, `/adas2019/ultrasonic/rear/right`, `/adas2019/ultrasonic/side/right`
    - Type: `sensor_msgs/Range`
    - each sensor provides its distance in meters

## Own Message Types

### Inertial Measurement Unit - `ros_adas2019/Imu`

```
    geometry_msgs/Vector3 linear_acceleration
    float64 x
    float64 y
    float64 z
    geometry_msgs/Vector3 angular_velocity
    float64 x
    float64 y
    float64 z
    geometry_msgs/Vector3 magnetometer
    float64 x
    float64 y
    float64 z
    geometry_msgs/Vector3 orientation
    float64 x
    float64 y
    float64 z
```

## Launch Configurations

### Basic Launchfile: `ros_adas2019.launch`

The basic launchfile `ros_adas2019.launch` provides the aforementioned routes, which in turn connects to all custom periphery (see list below).
Also we have configured some `static_transform_publisher`s for the corresponding sensors, so its easy to visualize them in rqt/rviz.
This means basic control of the car is possible, but it does not include the front camera as well as the lidar unit.
Of course you can decide to start those nodes additionally and manage their configuration on your own.


- Actuator
    - Light
    - Speed
    - Steering
    - Emergency Stop

- Battery Voltage
    - Sensor
    - Actuator

- Odometry
    - IMU
    - Wheel Encoder

- Ranging
    - Ultrasonic Sensors


### Vehicle Launchfile: `vehicle.launch`

The vehicle launchfile `vehicle.launch` provides, in addition to the basics described above, the camera and LiDAR node (see list below).
We configured another `static_transform_publisher`s for the LiDAR sensor for visualization purposes.
This includes the configuration of both, including a well performing **camera-calibration for the model cars at FH-Wedel**.
If you want to use it for different ADAS cars then you might want to calibrate your specific basler camera setup.


- Actuator
    - Light
    - Speed
    - Steering
    - Emergency Stop

- Battery Voltage
    - Sensor
    - Actuator

- Cameras
    - Front Camera (Basler Dart daA1280-54uc)  
    - (Rear Camera is **not** included)

- Odometry
    - IMU
    - Wheel Encoder

- Ranging
    - LiDAR Scanner
    - Ultrasonic Sensors