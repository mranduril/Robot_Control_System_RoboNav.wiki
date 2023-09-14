# Robot Control System (aka RoboNav)
#### Team Members: Hanran Wu, Bozhou Lu, Yuhan Li, Jiacheng Zhang
#### Georgia Institute of Technology
#### Final Project for ECE 4180: Embedded Systems Design

## Table of Content
* [Overview](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/wiki#overview)
* [Parts List](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/wiki#parts-list)
* [Hardware Setup Guide](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/wiki#Hardware-Setup-Guide)
* [Software Configuration Guide](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/wiki#software-configuration-guide)
* [Demo](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/wiki#demo)
* [Source Code](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/wiki#source-code)
* [Achievements and Future Directions](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/wiki#achievements-and-future-directions)

## Overview
What a cool idea to control your robot car from a long distance? We created this Robot Control System which allows the user to control a robot car moving in every directions by utilizing a MBed microcontroller to control a dual H-bridge, which is responsible for controlling two DC motors. Moreover, a Raspberry Pi 4 is used to connect the system to a web server, allowing the user to control the robot on a webpage while viewing a camera display that is attached to the PI. Also, the robot is equipped with both a sonar sensor and a ToF sensor at the back and front to detect obstacles and prevent collisions. 

Overall, this project aims to build a versatile robot control system that can be used in a variety of real-world applications. The use of a Raspberry Pi allows for receiving data over internet, making it possible to remotely control the robot and monitor its activities. The inclusion of collision detection sensors ensures the safety of the robot and any surrounding objects. Hope you are excited to explore this project in details!

![WechatIMG187](https://user-images.githubusercontent.com/60567905/236096983-65947c88-3b56-44c8-8eab-8b3f85386cf8.png) 
## Parts List
| Part Name      | Count | Comment   |
| -------------- | ----- | --------- |
| Mbed           | 1     | LPC 1768  |
| Raspberry Pi 4 | 1     |           |
| Pi camera v2.1 | 1     |           |
| Dual H-bridge  | 1     | TB6612FNG |
| Gearbox motor  | 2     | Dagu HiTech Ele - 140 RPM |
| Sonar sensor   | 1     | HC-SR04   |
| ToF sensor     | 1     | VL53L0X   |
| Battery pack   | 1     | 4x1.5V AA batteries for motors and sensors |
| Power bank     | 1     | with 5V output for Pi and mbed |

## Hardware Setup Guide
### Connection Guide

MBed Setup:

Follow the schematic below to connect the electronics to the Mbed controller. Mbed is powered by connecting a USB cable from the Raspberry Pi. Note that the [SONAR sensor](https://os.mbed.com/users/4180_1/notebook/using-the-hc-sr04-sonar-sensor/) is used for back detection and the [ToF sensor](https://www.adafruit.com/product/3317) for the front. The microcontroller is connected to the H-Bridge, which is then used to control two DC motors. 

Raspberry Pi Setup:

Attach the Pi camera to Rasberry Pi 4's CSI connector. Ensure the Mbed is connected to Pi via USB serial port – this is the primary way for Pi to control and power Mbed. Connect the power bank to supply power for the Raspberry Pi. Follow the instruction below for Rasberry Pi set up on the software side. 

### Schematic
<img width="1408" alt="Block Diagram" src="https://user-images.githubusercontent.com/54925336/236103868-e79b08c2-da1c-4ac0-91b4-c205ca14da4a.png">

![image](https://user-images.githubusercontent.com/76977158/236108354-48ddecd8-da30-41fc-a845-4bd856eebb52.png)



## Software Configuration Guide
### Setting up Mbed
To set up the Mbed LPC1768, first connect it to your computer using a USB cable. The device should appear as a USB mass storage device on your computer. Next, create an account on the Mbed website ([os.mbed.com](https://os.mbed.com/)). Once you've created an account, you can access the Keil Studio Cloud. Import our project into the cloud compiler and download it to your Mbed.

Make sure to double-check that the .bin file has been downloaded to your Mbed before unplugging the USB cable. Once you've confirmed that the file is present, unplug the USB cable and power the Mbed using an external power source. In this project, we are using the Raspberry Pi to supply power to the Mbed. With these steps completed, your Mbed LPC1768 should be ready for use.

### Setting up the Raspberry-Pi
Make sure the Raspbian OS is installed in your Raspberry-Pi. You can access the Raspberry Pi by connecting it to a monitor via an HDMI cable, using [VNC viewer](https://www.realvnc.com/en/connect/download/viewer/), using ssh, or any other methods. To get the server to work, your Pi and the device you use to access the controller must be connected to the same network.

To see if the mbed is connected to the Pi, enter `ls /dev/ttyACM`. If you see something like `/dev/ttyACM0`, your mbed is connected to the Pi successfully. If you found out the device id is something else by plugging and unplugging Mbed, you also may change the device id on line 13 in [`robot_control.py`](https://github.com/H-Anduril/Robot_Control_System_RoboNav/blob/main/pi/robot_control.py).

### Setting up the server
Clone this repository to your working directory using `git clone https://github.com/H-Anduril/Robot_Control_System_RoboNav.git`.

Install required libraries by entering `sudo pip3 install picamera opencv-python numpy flask flask-session digitalio pyserial`

Run `ifconfig` to look up the Pi's IP address. Since we are connecting through WIFI, look in the part labelled 'wlan'.
![image](https://user-images.githubusercontent.com/64944847/236088535-a3231220-343c-435e-8713-dd0d501dd3f4.png)

In this case, the IP address we'll be using is `192.168.88.213`.

The main control scripts are `robot_control.py` and `camera_control.py`. `robot_control.py` sends control signals to mbed and `camera_control.py` hosts the video livestream. `camera_server.py` and `robot_server.py` are the servers that support the control scripts.
In `camera_server.py` line 53 under `start_server()` and `robot_server.py` line 39 under `start_server()`, update the parameter `host='0.0.0.0'` with the IP you retrieved from the outputs of `ifconfig`. In our example, this parameter will be updated to `host=192.168.88.213`.

To run the robot control system, open two terminal windows. Run `python3 camera_control.py` in one termial and `python3 robot_control.py` in the other. Then, go to `your_ip_address:8000` in a browser window to access the robot controller, and go to `your_ip_address:8080` in another browser window to access the livestream from the car. `your_ip_address` is the IP address you found after running `ifconfig`.

If any of the command throws error like `port already in use`, change `port` parameter in `camera_server.py` line 53 under `start_server()` and `robot_server.py` line 39 under `start_server()` to something else, such as `port=5000`.

If the servers are set up correctly, the web pages should look like below:
<img width="1583" alt="image" src="https://user-images.githubusercontent.com/60567905/236109706-e7c34439-893d-4c4b-b768-6116358316f5.png">

## Demo
[Collision detection and navigation demonstration video](https://youtu.be/rGJE9L_R20w)

## Source Code
### On mbed
All required code are in the [Mbed Code](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/tree/main/Mbed%20Code) folder. You can use online Keil Studio to open it.

### On raspberry pi
All required code are in the [pi](https://github.com/H-Anduril/ECE4180_Sp23_FinalProject/tree/main/pi) folder.

## Achievements and Future Directions
The following are achieved in this project:
* Effective front and back collision detection
  * through ToF and sonar sensors
* Precise motion control with the web server
  * functions include foward, backward, turn left, and turn right
* Camera real-time streaming

Further improvements may include:
* Streaming with higher frame rate
  * consider using other smaller, efficient server backend
* Higher mobility
  * consider using four mecanum wheels to achieve omnidirectional motions
* Keyboard support on web interface