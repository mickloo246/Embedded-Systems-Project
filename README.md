Drone Motor Control (In Progress)

Self directed embedded systems project where I am learning the fundamental building blocks behind a drone motor system. My goal is to build a drone that can carry a DJI camera to capture aerial pictures. The 2 files below were the first 2 things I looked into.

What is in this repo

1. MotorSpeedDirection.ino
The basic building block: controlling the speed and direction of a single DC motor using an H-bridge driver.
* Used an L293D dual H-bridge motor driver to control a 3-6V DC motor from an Arduino Uno
* Set motor direction by toggling two digital pins high/low
* Controlled motor speed using `analogWrite()` on a third pin

2. JoystickMotorControl.ino
Built on the first sketch by adding a joystick as an analog input to control motor speed and direction in real time.
* Read the joystick's Y-axis value via an analog pin (0-1023 range, ~512 at rest)
* Derived a piecewise linear mapping from joystick position to motor speed:
  * Below center (`jVal < 512`): motor spins one direction, speed scales from max down to zero as the joystick approaches center
  * Above center (`jVal >= 512`): motor spins the other direction, speed scales from zero up to max as the joystick moves further from center
* Worked out the two linear equations by hand from the joystick's input range and the motor's 0-255 PWM output range, then implemented them directly in code

Hardware used
* ELEGOO UNO R3 (Arduino-compatible board)
* L293D dual H-bridge motor driver
* 3-6V DC motor with fan blade
* Analog joystick module
* Breadboard, 9V battery, power supply module, jumper wires

What I have learned so far
* How to wire an H-bridge
* How to control the speed and direction of a DC motor with code
* How to wire a joystick that controls a single motor
* Benchmarking my specific joystick outputs to ensure code accuracy

Related coursework
Some of what I need to build this drone I am learning through my classes at the University of Michigan:
* Designed a drone mounting frame as part of a lab, which I plan to build on for my own custom frame
* Taking a controls class in Winter 2027 with a lab on building the control loop for takeoff and hover, which I plan to apply to this drone

Next steps
I wanted to learn what goes into a drone because embedded systems is an area I want to get more into. I am working on this during the school year and on breaks. Here are the next few things I plan to do:
* Modify the JoystickMotorControl code for 2 ESP32s that wirelessly communicate joystick input data to DC motor output data
* Add encryption to the wireless link, since encryption is something I find super fascinating and want to learn
* Learn how brushless drone motors and electronic speed controllers (ESCs) work
* Purchase 4 drone motors and create code for controlling all 4 for desired drone movements, which will involve refreshing my knowledge of quadcopter flight dynamics
* Look into what else needs to go into a drone (batteries, transmitters/receivers, flight controllers, etc.)
* Design a custom frame in SolidWorks that can carry the DJI camera, and 3D print it
