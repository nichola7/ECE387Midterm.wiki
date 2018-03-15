Welcome to the ECE387Midterm wiki!
I wanted to do a project that was interesting as well as something I had at the very least some interest in. I like video games so I thought the idea of trying to connect a video game controller to an arduino through bluetooth was challenging enough for this class and went in that direction. I had a roadmap for the project: Connect 5 LEDs, with each corresponding to each of the colors on the PS4 rockband guitar controller (green, red, yellow, blue, orange). Then I would attach a piezo speaker to the system that would emit a different frequency corresponding to each button. 5 buttons equal 5 frequencies. Then I would attach the HC-05 chip to the arduino, hopefully figure out a way to interface that with the guitar and arduino and then have the arduino make the correct LED and frequency play out of the speaker when the correct input was read by the HC-05 chip. 

First the LEDs:

The code and diagram for getting the arduino to control an LED can be found here: https://www.arduino.cc/en/tutorial/blink 
This code will make the LED blink, the part in the code that turned the LED off was edited out so the light stays on. My code for one LED follows: 
void setup() {
pinMode(13, OUTPUT); }
void loop() {
digitalWrite(13, HIGH); }
 As can be seen in the diagrams, the LED controlling is fairly straight forward.
![](https://www.arduino.cc/en/uploads/Tutorial/ExampleCircuit_sch.png)
A 220 Ohm resistor needs to be connected in series to the LED to prevent the LED from burning out. The LED needs to have its short side connected to a digital pin that can be set to HIGH or LOW and the long side needs to be grounded. Because more than one LED is used, a breadboard is needed so that all the LEDs (and other devices) can be connected to ground. ![](https://www.arduino.cc/en/uploads/Tutorial/ExampleCircuit_bb.png)
There were 4 of this type of LEDs that were connected. A green, red, yellow, and blue LED. There was no orange specific LED so an RGB LED needed to be connected.
