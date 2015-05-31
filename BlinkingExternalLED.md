You can also control an LED placed on the breadboard. There is a little more work to do, however, because you cannot put power through an LED without some additional resistance or you'll burn it out.

1. Peel the backing off the sticky tape on the back of the breadboard, and stick it on your robot to the right of the Romeo board.  
![Image of breadboard next to robot, in its packaging](images/IMG_0770.jpg)  
![Image of peeling backing off of breadboard](images/IMG_0771.jpg)  
![Image of installed breadboard](images/IMG_0772.jpg)
1. Load the "Blink" example again. (File > Examples > 01.Basic > Blink) Upload it to your robot and make sure the on-board LED blinks on and off, once per second.
1. Turn off the Arduino power switch and disconnect it from your computer. Never make connections while the power is connected. You may be able to damage the Arduino if you were to make connections while the power is on.  
Here are some diagrams of how we are going to connect the LED to the Arduino. The diagram on the left shows the Arduino, the breadboard, the LED and a 330 Ohm resistor, and the wires required to connect the power and signal to the Arduino. The diagram on the right is called a schematic diagram. It shows symbols for the computer, the LED, and the resistor instead of pictures of them.  
![Breadboard image of external LED](images/external-led_bb.png)  
![Schematic diagram of external LED](images/external-led_schem.png)
1. Take a white and black wire and connect the +5V (white wire) and GND (ground, black wire) from the red rail on the Arduino to the red and blue rails on the breadboard.
1. Connect an LED across pin rows n and m. Notice that one lead of the LED is longer than the other. The longer lead is the positive side that you will connect to pin D13. The shorter lead will connect to the resistor and then to ground.  
![Image of LED connections](images/electronics_led_diagram.png)
1. Tear off one more wire from the ribbon cable and connect pin D13 from the Arduino to the plus side of the LED.
1. Connect a 330 Ohm resister from the minus side of the LED to the blue rail (ground).  
![Image of fully-connected external LED](images/IMG_0774.jpg)
1. Turn on the robot power. Both the LED on the Arduino board and the external LED should blink.
1. Turn off the robot power.

## Other Things the Arduino Can Do

* Read digital inputs
* Write analog outputs (voltage levels between 0V and +5V)
* Read analog inputs (voltages between 0V and +5V are converted to numbers between 0 and 1023)
* Read digital pulses and give the pulse duration, in microseconds
* Delay a number of microseconds
* Control servo motors
* Print text to the computer 

Programs for the Arduino can also make decisions and iterate actions, and read and write variables. They can also do mathematical calculations involving integers or other numbers.

You can look at the reference information on all Arduino functions on the Arduino web site under the Reference tab.

## Exercises

Digital pins 3, 5, 6, 9, 10, and 11 have a small indicator next to them that indicates they support pulse width modulation (PWM). This allows sending intermittent pulses of +5V instead of continuous +5V (HIGH). You can send these pulses using the `analogWrite` function.

1. Change the wiring to the external LED to use pin 11 by moving the wire and changing 13 to 11 in the sketch. What happens when you replace the `digitalWrite(11,HIGH)` with `analogWrite(11,100)`? Try other values between 0 and 255.
1. Can you write a program to light the LED from bright to dim to off, repeatedly, at one second intervals?

