dIn this lesson you will modify example sketches to achieve new goals.

## The Structure of Arduino Sketches

Programs for an Arduino microcontroller are called sketches. This is an Arduino term that isn't as widely used outside the world of Arduino programming, so I may call them sketches or slip up and call them programs.

Let's look more closely at the Blink example sketch.

    int led = 13;
    
    // the setup routine runs once when you press reset:
    void setup() {
      // initialize the digital pin as an output
      pinMode(led, OUTPUT);     
    }
    
    // the loop routine runs over and over again forever:
    void loop() {
      digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
      delay(1000);               // wait for a second
      digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
      delay(1000);               // wait for a second
    }

Some lines starting with // in the original have been removed. Those are comment lines that serve to explain how the program works, but they do not add any instructions to the robot.

<dl>
<dt><code>int led = 13;</code></dt>
<dd>This line defines a <i>variable</i>, which is like a box to hold a number. In this sketch the value of the variable never changes, it always has the value 13, which is an Arduino digital pin number that can be used to control an LED on the Romeo board.</dd>

<dt><code>void setup() {...}</code></dt>
<dd>These lines define a <i>function</i>, which is a collection of instructions for the robot. The <code>setup</code> function is run once, at the beginning, to initialize the robot state.</dd>

<dt><code>pinMode(led, OUTPUT);</code></dt>
<dd>This instruction tells the Romeo board that we will be using pin 13 for output. In other words, we will change the voltage on pin 13 from 0V to +5V to control something, in this case a white LED on the Romeo board that is connected to digital pin 13.</dd>

<dt><code>void loop() {...}</code></dt>
<dd>These lines define another function called <code>loop</code>. In an Arduino sketch, after running the <code>setup</code> function,  the <code>loop</code> function is called repeatedly, as fast as possible, forever. Anything you want to repeat can be placed in the <code>loop</code> function.</dd>

<dt><code>digitalWrite(led, HIGH);</code></dt>
<dd>This instruction changes the voltage on pin 13 to +5V, turning on the LED. You can also write <code>LOW</code> to change the voltage to 0V, which will turn off the LED.</dd>

<dt><code>delay(1000);</code></dt>
<dd>This instruction causes the sketch to pause for 1000 milliseconds (1 second). You can delay any amount of time you want, from 1 ms to 32,768 ms, about 33 seconds.</dd>

## Details About the Built-in LED

All Arduino boards have an on-board LED connected to digital pin 13. You can turn the LED on by writing a HIGH (+5V) value using `digitalWrite()` to pin 13, and turn it off by writing LOW.

LEDs need resistors connected in-line to limit the amount of current flowing. The board provides a resistor for you. Later, when we control an external LED, we'll have to also add an external resistor.

## Changing Blink Timing

1. Again open the Blink example by going to File > Examples > 01.Basics > Blink.
1. Save the sketch to a new file using "File > Save As...". You can name it whatever you like, perhaps "MyBlink".

Let's look at the example again. The main work is in the `loop()` function:

    void loop() {
      digitalWrite(led, HIGH);
      delay(1000);
      digitalWrite(led, LOW);
      delay(1000);
    }

This code is run repeatedly, forever. It first changes the voltage level on the "led" pin (which is defined to be 13 earlier in the program) to HIGH, or +5 Volts. Then it waits 1000 milliseconds, then changes the voltage level to LOW (zero Volts), and then waits another 1000 ms. This sequence of four steps is run as fast as possible, forever.

### Challenge 1: Fast Blinking

Modify the program to blink the LED on and off twice as fast.

### Challenge 2: Uneven Blinking

Modify the program to blink the LED on for 2 seconds, then off for 1/2 second.

## Details About the Motor Control

The DFRobot Romeo v2 has a built-in motor driver circuit that can control two electric motors. The circuitry is hard-wired to use digital pins 4–7 for control, as follows:

<table style="border-collapse:collapse;border-color:rgb(136,136,136);border-width:1px" cellspacing="0">
<tbody>
<tr>
<td style="width:61px;height:17px"><b>&nbsp;Pin</b></td>
<td style="width:117px;height:17px"><b>&nbsp;Usage</b></td>
</tr>
<tr>
<td style="width:61px;height:33px">&nbsp;4
</td>
<td style="width:117px;height:33px">&nbsp;M1 direction
</td>
</tr>
<tr>
<td style="width:61px;height:17px">&nbsp;5</td>
<td style="width:117px;height:17px">&nbsp;M1 speed
</td>
</tr>
<tr>
<td style="width:61px;height:17px">&nbsp;6</td>
<td style="width:117px;height:17px">&nbsp;M2 speed
</td>
</tr>
<tr>
<td style="width:61px;height:17px">&nbsp;7</td>
<td style="width:117px;height:17px">&nbsp;M2 direction
</td>
</tr>
</tbody>
</table>

The two direction pins are controlled by using `digitalWrite()` with a value of HIGH or LOW. The way we wired the motors in class, HIGH means forward for both motors and LOW means backward, but if you wire the motors the opposite way it will reverse the sense.

The speed pins are controlled by using `analogWrite()` with a value from 0 (stopped) to 255 (full power). You'll notice that you can't use values smaller than some threshold, maybe about 50, because the motor will stall.

For example, this code drives both motors forward at top speed:

    digitalWrite(4, HIGH);
    analogWrite(5, 255);
    digitalWrite(7, HIGH);
    analogWrite(6, 255);

Since we may want to change motor speeds in various ways in a sketch, and since we may want to go backward or forward, all the example sketches from this point forward will isolate the motor control into a function called `setSpeed`. This function will take two values, the desired speeds of the left and right motors, as integer values from -255 (full reverse) to +255 (full forward). So instead of using the clumsy code above, our sketches would use this code instead:

    setSpeed(255, 255); // Drive full speed ahead.

You may want to look at the `setSpeed` function in more detail in the DriveForward example, below.

## Driving Forward
In these challenges, you will first try out an example that drives the robot forward, the modify it to change the robot's behavior.

1. Open the example program File > Examples > VMSRobot2 > DriveForward.
1. Check the program for errors.
1. Upload the program to your robot.
1. Disconnect the USB cable from the robot
1. Pick a spot on the floor where the robot can drive straight for a couple of meters.
1. Turn on the power, place it on the floor, and press S1. The robot should drive forward for 5 seconds and stop.

### Challenge 3: Driving to the Left and Right

Save the DriveForward program to a new name using Save As..., then modify the program to drive for 5 seconds in a curve to the left. Then modify the program to drive in a curve to the right.

### Challenge 4: Turning in Place

Modify the program to pivot in place to the left and right.

### Challenge 5: There and Back

Modify the program to drive forward, turn around 180 degrees, then drive back, more-or-less to its starting point. (Don't worry if you can't get back to exactly the same spot. Later, we'll add sensors to help.)

### What Else Can You Do?

Make up your own challenge. Can you drive in a circle? A triangle? Zig-zag?
