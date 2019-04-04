## Connecting two sensors

now we completed the circuit with 1 sensor, we're going to add another sensor. Don't remove anything from the previous part, because we're going to build on the fundamentals we already created.

### The second sensor also has 4 pins:

*   VCC: We connected this pin parallel to the other sensors power source, feel free to connect this pin to another 5V power source.
*   Trig : Connect this pin to the D4 pin on your arduino
*   Echo: Connect this pin to the D5 pin on your arduino
*   GND: Connect this pin to a GND pin on your arduino
 
### The leds
Connect the green led to pin D6 on your arduino.
Connect the green led to pin D7 on your arduino.

Now your circuit is complete, you can power it and upload some code to the arduino.

### The code
[Read through the following code](https://github.com/SanderVanderlinden/Parking/blob/master/connecting-two-sensors.txt), make sure that you understand it.

In order to omit the 2 sensors interfering with each other, there is some delay between the activation of these in the code.

Paste the code into your Arduino IDE and upload it to the Arduino.

### The result
Now both sensors should work. Notice the trigger distance for both is different, because we coded it this way. try to play with the distances at which the led's change and play around with the code.

[next part: Connect with the internet](https://github.com/SanderVanderlinden/Parking/wiki/Connect-with-the-internets)