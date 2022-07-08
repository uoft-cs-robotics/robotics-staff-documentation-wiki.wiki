Notes: 
* Use Jetson SDK manager to flash and install required SDK onto the Jetsons 
     * You require a host PC to do this, we use PC with 18.04 ubuntu and Jetpack version 4.6.2( to get 18.04 in Jetson)
     * you can refer to instructions to [here](https://www.clearpathrobotics.com/assets/guides/melodic/husky/jetson_xavier.html) install. 
* VESC
     * VESC should blink RED 3 times when booting and then turn to blue 
     * if it continues to blink RED and the steering servo is powered ON, the battery is pretty drained- charge it to continue using. 
     * the ACM module for Xavier is already preinstalled, don't have to do install it again (like for TX1/2)
* Joystick
     * Refer [here](https://jetsonhacks.com/2018/08/19/racecar-j-ros-teleoperation/) for connecting the bluetooth to Jetson 
     * If the joystick doesn't show any changes during 'jstest' the module is missing in the Jetson Xavier. 
           * use [this](https://github.com/jetsonhacks/logitech-f710-module) repo to get logitech F710's module. if the install-module.sh script doesn't work properly, you can manually copy the module from bin/ folder to "/lib/modules/$(uname -r)/kernel/drivers/hid" in the Jetson
* wifi adapter: for TP-link A600
     * clone wifi driver from this [repo](https://github.com/morrownr/8821au-20210708) and install it.
     ```
     cd 
     git clone https://github.com/morrownr/8821au-20210708
     cd 8821au-20210708
     sudo ./remove-driver.sh
     make clean 
     make ARCH=arm64 
     sudo make install
     ```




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

---

Troubleshooting: 
* cannot echo topics running on Jetson on a remote machine 
      * check if their clocks are synchronized: 

```
ntpdate -q other_computer_ip 
```


for more info, follow answer [here](https://answers.ros.org/question/298821/tf-timeout-with-multiple-machines/) 
also ensure, ROS_IP and ROS_MASTER_URI variables are set in both host and client machines i.e Workstation and Jetson(Racecar)

