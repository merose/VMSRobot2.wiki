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
