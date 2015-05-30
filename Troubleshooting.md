# Troubleshooting

The DFRobot Romeo is pretty reliable, but there are some issues that can occur that you won't see on an Arduino Uno.

## Cannot See the Romeo as a Serial Port

I've seen this occur when I've uploaded a sketch that causes the Romeo to run out of memory. For example, this sketch uses too much RAM, because the array takes 3,000 x 2 = 6,000 bytes, and the Romeo – like the Uno – only has 2K bytes of RAM.

    int tooBig[3000];
   
    void setup() {
      Serial.begin(38400);
      delay(2000);
    
      for (int i=0; i < 3000; ++i) {
        tooBig[i] = 0;
      }
    }
    
    void loop() {
      Serial.println("In the loop");
      delay(1000);
    }

If you upload that sketch, the board may hang, and the TX or RX lights may stay on. You may not see the board as a serial device, and uploading may fail. To fix this problem:

1. In the Arduino IDE, open a known, good sketch, like the Blink example.
1. Press the Romeo RESET button and hold it down.
1. While holding down RESET, press the upload button in the Blink sketch.
1. As soon as the message in the sketch window says "Uploading", release the reset button.

The sketch should upload and restore the Romeo to a state where you can upload.

Moral: Don't allocate more memory than you have available.
