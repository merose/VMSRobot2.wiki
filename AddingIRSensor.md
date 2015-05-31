Now we need to add the infrared distance sensor onto the top of the servo and wire it up.

1. Insert the cable into the IR sensor.  
    ![Image of IR sensor in its packaging](images/IMG_0759.jpg)  
    ![Image of IR sensor with cable attached](images/IMG_0760.jpg)
1. Place a small piece of mounting tape on the bottom of the sensor.  
    ![Image of IR sensor ready for mounting](images/IMG_0761.jpg)
1. Peel off the backing and affix the sensor to the servo horn so that the left side of the sensor is aligned with the servo axle.  
    ![Image of IR sensor mounted onto servo horn](images/IMG_0762.jpg)
1. Connect the sensor cable to the three pins on analog pin 3, matching the colors: red-to-red, black-to-black. The white wire will plug onto the blue pin.  
    ![Image of connected IR sensor](images/IMG_0763.jpg)
1. Take a cable tie and use it to tie down the sensor cable around the servo so it won't accidentally obscure the front of the sensor and give false readings. Then clip off the extra amount of cable tie.  
    ![Image of cable tie holding IR sensor cable](images/IMG_0764.jpg)
    ![Image of trimming the cable tie](images/IMG_0765.jpg)

## Testing the Distance Sensor

Now that the distance sensor is wired up, we can use it to sense objects. First, let's just display the value returned by the sensor.

1. Load the example program Files > Examples > VMSRobot2 > ShowDistance and upload it to the robot.
1. Open the serial monitor using Tools > Serial Monitor. Every second, the value returned from the sensor should be shown. The value will range from 0 (no object detected) to about 600 (object is under 2 inches away).

## Reading the Sensor

You read the sensor value using the Arduino function `analogRead()`. That function returns a number from 0 to 1023. This maps directly to a voltage from 0V to +5V, where 0 means 0V and 1023 means +5V. The voltage output from the IR sensor ranges from 0V to about +3V, which is why the maximum value is about 600.

### Challenge

How far away can an object be before you get a nonzero reading? How close do you get the maximum reading? What happens if you continue to get closer?

## Converting to a Distance Value

The IR sensor does not easily convert to an actual distance, unfortunately. First, the returned voltage value is not linear with distance, as you can see from this plot from the manufacturer's data sheet:

![Graph of IR sensor distance-to-voltage ratio](images/ir-sensor-graph.png)

Second, I've found that the sensors vary a bit, so to get accurate results you have to calibrate for the sensor you have. That's beyond the scope of this class. But if you want to get a rough feel for distance, I've found this formula works pretty well across multiple sensors. It's most accurate from about 4 to 12 inches away.

    distance in meters = 2.2 / analogRead(3);

## Dealing with Sensor Noise

You'll notice that the examples usually read the sensor multiple times. That's because this sensor, like many other hardware devices, occasionally gives a spurious reading, either way to close or far away. I've found that a good way to avoid acting on a false reading is to use what's called a median filter. You take three readings and choose the median of the three. This tends to suppress single spurious values, which is good enough for reading this sensor.

## Moving and Sensing

Now lets explore another example that moves the servo while reading the analog sensor.

1. Open the example File > Examples > VMSRobot2 > FindTarget and upload it to the robot.
1. The IR sensor should start panning back and forth. If you put your hand in front of the sensor, it will stop. If you move your hand around, it will pan until it finds your hand again.

### Challenge

The threshold sensor value for finding a target is defined in the example to be IR_THRESHOLD_VALUE=100.
Driving and Sensing

1. Open the example FIle > Examples > VMSRobot2 > AvoidHeadOn and upload it to the robot.
1. Disconnect the robot and turn on the robot power.
1. Place the robot on the ground and press switch S1. The robot should drive straight ahead until it senses an obstacle, then turn a bit to the left and drive forward again.

### Challenge
There is a definition in the example of DANGER_THRESHOLD as 90. That's the IR value which causes the robot to stop and turn. Change that value to make the robot get closer to an obstacle before stopping. How close can you get without running into things?

## Wandering, Using the Servo and Sensor

1. Open the example File > Examples > VMSRobot2 > Wander and upload it to the robot.
1. Again, disconnect the robot, turn on the power, set it on the ground and press S1. The robot should drive forward while panning the IR sensor left and right. It should do a reasonably good job of avoiding obstacles.

### Challenges
Examine the code for Wander. You'll notice that there are multiple angles specified in the array IR_ANGLES, and multiple thresholds in the array IR_THRESHOLD.

* Are the thresholds too large or small? If your robot is running into things, try adjusting the thresholds.
* Can you get by with looking at fewer angles? The example pans between 9 angles from +60 (60 degrees to the left) to –60 (60 degrees to the right). Try panning between +/– 45 degrees instead. (If you change the number of angles, make sure the IR_THRESHOLD array is adjusted, too, so the arrays continue to be equal in length.
* Can you drive faster and still avoid hitting things? The straight-ahead speed is currently 100. The maximum speed is 255. How fast can you go? Do you need to adjust the thresholds?
* How high a threshold value can you use? Can you get very close to objects before you turn? (You may need to slow down!)
