For writing autonomous, our program has adopted the Command-Based approach. Several commands representing each elementary function of our robot with several parameters. This page is a description of each command, their parameters, and how to write a simple autonomous program. 

**Commands**
* **ArcadeDrive**
    * Inputs:
        * throttle(-1.0 to +1.0) - Forward/reverse power. + is fwd, - is rev
        * turning(-1.0 to +1.0) - Clockwise/counterclockwise. + is cw, - is ccw
        * timeout(seconds) - How long to execute this command.
    * This command sets the drivetrain to your typical arcade drive commands with a fwd/rev speed and a turning speed. This command will run for the amount of time specified for timeout and stop the drive motors when it is complete.
* **Claw**
    * Inputs:
        * state(true/false) - State of the claw actuator. true for open, false for closed. 
    * This command sets state(open/closed) of the claw system.
* **DriveStraight**
    * Inputs:
        * speed(-1.0 to +1.0) - Forward/reverse power. + is fwd, - is rev
        * timeout(seconds) - How long to execute this command.
    * This command sets the drivetrain to go forward or reverse for a set amount of time. This command utilizes the gyro to allow the robot to drive in a straight line. 
* **DriveToDistance**
    * Inputs:
        * speed(-1.0 to +1.0) - Forward/reverse power. + is fwd, - is rev
        * distance(inches) - how many inches to travel 
        * timeout(seconds) - How long to execute this command.
    * This command sets the drivetrain to go straight forward(ultilizing the gyro) to a specified distance(using the encoder). This is the recommended auton drive function for going straight + distance. 
* **DriveToAngle**
    * Inputs:
        * speed(-1.0 to +1.0) - how fast to turn
        * angle(degrees) - how many degrees to turn from it's current position
        * timeout(seconds) - How long to execute this command.
    * This command sets the drivetrain to turn to a specified angle relative to the position that the robot is in as the command starts. 
* **ElevatorOpenLoop**
    * Inputs:
        * speed(-1.0 to +1.0) - how fast to move the elevator. negative for down, positive for up.
        * timeout(seconds) - How long to execute this command.
    * This command sets the elevator to a speed, waits until the command has timed out, then stops the motor. 
* **ElevatorRun**
    * Inputs:
        * timeout(seconds) - How long to execute this command.
    * This command runs the elevator control loops. this must run if the autonomous needs to run any closed loop positioning of the elevator. 
* **ElevatorReset**
    * Inputs:
        * No inputs. 
    * This command sets the elevator to automatically reset and calibrate itself. This command will run until either the command has timed out at 0.5 seconds or until the elevator's bottom limit switch has been hit, whichever comes first. 
* **ElevatorPosition**
    * Inputs:
        * position - The height, in inches to set the elevator to go to. 
        * timeout(seconds) - How long to execute this command.
    * ---
**More coming soon**