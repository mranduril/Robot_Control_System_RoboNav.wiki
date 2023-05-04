# Robot Control System (aka RoboNav)
#### Team Members: Hanran Wu, Yuhan Li, Jiacheng Zhang, Bozhou Lu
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
What a cool idea to control your robot car from a long distance? We created this Robot Control System which consists of a car that is able to move forward, backward, and turn left and right -- as what a car should do. Moreover, we added a camera and a web-based control system that communicate with the robot through WIFI so that you will be able to control the car and know where your car is at a distance away from you. Also, a distance sensor and a SONAR are provided to stop the car when it is about to hit some obstacles -- we know you are excited, but still be careful!

![WechatIMG187](https://user-images.githubusercontent.com/60567905/236096983-65947c88-3b56-44c8-8eab-8b3f85386cf8.png)
<img width="1408" alt="Block Diagram" src="https://user-images.githubusercontent.com/54925336/236102818-c6980bc1-23cd-4690-8384-2687b37118f9.png">
## Parts List
| Part Name      | Count | Comment   |
| -------------- | ----- | --------- |
| mbed           | 1     | LPC 1768  |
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

Follow the schematic below to connect the electronics to the Mbed controller. Note that the [SONAR sensor](https://os.mbed.com/users/4180_1/notebook/using-the-hc-sr04-sonar-sensor/) is used for back detection and the [LIDAR ToF sensor](https://www.adafruit.com/product/3317) for the front. The microcontroller is connected to the H-Bridge, which is then used to control two DC motors. 

PI Setup:

Attach the Pi camera to Rasberry PI 4's CSI connector. Ensure the Mbed is connected to PI via USB serial port – this is the primary way for PI to control Mbed. Follow the instruction below for Rasberry PI set up on the software side. 

### Schematic
![image](https://user-images.githubusercontent.com/76977158/236095342-4877f690-e5a0-46f3-82af-b5f8e9718a56.png)



## Software Configuration Guide
### Setting up Mbed
To set up the Mbed LPC1768, first connect it to your computer using a USB cable. The device should appear as a USB mass storage device on your computer. Next, create an account on the Mbed website ([os.mbed.com](https://os.mbed.com/)). Once you've created an account, you can access the Keil Studio Cloud. Import our project into the cloud compiler and download it to your Mbed.

Make sure to double-check that the .bin file has been downloaded to your Mbed before unplugging the USB cable. Once you've confirmed that the file is present, unplug the USB cable and power the Mbed using an external power source, such as a power bank. With these steps completed, your Mbed LPC1768 should be ready for use.

### Setting up the Raspberry-Pi
Make sure the Raspbian OS is installed in your Raspberry-Pi. You can access the Raspberry Pi by connecting it to a monitor via an HDMI cable, using [VNC viewer](https://www.realvnc.com/en/connect/download/viewer/), using ssh, or any other methods. To get the server to work, your Pi and the device you use to access the controller must be connected to the same network.

To see if the mbed is connected to the Pi, enter `ls /dev/ttyACM`. If you see something like `/dev/ttyACM0`, your mbed is connected to the Pi successfully.

### Setting up the server
Clone this repository to your working directory using `git clone https://github.com/H-Anduril/ECE4180_Sp23_FinalProject.git`.

Install required libraries by entering `sudo pip3 install picamera opencv-python numpy flask flask-session digitalio pyserial`

Run `ifconfig` to look up the Pi's IP address. Since we are connecting through WIFI, look in the part labelled 'wlan'.
![image](https://user-images.githubusercontent.com/64944847/236088535-a3231220-343c-435e-8713-dd0d501dd3f4.png)

In this case, the IP address we'll be using is `192.168.88.213`.

The main control scripts are `robot_control.py` and `camera_control.py`. `robot_control.py` sends control signals to mbed and `camera_control.py` hosts the video livestream. `camera_server.py` and `robot_server.py` are the servers that support the control scripts.
In `camera_server.py` line 53 under `start_server()` and `robot_server.py` line 39 under `start_server()`, update the parameter `host='0.0.0.0'` with the IP you retrieved from the outputs of `ifconfig`. In our example, this parameter will be updated to `host=192.168.88.213`.

To run the robot control system, open two terminal windows. Run `python3 camera_control.py` in one termial and `python3 robot_control.py` in the other. Then, go to `your_ip_address:8000` in a browser window to access the robot controller, and go to `your_ip_address:8080` in another browser window to access the livestream from the car. `your_ip_address` is the IP address you found after running `ifconfig`.

If any of the command throws error like `port already in use`, change `port` parameter in `camera_server.py` line 53 under `start_server()` and `robot_server.py` line 39 under `start_server()` to something else, such as `port=5000`.

## Demo
[Collision detection and navigation demonstration video](https://youtu.be/rGJE9L_R20w)

## Source Code
### On mbed (make sure to include dependencies in this repo along with the following main code)
```c
#include <stdio.h>
#include "mbed.h"
#include "rtos.h"
#include "ultrasonic.h"
#include "XNucleo53L0A1.h"
#include "Motor.h"

volatile int sonarDistance = 0;
volatile uint32_t ToFDistance = 0;
volatile int forward = 0;
volatile int backward = 0;
volatile int left = 0;
volatile int right = 0; 
volatile int forwardEnabled = 1;
volatile int backwardEnabled = 1;

Motor motor1(p23, p12, p8); // pwma, fwd (AIN1), rev (AIN2)
Motor motor2(p22, p11, p10); // pwmb, fwd (BIN1), rev (BIN2)

Serial pc(USBTX, USBRX); 

RawSerial  pi(USBTX, USBRX);

DigitalOut led1(LED1);

DigitalOut shdn(p26);
// This VL53L0X board test application performs a range measurement in polling mode
// Use 3.3(Vout) for Vin, p28 for SDA, p27 for SCL, P26 for shdn on mbed LPC1768

//I2C sensor pins
#define VL53L0_I2C_SDA   p28
#define VL53L0_I2C_SCL   p27

static XNucleo53L0A1 *board=NULL;

void dist(int distance)
{
    pc.printf("Back Distance %d mm\r\n", distance);
}

ultrasonic mu(p6, p7, .1, 1, &dist); // trig, echo, updateSpeed. timeout

void Sonar(void const *argument) {
    mu.startUpdates();
    while(1)
    {
        mu.checkDistance();
        sonarDistance = mu.getCurrentDistance();
        Thread::wait(500);
    }
}

void ToF(void const *argument) {
    int status;
    uint32_t distance;
    DevI2C *device_i2c = new DevI2C(VL53L0_I2C_SDA, VL53L0_I2C_SCL);
    /* creates the 53L0A1 expansion board singleton obj */
    board = XNucleo53L0A1::instance(device_i2c, A2, D8, D2);
    shdn = 0; //must reset sensor for an mbed reset to work
    Thread::wait(100);
    shdn = 1;
    Thread::wait(100);
    /* init the 53L0A1 board with default values */
    status = board->init_board();
    while (status) {
        pc.printf("Failed to init board! \r\n");
        status = board->init_board();
    }
    //loop taking and printing distance
    while (1) {
        status = board->sensor_centre->get_distance(&distance);
        if (status == VL53L0X_ERROR_NONE) {
            ToFDistance = distance;
            pc.printf("Front Distance=%ld mm\r\n", distance);
        }
        Thread::wait(500);
    }
}
 
void dev_recv()
{
    char temp = 0;
    led1 = !led1;
    while(pi.readable()) {
        temp = pi.getc();
        if (temp=='0') { // forward
            forward = 1; 
            backward = 0;
            left = 0;
            right = 0;
        } else if (temp=='1') { // backward
            forward = 0;
            backward = 1;
            left = 0;
            right = 0; 
        } else if (temp=='2') { // left
            forward = 0; 
            backward = 0;
            left = 1;
            right = 0;
        } else if (temp=='3') { // right
            forward = 0; 
            backward = 0;
            left = 0;
            right = 1; 
        } else if (temp=='4') { // no button pushed
            forward = 0; 
            backward = 0;
            left = 0;
            right = 0; 
        }
    }
}
void piControl(void const *args) {
    pi.baud(9600);
    pi.attach(&dev_recv, Serial::RxIrq);
    while(1) {
        sleep();
    }
}

int main() {
    Thread t1(Sonar);
    Thread t2(ToF);
    Thread t3(piControl);

    while(1) {
        if (ToFDistance <= 300 && sonarDistance <= 300) { // can only turn left or right
            forwardEnabled = 0;
            backwardEnabled = 0;
        } else if (ToFDistance <= 300 && sonarDistance > 300) { // backward, left, right enable
            forwardEnabled = 0;
            backwardEnabled = 1;
        } else if (ToFDistance > 300 && sonarDistance <= 300) { // forward, left, right enable
            forwardEnabled = 1;
            backwardEnabled = 0;
        } else { // forward, backward, left, right enable
            forwardEnabled = 1;
            backwardEnabled = 1;
        }

        if (forward && forwardEnabled) { // hold the forward button and no obstacles at the front
            motor1.speed(0.5);
            motor2.speed(0.5);
        } else if (backward && backwardEnabled) { // hold the backward button and no obstacles behind the car
            motor1.speed(-0.5);
            motor2.speed(-0.5);
        } else if (left) { // hold the left button
            motor1.speed(-0.4);
            motor2.speed(0.4);
        } else if (right) { // hold the right button
            motor1.speed(0.4);
            motor2.speed(-0.4);
        } else { // no buttons pushed (idle state)
            motor1.speed(0.0);
            motor2.speed(0.0);
        }
    }
}
```

### On raspberry pi

## Summary and Future Direction
