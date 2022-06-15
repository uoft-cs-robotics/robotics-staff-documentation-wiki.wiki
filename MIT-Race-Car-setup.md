Notes: 
* Use Jetson SDK manager to flash and install required SDK onto the Jetsons 
     * You require a host PC to do this, we use PC with 18.04 ubuntu and Jetpack version 4.6.2( to get 18.04 in Jetson)
     * you can refer to instructions here to install (link) [https://www.clearpathrobotics.com/assets/guides/melodic/husky/jetson_xavier.html]


Components: 
1. Jetson Xavier 
2. USB bus(Amazon Basics)
3. Hokuyo Lidar 
4. sparkfun 9 DOF IMU
5. Realsense D435i camera 
6. VESC motor and servo controller 
7. Logitech F710 Joystick 
8. 2 Batteries- one for motors and one for the Jetson 

Connections: 

* 1. USB bus to the Jetson 
  *   1. VESC to the USB bus
  *   2. IMU 
  *   3. Joystick Bluetooth module 
  *   4. Depth camera

* 2. VESC 
  *   1. micro USB to USB bus 
  *   2. (Steering) Servo motor
  *   3. (throttle/break)DC motor 
  *   4. battery  






links to debug VESC Serial Exception error- 

- https://github.com/openzeka/marc
- https://mit-racecar.github.io/2017/01/01/faq/