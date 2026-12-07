**{Autonomous_car_scripts.7z}** Contains the scripts needed for the real robot to function (laptop, aruindo and raspberry pi)

**{ros2_ws.7z}** Contains the workspace and scripts needed for the simulation of the robot on gazeebo via ros2 (only line follower and manual mode are included)

# Autonomous Mobile Robot: Manual, Line-Following and Human-Following Modes

## Overview
A low-cost four-wheel differential-drive mobile robot with a three-layer control architecture and three operating modes: manual teleoperation, PD-based line following, and vision-based human following (YOLO). The goal was to reach reliable autonomous behavior with inexpensive, readily available hardware. Code and ROS 2 / Gazebo simulation files are in this repository.

## Hardware
- **Chassis:** RC-car-type four-wheel differential-drive base. The intended design was inspired by the XBOT AGV50 / AGV50ZJ handling AGV, but no 3D printer or specific parts were available, so a simple chassis was used to validate all functional modes.
- **Actuation:** 12 V DC motors, two L298N drivers.
- **Power:** 11,000 mAh battery with 12/9/5 V outputs and 3-5 A peak current.
- **Controllers:** Arduino Uno, Raspberry Pi 4B, laptop.
- **Sensors:** 5 discrete IR sensors (line detection), cheap 720p USB webcam. An ultrasonic sensor was tested and removed (faulty, not essential).
- **Communication:** HC-05 Bluetooth (phone teleoperation and mode switching only); local network between Pi and laptop, with SSH or RealVNC for remote access.

## Architecture
1. **Laptop (high level):** receives the video stream, runs YOLO person detection, computes the following commands. It is not a performance bottleneck.
2. **Raspberry Pi (mid level):** router/network, camera pipeline, remote access.
3. **Arduino Uno (low level):** reads IR sensors, runs the line-following controller, drives the motors.

Modes are switched from a phone over Bluetooth, since gestural commands were not feasible on this hardware.

## Operating Modes
**Manual:** teleoperation from a phone over Bluetooth.

**Line following:** a PD controller on the Arduino uses the 5 IR sensors to estimate lateral error from the line and corrects the differential motor speeds. The integral term was removed: with the robot's weight and center of mass it degraded performance. Lighting changes are handled by a calibration routine and a line-loss recovery protocol.

**Human following:** YOLO runs on the laptop on frames streamed from the Pi. PD correctors on the laptop control speed (distance) and heading (position of the person in the frame). A PID was tested but not kept, because stabilization and camera quality limited its benefit. The mode is functional within the upper bound of the hardware, with the available components exploited as far as possible. It remains sensitive to hardware limits, and the robot can lose sight of the person easily.

## Development Notes and Problems Faced
- **Camera latency:** a delay that grew past 2 s was solved by tuning buffering/encoding on the Pi and on the receiving PC, bringing latency from about 500 ms to about 100 ms. These figures are approximate (stopwatch on video-recording timestamps). A phone camera was used first to test transmission, before a webcam was available.
- **IR sensors:** several faulty sensor models were tested before finding one that worked within the limits.
- **Weight and center of mass:** adding the large battery and the Raspberry Pi forced a second level and a lower-mounted layout, plus a second motor driver. Careful cable management was needed to lower the center of mass.
- **Raspberry Pi pins:** the Pi used had faulty pins, so some I2C/SPI modes had to be disabled to use those pins as regular GPIO. Anyone reproducing the project may want to do the same.
- **Ultrasonic sensor:** faulty, dropped.
- **Gestural command:** implemented until a hard hardware limit was reached, then replaced by phone-based mode switching.

## Limitations
- Human following is limited by camera quality, image-transfer latency and chassis stability, and is not fully reliable.
- PWM parameters depend heavily on the motors and total weight and must be re-tuned for any other robot.
- The line-following PD is tuned for 5 IR sensors. A different sensor count requires re-quantifying the error and gains.
- The setup relies on a laptop for YOLO inference, so the robot is not fully standalone.
- The calibration and test scripts used during development are not included in this repository. Anyone reproducing the project will need to write their own for the line follower, YOLO and motors.

## Reproducing the Project
- Set up the Python environment (OpenCV, PyTorch, YOLO) and adjust the paths used in the code.
- Use SSH or RealVNC Viewer for faster, more reliable debugging and testing.
- Calibrate the IR sensors and motors before running any mode.
- Depending on the sensors you add, you may need a level shifter, an ADC or a DAC.

## Possible Improvements
Goal: fix the problems above while keeping the cost minimal.
- Run everything on board without a laptop. A well-cooled Raspberry Pi 5 with an optimized YOLO-mini model might exceed 20-25 fps, though a stronger chip such as a Jetson Nano is recommended.
- Use a better camera with lower latency to improve human following.
- Add encoders and an IMU for better stabilization and odometry.
- Build a sturdier chassis (3D-printed, AGV-style) with a lower center of mass.
- Restore gestural commands once the hardware allows it.
- Replace the faulty ultrasonic sensor to add obstacle detection.
