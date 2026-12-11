ComProCompete

Arduino code for an autonomous pick-and-deliver robot built for the Computer Programming Competition 2025 at King Mongkut's Institute of Technology Ladkrabang (KMITL), first year, Robotics and AI Engineering.

Task

Within 90 seconds, the robot must grab a block, navigate a walled maze on its own and deliver the block to a target zone.

Hardware
Part	Use
Arduino Uno	Main controller
L298N motor driver + 2 DC gear motors	Drive
3 × HC-SR04 ultrasonic sensors	Wall detection (front and sides)
MPU gyroscope	Heading for turns
Servo arm + servo gripper (MG996R)	Lift and hold the block
How it works
Start-up: the gyro is calibrated by averaging 1,000 samples to remove its offset.
Navigation: the robot checks which sides are clear with the ultrasonic sensors and chooses one of four paths through the maze.
Pick up: the arm lowers, the gripper closes on the block and the arm lifts it.
Deliver and exit: the robot drives to the target zone, releases the block and leaves through the exit.
Design notes
Servo sizing: lifting the block and gripper needs about 0.138 N·m. The first servo (MG90S, 0.176 N·m) was too close to that limit and failed, so the arm uses an MG996R (0.921 N·m).
Grip: holding the block needs about 0.82 N of friction. Bare PLA fingers gave about 0.21 N, so rubber pads were added, raising it to about 2.03 N.
Results
Test	Expected	Measured	Error
Ultrasonic distance	10.8 cm	11 cm	2%
Gyro 90° turn	90°	95.46°	6%
Arm lift (MG996R)	Success	Success	–

The gyro error comes from drift caused by numerical integration. The robot lifted the block reliably but did not yet complete the full maze; the next step is to correct heading drift, for example by combining the gyro with wall distances.

Repository structure
competition/   Arduino sketches for the competition robot# ComProCompete
