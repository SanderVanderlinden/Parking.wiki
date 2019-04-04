## Connecting a sensor

The next thing we'll do is making a circuit with a HC-SR04 Ultrasonic Sensor and 2 led's.

### The sensor has 4 pins:

*   VCC: We connected this pin with a 5V pin on a raspberry Pi, feel free to connect this pin to another 5V power source.
*   Trig : Connect this pin to the D0 pin on your arduino
*   Echo: Connect this pin to the D1 pin on your arduino
*   GND: Connect this pin to a GND pin on your arduino
 
### How Does it Work?

The ultrasonic sensor uses sonar to determine the distance to an object. Here’s what happens:

1. The transmitter (trig pin) sends a signal: a high-frequency sound.
2. When the signal finds an object, it is reflected and…
3. … the transmitter (echo pin) receives it.

### The leds
Connect the green led to pin D2 on your arduino, complete the circuit by connecting it back to the GND, use a resistor if needed (the arduino pins are 3.3V).

Do the same thing for the red led to pin D3.

Now your circuit is complete, you can power it and upload some code to the arduino.

### The code
[Read through the following code](https://github.com/SanderVanderlinden/Parking/blob/master/connecting-a-sensor.txt), make sure that you understand it. Then paste it into your Arduino IDE and upload it to the Arduino. (upload by clicking the arrow button in the top left corner)

### The result

Now the red ledshould light up when the sensor detects something less than 4cm away, otherwise the green led should turn on.

Also, data is printed to the serial monitor, which can be seen when opened in the IDE (Tools --> Serial Monitor)

[Next part: Connecting two sensors](https://github.com/SanderVanderlinden/Parking/wiki/Connecting-two-sensors)