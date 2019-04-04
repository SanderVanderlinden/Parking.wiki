Welcome to the Parking wiki!

**overview:**
1. introduction and setup (you are on this page)
2. [Connecting a sensor](https://github.com/SanderVanderlinden/Parking/wiki/Connecting-a-sensor)
3. [Connecting two sensors](https://github.com/SanderVanderlinden/Parking/wiki/Connecting-two-sensors)
4. [Connect with the internet](https://github.com/SanderVanderlinden/Parking/wiki/Connect-with-the-internet)
5. [Setup Watson](https://github.com/SanderVanderlinden/Parking/wiki/Setup-Watson)
6. [Connect with Watson IBM](https://github.com/SanderVanderlinden/Parking/wiki/Connect-with-Watson-IBM)

# Smart parking with WATSON IBM

This is a tutorial to simulate a small parking.
For this project the following list of items is used (feel free to swap out some of these for similar objects): 
* An account on Watson IBM
* A computer
* Raspberry Pi 3
* Arduino ESP8266MOD
* 2 x Ultrasonic Distance Sensor - HC-SR04
* 2 red LED's
* 2 green LED's
* A lot of wires and cables to connect everything
* 1 or more breadboards

## setting up the project

If you've never made an electric circuit before, [try to make one with the arduino and a single LED with this guide](http://www.circuitbasics.com/arduino-basics-controlling-led/):

First download the Arduino IDE to ensure that you have the latest software version: [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software). Then select your operating system and download the latest software release of the Arduino IDE.

Firstly open the Arduino IDE

Go to files and click on the preference in the Arduino IDE

![](http://1.bp.blogspot.com/-OV1A_EMzm00/VnPsxvqxr_I/AAAAAAAAAuI/qlswMsf3Reo/s1600/preference.PNG)

copy the below code in the Additional boards Manager

_http://arduino.esp8266.com/stable/package_esp8266com_index.json_

click OK to close the preference Tab.

![](http://1.bp.blogspot.com/-u-opNqS4BiI/VnPuR5Pc5uI/AAAAAAAAAuU/wGg5PkYGE3M/s1600/board%2Bmanager.png)

After completing the above steps , go to Tools and board, and then select board Manager

![](http://1.bp.blogspot.com/-njmbyb_yr_U/VnPuv7WAjRI/AAAAAAAAAus/nj0gR7SyFuE/s1600/board%2Bmanager%2Bopen.PNG)

Navigate to esp8266 by esp8266 community and install the software for Arduino.

Close your Arduino IDE and open it again.
Congratulations, your software is now installed :)

[next part: Connecting a sensor](https://github.com/SanderVanderlinden/Parking/wiki/Connecting-a-sensor)