Now that the encoders are wired up, it's time to test them. Eventually we want to read them using something called **interrupt processing**, but we'll start by reading the **analog input value**, which represents the voltage coming out of the photo IC.

## How the Photo ICs Work

The photo ICs combine two components into one package: 1) an infrared LED, to illuminate a target with infrared light, and 2) a phototransistor that reads the amount of reflected infrared light. The phototransistor lets more current pass through it when there is a lot of reflected light and less current when there is less reflected light. This will change the voltage values on pins A4 and A5. Based on the way we've wired them up, a black stripe will give us a higher voltage and a white stripe will have a lower voltage.

## Reading Analog Voltages

The pins A0 through A5 are six **analog input pins**. (You can also use them for digital output, but we won't be using them that way.) Those pins measure a voltage from 0V to +5V and give a corresponding integer value from 0 (=0V) to 1023 (=+5V). We don't care so much about the actual voltage as about the integer value.
Using analogRead()

We read the value on any of the six analog pins by using `analogRead()`. For example, to read the value on pin 4:

    int value = analogRead(4);
    Serial.println(value);

## Testing That the Encoders are Working

1. Make sure you get the latest examples from your instructor into your computer.
1. Start the Arduino development environment.
1. Open the example VMSRobot2 > ShowEncodersAnalog.
1. Connect your robot to the computer and upload the example to your robot.
1. Open the serial monitor (Tools > Serial Monitor). You should see values for the left and right encoders. Spin the wheels gently with your hands and make sure the values change when you move from a black to a white stripe, or vice versa.

If you get values that are under 100 for a white stripe and over 600 or so for a black stripe, everything should work fine. If you don't get a large difference in values, you may need to move the photo ICs toward or away from the wheels. Try to get the maximum value for a black stripe. Over 750 is ideal. Similarly, under 75 is ideal for a white stripe value.

## Reading the Encoders Digitally

As mentioned above, we're eventually going to read the encoders using interrupt processing. This requires that we read the encoders digitally on pins 2 and 3. When reading the pins digitally using the `digitalRead()` function, we will only be able to determine whether the stripe is black or white, not the actual voltage value.

1. Unplug the robot from your computer and make sure its power is off.
1. Unplug the jumper wires from the breadboard from analog pins A4 and A5, and connect them to digital pins 2 and 3. Pin 2 should be the left encoder.
1. Open the example VMSRobot2 > ShowEncodersDigital.
1. Connect the robot to your computer and upload the example.
1. Open the serial monitor (Tools > Serial Monitor). You should see the encoder values shown as either "BLACK" or "WHITE", based on the color of the strip in front of each encoder.
