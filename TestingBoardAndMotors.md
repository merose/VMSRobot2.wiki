In this lesson you will test the basic assembly you've done, making sure the microcontroller has power and operates correctly, and that the motors are wired correctly.

## Testing the Battery Power

1. Double-check that the black lead from the battery holder is connect to "–" (also labeled GND) and the red lead to "+" (M–VIN).
1. Ensure that the black side switch on the Romeo microcontroller is in the OFF position, toward the front of the robot.
1. Install 6 AA batteries into the battery holder.
1. Turn the slide switch to the ON position. Verify that the red "ON" LED turns on at the left of the Romeo.
1. Turn off the robot.

If the power light does not come on, double check the wiring of the battery holder and the direction of the batteries.

## Installing the Arduino Software
You need to install the Arduino IDE. The DFRobot Romeo v2 microcontroller on the robot is compatible with the Arduino Leonardo board.

1. Go to the [Arduino download page](http://www.arduino.cc/en/Main/Software).
1. Download the latest IDE installer for your platform.
1. Run the installer to install the IDE.
1. Connect the robot to your computer using the USB cable.
1. Start the Arduino IDE.
1. In the Tools menu select Board > Arduino Leonardo.
1. In the Tools menu under Serial Port, select the serial port for your Romeo, usually "COM3" on Windows and "/dev/ttt.usbmodemnnnn" on the Mac.
1. Open an example sketch called "Blink" by going to the File menu, and selecting File > Examples > 01.Basic > Blink.
1. Check the program for errors by clicking the checkmark icon, as shown below. (There shouldn't be any errors since this is an Arduino example program!)
1. Upload the program to your robot by clicking the right error icon, as shown below. On Windows, additional drivers may install at this point. That is normal.
1. Verify that the white LED on the left of the Romeo board blinks on and off.

![Image of Blink sketch](images/blink-sketch.png)
