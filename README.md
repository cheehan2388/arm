# Object Grabbing with a Robotic Arm Using Computer Vision

## Introduction

This is the capstone project for my mechanical engineering course. Children often leave their Lego bricks and building blocks scattered on the table after playing. To help them tidy up, we built a robotic arm that detects the color and shape of each block, picks it up, and sorts it into its designated place.

This was a group project. The code was uploaded by my teammate Song Ting Yu; the original repository is [sty112/object-grabbing-with-robotic-arm-using-computer-vision](https://github.com/sty112/object-grabbing-with-robotic-arm-using-computer-vision).

## How We Built It

### 1. Planning

We spent one to two weeks deciding on the design:

- **Detection:** a webcam identifies the color and shape of each block.
- **Gripping:** the arm uses suction, which is strong enough for lightweight blocks and does not damage them.
- **Arm:** a 4-DOF (degrees of freedom) robotic arm driven by servo motors.
- **Platform:** a single base holds both the arm and the camera, so detecting, grabbing, and sorting all happen in one place.

### 2. Fabrication and Assembly

After buying the materials, we cut the metal and wooden parts using equipment in our university workshop, including a CNC machine. We then assembled the arm and the platform.

### 3. Programming

The software works as follows:

1. **Detect the block.** The camera identifies the block's color and shape.
2. **Locate the block.** The program calculates the x, y, z position of the block's center relative to the center of the camera.
3. **Calculate the servo angles.** Inverse kinematics converts that position into the angle each servo needs for the arm to reach the block.
4. **Grab and sort.** The angles, color, and shape are sent to an Arduino, which moves the arm to pick up the block and place it in the matching location.

The detection and inverse kinematics code is in [object_recognition_and_inverse_kinematics.py](object_recognition_and_inverse_kinematics.py), and the Arduino code is in [servo_control.ino](servo_control.ino).

## Result

[Watch the demo video](https://drive.google.com/file/d/1GfFEaVmWslBWgRzcu7SBPEcwTRSz7XZk/view?usp=sharing)
