In this lesson you will modify example sketches to achieve new goals.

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
