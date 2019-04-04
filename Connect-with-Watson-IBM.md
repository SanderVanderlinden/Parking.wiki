## Connect with Watson IBM

In this part, we will update our code to connect with Watson IBM. In the previous part is explained how to set this up. Now, we will need some parameters from the IBM cloud to make a connection with our Arduino.
 
### The code

[Use the following code](https://github.com/SanderVanderlinden/Parking/blob/master/connect-with-Watson-IBM.txt)
to send data from the two sensors to the IBM platform.

Read through it and fill in your own connection details. Check the serial monitor to see if everything succeeded.

The callback method handles data received from the cloud, be sure to check this.
The buildJSON method makes the JSON string to be forwarded to the cloud
The client.publish(...) method publishes the data to the cloud

### The result

Now, the sensors measure the time their ultrasonic soundwaves travel, then the data is transmitted to the arduino, where the distance is calculated with the measured time. The arduino checks if the data has changed to the prior loop and if the data has changed, the arduino sends the data to Watson IBM, where we process the data.

Watson IBM will return a JSON string, where the status of the parking spots is given. Our arduino will check the status of both parking spots he got from the cloud and will adjust the red and green leds according to the data it received. Our computer doesn't do anything anymore at this point and the process will keep on working when we unplug the arduino from our computer (given we connect it to another power supply).

**Sources:**
http://www.circuitbasics.com/arduino-basics-controlling-led/

https://www.instructables.com/id/Quick-Start-to-Nodemcu-ESP8266-on-Arduino-IDE/