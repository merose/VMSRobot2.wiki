## Reading Digital Inputs

You can also read voltages set by external circuitry. The easiest is to detect whether there is voltage or not, in other words to read a 0 or a 1, depending on whether positive voltage is present.

![Image of breadboard circuit for external switch](images/reading-a-switch_bb.jpg)  
![Image of breadboard circuit for external switch](images/reading-a-switch_schem.jpg)

1. Connect the button across two free rows near the middle of the breadboard.
1. Connect a 10K Ohm resistor from one side of the button to the ground rail (blue).
1. Connect pin D12 from the Arduino to the same side of the button.
1. Connect the other side of the button to the +5V rail (red).  
![Image of breadboard circuit for external switch](images/IMG_0775.jpg)
1. Open the Blink example in the Arduino IDE via File > Examples > 01.Basic > Blink.
1. Save the sketch to a new file called ButtonBlink by using File > Save As...
1. Add this line to the bottom of the setup() function to indicate that we will read the button input on digital pin 12:  
<pre>pinMode(12, INPUT);</pre>
1. Modify the loop() code to put a decision around the blinking code like this:

<pre>
    void loop() {
      // Blink only if the button is pressed.
      if (digitalRead(12) == HIGH) {
        digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
        delay(1000);               // wait for a second
        digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
        delay(1000);               // wait for a second
      }
    }
</pre>

![Image of breadboard circuit for external switch](images/IMG_0776.jpg)

### Exercises

1. Change the code so the LED blinks unless you push the button.
1. Add logic to the code so that you can start the LED blinking by pressing the button and releasing it, and then stop blinking by pressing the button and releasing it. You may find it easiest to add a variable to keep track of whether the LED should blink, and an if-statement to detect the button press. Once the button is pressed, you should have a while-loop to wait for it to be released. (See below if you need hints.)

## Conditional and Looping Statements

C++ allows you to make decisions by using something called an if-statement. For example, this code turns pin !3 HIGH if a button press is detected on pin 12.

    if (digitalRead(12) == HIGH) {
      digitalWrite(13, HIGH);
    }
    
Notice that the parentheses around the test are required. The curly braces aren't strictly required but are a good idea.

You can also repeat some actions as long as something is true. For example, this code Delays by doing nothing so long as pin 12 is HIGH, perhaps because of a button press.

    while (digitalRead(12) == HIGH) {
      // Do nothing
    }

Notice that the body of the loop, inside the braces, is just a comment. It's always a good idea to tell the reader that you are intentionally doing nothing. Otherwise they may think you forgot some code.
Exercise Solution

Since the last exercise is a lot harder if you don't already know some C++, you might want to refer to this solution:

    int blinking = 0;
    
    void loop() {
      if (digitalRead(12) == HIGH) {
        // Wait for the button to be released.
        delay(100);
        while (digitalRead(12) == HIGH) {
          // Do nothing
        }
        blinking = !blinking;
      }
    
      if (blinking) {
        digitalWrite(13, HIGH);
        delay(250);
        digitalWrite(13, LOW);
        delay(250);
      }
    }

Notice that you may have to hold the button down for as much as half a second to stop the blinking, since we don't look at the button while we're doing the actual blinking. The LED is on for 1/4 second and off for 1/4 second. (250 ms)

## Pull-Ups and Pull-Downs

Why do we need a resistor in the above connections? It turns out you can't connect components to a digital input on the Arduino unless you leave a path for electricity to go somewhere. This is because to read the input, the Arduino must emit a little current, and this current has to have somewhere to go. If it doesn't, and if the external components aren't supplying current with a known voltage, then the input will float. This means that it could be read as a LOW or a HIGH by the Arduino libraries, and it could randomly move between LOW and HIGH at will.

## Pull-Down Resistors

The resistor in the diagram above is called a pull-down resistor, because it's connected between a digital input and ground. It's a fairly high resistance value, 10 KΩ. If the switch supplies +5V (when it's pressed), then the high resistance value will cause the voltage to be high at pin 12 so we read a HIGH value. If the switch is not pressed, then pin 12 is connected to GND (0V), so pin 12 reads LOW.

## Pull-Up Resistors

You can also connect inputs to +5V through a resistor, which is then called a pull-up resistor. In that case the wiring of the switch must change. Depressing the switch must connect pin 12 to GND instead of +5V. This is a perfectly good way of reading the switch, but it will invert the sense: pin 12 will read LOW when the switch is depressed and HIGH when it's not depressed.
