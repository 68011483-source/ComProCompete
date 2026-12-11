# ComProCompete

Arduino code for our team's two robots in the **Computer Programming Competition 2025** at King Mongkut's Institute of Technology Ladkrabang (KMITL), first year, Robotics and AI Engineering:

- **Autonomous robot** (my part): picks up a block, navigates a maze on its own and delivers the block. Described below.
- **Manual robot:** driven by a human through a Bluetooth controller; grabs balls and shoots them at targets.

## Autonomous robot

### Task

Within 90 seconds, the robot must grab a block, navigate a walled maze on its own and deliver the block to a target zone.

### Hardware

| Part | Use |
| --- | --- |
| Arduino Uno | Main controller |
| L298N motor driver + 2 DC gear motors | Drive |
| 3 × HC-SR04 ultrasonic sensors | Wall detection (front and sides) |
| MPU gyroscope | Heading for turns |
| Servo arm + servo gripper (MG996R) | Lift and hold the block |

### How it works

1. **Start-up:** the gyro is calibrated by averaging 1,000 samples to remove its offset.
2. **Navigation:** the robot checks which sides are clear with the ultrasonic sensors and chooses one of four paths through the maze.
3. **Pick up:** the arm lowers, the gripper closes on the block and the arm lifts it.
4. **Deliver and exit:** the robot drives to the target zone, releases the block and leaves through the exit.

### Design notes

- **Servo sizing:** lifting the block and gripper needs about 0.138 N·m. The first servo (MG90S, 0.176 N·m) was too close to that limit and failed, so the arm uses an MG996R (0.921 N·m).
- **Grip:** holding the block needs about 0.82 N of friction. Bare PLA fingers gave about 0.21 N, so rubber pads were added, raising it to about 2.03 N.

### Results

| Test | Expected | Measured | Error |
| --- | --- | --- | --- |
| Ultrasonic distance | 10.8 cm | 11 cm | 2% |
| Gyro 90° turn | 90° | 95.46° | 6% |
| Arm lift (MG996R) | Success | Success | – |

The gyro error comes from drift caused by numerical integration. The robot lifted the block reliably but did not yet complete the full maze; the next step is to correct heading drift, for example by combining the gyro with wall distances.

## Repository structure

```
competition/   Arduino sketches for both robots (autonomous and manual)
```
