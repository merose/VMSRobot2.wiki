Your robot can also make music! We’ll learn how to use a very simple piezoelectric buzzer to create tones.

## Making Music from a Computer

Well, it depends on what you call “music.” We’re going to use a com- ponent called a piezoelectric buzzer.

![Image of piezoelectric buzzer](images/Passive-Buzzer-5V-42-Ohms-228x228.jpg)

From the micro controller we’ll send a square wave of different frequencies. This causes a disk inside the buzzer to move back and forth at that frequency, creating a tone. However, there are several limitations with this approach:

* The tone isn’t very loud.
* It sounds somewhat raspy. This is because a square wave has a reedy, raspy quality. Real instruments generate differently shaped waveforms, which gives each its distinctive sound.
* You can’t play the sound while the robot is moving. This is because the timer that is used to generate the square wave conflicts with the timer used to control the speed of the left motor. (Actually, you can drive full speed with the left motor – you just can’t drive slower.)

## The Piezoelectric Effect

The piezoelectric effect is the ability of materials based on polar molecules, that is, molecules that have a positive charge on one end and a negative charge on the other, to line up based on their charge when an electric field is applied. This causes the material to lengthen
in one direction and shrink in others. Piezoelectric buzzers use that change in shape to generate sound waves.

![Image of expansion due to the piezoelectric effect](images/PiezEffect.jpg)

## Wiring the Buzzer
The buzzer is a round, black cylinder with two pins sticking out the bottom. We need to connect one pin to ground, and the other to a digital output that we can control from the micro controller.

1. Place the buzzer onto the breadboard, connecting one pin to the blue (GND) rail, and the other to any free row. (If your breadboard is flipped differently, you may have to use the rail on the other side of the breadboard. Just remember to connect the two ground rails of the breadboard together.)
2. Using a jumper wire torn from your ribbon of wires, connect digital pin 8 from the DF Robot Romeo to the same row on the bread- board.
3. In the Arduino IDE, open the example program File > Examples > 02.Digital > toneMelody.
4. Upload the program to your robot.

If everything worked, a simple melody should play.

## Wiring Details

![Breadboard images of the piezo buzzer](images/piezo-buzzer_bb.png)
![Schematic of the piezo buzzer](images/piezo-buzzer_schem.png)

## Challenges
The notes in the tune are entered in the array melody as NOTE C4, NOTE G3, NOTE G3, etc. These stand for C in the fourth octave, G in the third octave, etc.

![Image of an octave on a piano keyboard](images/Octave.png)

The durations of the notes are listed in the array noteDurations as 4, 8, 8, 4, etc. These are used as the denominator of a fraction of a second.

**Problem 1.** Can you make the tune play at half the speed? How about twice the speed?

**Problem 2.** Can you modify the melody and noteDurations arrays to play the tune twice?

**Problem 3.** Can you play a different tune? One possibility is Frere Jacques: C4, D4, E4, C4, C4, D4, E4, C4, E4, F4, G4, E4, F4, G4. Another possibility is Beethoven’s “Ode to Joy” from the finale of his Ninth Symphony: E4, E4, F4, G4, G4, F4, E4, D4, C4, C4, D4, E4, E4, D4, D4.

**Problem 4.** Can you change the program so that the durations in the array noteDurations are all multiples of the shortest note? That is, the shortest note should be 1. Twice that long should be 2, three times that long should be 3, etc.

**Problem 5.** Write your own program to generate tones, but don’t use the NOTE C4 style as in the example. Instead, call tone(8, frequency) using a number for the frequency. For example, 440 is A4. You double the frequency to go up an octave, and halve it to go down an octave.
Can you figure out the frequencies of a tune you like?
