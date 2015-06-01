Now we're ready to add "wheel encoders", circuitry that will allow us to determine how far the wheels have rolled. This will allow us to control the robot to drive straight, or to go to a particular (x,y) position on the floor.

1. Remove both wheels from the robot.
1. On the inside of each wheel (the side with the oblong slot for the motor axle) stick 5 Glue Dots to the center of each spoke.
1. Attach a striped encoder disk to each wheel.  
![Image of wheel and encoder disk](images/IMG_0815.jpg)  
![Image of installed encoder disk](images/IMG_0817.jpg)
1. Reattach the wheels to the robot.
1. Attach the two photo ICs to each side of the robot, facing the wheels. Use a 2mm plastic spacer to raise the ICs a little off the base of the robot, and attach with #4x1/2" screws. (Get the screws snug, but don't tighten too much, since you're screwing into soft plastic.)  
![Image of wheel and encoder disk](images/IMG_0818.jpg)  
![Image of installed encoder disk](images/IMG_0819.jpg)
1. Place one 100 Ohm resistor between the red rail (+5V) and a row on the breadboard. Connect both red leads from the LED side of the photo IC to the breadboard row and connect both green leads to the blue ground rail.  
![Image of installed encoder disk](images/IMG_0822.jpg)
1. Connect two 100K Ohm resistors between the red rail (+5V) and rows on the breadboard. Connect the white leads from the left and right phototransistor sides of the photo ICs to those rows. Then connect the blue wires from the phototransistor sides to the blue ground rail.
1. Finally, connect two jumper wires from the same rows as the white leads to analog pins 4 and 5 on the Romeo board.  
![Image of installed encoder disk](images/IMG_0823.jpg)

## Wiring Diagram

Here's the wiring diagram for the left wheel encoder. The right encoder is the same, except we're going to go to analog pin 5.

![Schematic of wheel encoder](images/encoder-pull-up_schem.png)
