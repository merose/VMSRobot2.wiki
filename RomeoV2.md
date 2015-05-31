For the Spring 2015 robot, we'll be using a microcontroller board called the DFRobot Romeo v2. It is compatible with the Arduino Leonardo board, but has special circuitry to make it simpler to wire and control motors, servos, and sensors in a small robot.

![[Romeo V2 image|images/romeo-v2.png]]

The board is manufactured by [DFRobot](http://www.dfrobot.com), a Chinese company that makes and sells various products of interest to robot builders. You can find more about the Romeo v2 on the [Romeo v2 Wiki](https://www.dfrobot.com/wiki/index.php?title=Romeo_V2-All_in_one_Controller_%28R3%29_%28SKU:DFR0225%29) page.

## Why Not the Arduino Uno?

You may have heard more about the Arduino Uno microcontroller, one of the newest in a line of products from the Italian Arduino company. For the fall iteration of the VMS robotics elective, we did use an Uno. For the spring I wanted to use DC motors, so we need a motor driver. The Romeo has a built-in motor driver, so it was a better choice.

## Programming the Romeo

To write programs using the Aduino IDE, you need to select as a board Arduino Leonardo. The Romeo is fully compatible with the Leonardo-style Arduino board.
