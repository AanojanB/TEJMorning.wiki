# Automatic Transport Car

Searched for a video that will help set up the bot since the robot uses PWM waves 

Copied the code on there and started adjusted for our specifications and taking off wires that weren't needed



sensor val left inputs is reverse of the right one

Sensor val Left
0 = backward
1000 = forward
525 = stay still

Sensor val right
0 = forward
1000 = backward
525 =backward

Wanted to add the line sensor so we found the proper screws and screwed the line sensor in with the pole also having the wires plugged in the pins on the line sensor 

Had the red cables go to positive and the black cables go to negative and have the white cables the numbered pins


Tried testing it but it didn't work was only outputting random numbers in the high 200's tried seeing if it could detect balck from white but didn't change used one of the sumo bots to detect black and the arduino box for white

Now tried attaching the ultrasonic sensor wired one of the pins to ground, VCC to power, trig to one of the pins on the arduino and echo as well
Tried testing but said there was problem uploading the code, it was the problem of the wiring, all the wires were in one line when plugging it in the board. Problem was ground was on the same column as the power and the inputs and that messed up the uploading. The wires and code added worked but ultrasonic sensor is saying 0.00cm no matter what.






