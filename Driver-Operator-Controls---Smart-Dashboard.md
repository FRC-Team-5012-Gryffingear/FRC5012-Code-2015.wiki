Fawkes is controlled by a single computer running the 2015 FRC Driver Station and SmartDashboard software. Two USB controllers are required to operate the robot: One Logitech F310 gamepad(in the Logitech Dual Action mode) for the driver and a wired X-Box 360 controller for the operator. 

**Driver Controls** - Logitech F310
* Left Y axis - Throttle input
* Right X axis - Steering input
* Right Trigger(button 8) - Turbo Mode Activate. Hold for turbo(100% turning/steering), release for slow(60% turning/steering)

**Operator Controls** - X-Box 360 Wired
* Left Y axis - Elevator manual control / Reset mode cancel
* Right bumper(button 6) - Claw open/close. Hold for open, release for closed.
* A Button(button 1) - Calibrate and reset elevator. Tap to reset lift to lower position and calibrate position sensor. To cancel this mode, move the left Y axis in either direction.
* B Button(button 2) - Setpoint - step height
* X Button(button 3) - Setpoint - Two tote height
* Y Button(button 4)  - Setpoint - one tote height
* Start Button(button 8) - Disable elevator. 
* Right trigger - Lift "nudge" down. While in setpoint mode, press this to adjust the elevator's setpoint below its target point. Useful for scoring or pickup maneuvers. The actual adjustment distance is proportional to the angle of the trigger button. Push harder for more adjust, etc. 

**SmartDashboard Controls**
* On the right side of the SmartDashboard software, there exists a series of radio buttons for selecting the autonomous mode to run. Remember to set this before the match!

**Feedback to drivers**
* SmartDashboard graphs - On the left half of the smartdashboard display, there exists a series of diagnostic indicators and graphs to show the status of the systems and sensors. Currently, there are graphs for: Elevator current, drivetrain current, total robot current, drivetrain heading from gyro, drivetrain position from encoder, elevator position, and boolean indicators for the elevator's upper and lower limit switches.
* Operator controller - The X-Box 360 controller has two motors to create a rumble function within the controller. On the operator, 250ms pulses of rumble indicate the elevator hitting it's lower limit and the elevator reaching its target setpoint. 