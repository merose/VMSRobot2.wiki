Pins used on the Spring 2015 VMS robot based on the design used in class. The robot could have been wired differently, in some cases, as indicated below.

<table style="border-collapse:collapse;border-color:rgb(136,136,136);border-width:1px" border="1" bordercolor="#888" cellspacing="0">
<tbody>
<tr>
<td style="width:76px;height:33px">&nbsp;<b>Pin Type</b><br>
</td>
<td style="width:96px;height:33px">&nbsp;<b>Pin Number</b><br>
</td>
<td style="width:170px;height:33px"><b>&nbsp;Usage</b></td>
<td style="width:240px;height:33px"><b>&nbsp;Notes</b></td>
</tr>
<tr>
<td style="width:76px;height:116px">&nbsp;Digital</td>
<td style="width:96px;height:116px">&nbsp;2</td>
<td style="width:170px;height:116px">&nbsp;Left wheel encoder IC<br>
</td>
<td style="width:240px;height:116px">&nbsp;The wheel encoders generate interrupts, so they need to be on pins that can have interrupts. This is interrupt int.1 on the Romeo (Leonardo-compatible). See <a href="http://arduino.cc/en/Reference/attachInterrupt">the documentation for attachInterrupt()</a>.<br>
</td>
</tr>
<tr>
<td style="width:76px;height:33px">&nbsp;Digital</td>
<td style="width:96px;height:33px">&nbsp;3</td>
<td style="width:170px;height:33px">&nbsp;Right wheel encoder IC<br>
</td>
<td style="width:240px;height:33px">&nbsp;</td>
</tr>
<tr>
<td style="width:76px;height:17px">&nbsp;Digital</td>
<td style="width:96px;height:17px">&nbsp;4</td>
<td style="width:170px;height:17px">&nbsp;Motor 1 direction<br>
</td>
<td style="width:240px;height:17px">&nbsp;HIGH or LOW. Pins 4–7 are predefined by the wiring of the Romeo, but you can change that by removing the jumpers on the board and connecting different inputs.<br>
</td>
</tr>
<tr>
<td style="width:76px;height:17px">&nbsp;Digital</td>
<td style="width:96px;height:17px">&nbsp;5</td>
<td style="width:170px;height:17px">&nbsp;Motor 1 speed<br>
</td>
<td style="width:240px;height:17px">&nbsp;A PWM value from 0–255. See <a href="http://arduino.cc/en/Reference/AnalogWrite">analogWrite()</a>.<br>
</td>
</tr>
<tr>
<td style="width:76px;height:17px">&nbsp;Digital</td>
<td style="width:96px;height:17px">&nbsp;6</td>
<td style="width:170px;height:17px">&nbsp;Motor 2 speed<br>
</td>
<td style="width:240px;height:17px">&nbsp;</td>
</tr>
<tr>
<td style="width:76px;height:17px">&nbsp;Digital</td>
<td style="width:96px;height:17px">&nbsp;7</td>
<td style="width:170px;height:17px">&nbsp;Motor 2 direction<br>
</td>
<td style="width:240px;height:17px">&nbsp;</td>
</tr>
<tr>
<td style="width:76px;height:17px">&nbsp;Digital</td>
<td style="width:96px;height:17px">&nbsp;9</td>
<td style="width:170px;height:17px">&nbsp;Servo control<br>
</td>
<td style="width:240px;height:17px">&nbsp;It controls the position of the servo, using the servo library. See <a href="http://arduino.cc/en/Reference/ServoAttach">Servo.attach()</a>. Other pins will work, but 9 and 10 are often used for the first two servos.<br>
</td>
</tr>
<tr>
<td>&nbsp;Analog</td>
<td>&nbsp;0</td>
<td>&nbsp;Built-in switches S1–S5<br>
</td>
<td>&nbsp;This is an analog value that varies depending on which switch is depressed. If none are pressed, the value is 1023. If S1 is pressed, the value is &lt; 75. If you want to use A0 for another purpose, turn off the small slide switch near switches S1–S5.<br>
</td>
</tr>
<tr>
<td>&nbsp;Analog<br>
</td>
<td>&nbsp;3</td>
<td>&nbsp;IR sensor input<br>
</td>
<td>&nbsp;This is a voltage value from 0–1023 (0V to +5V). (Any pin from A1–A5 could have been used. A0 reads the built-in switches on the Romeo.)<br>
</td>
</tr>
</tbody>
</table>
