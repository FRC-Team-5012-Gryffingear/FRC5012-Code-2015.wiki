To the operator, the elevator system operates in 3 main modes: Setpoint or Closed-Loop mode, Manual or Open-loop mode, and disabled mode. The elevator software automatically handles the transitions between the modes. 

**Disabled Mode**
This mode is as its name suggests. This is the mode where no output is being sent to the elevator motor controller. This mode is in operation when the operator was previously in open-loop mode but is giving the elevator a zero input. This mode is also in effect while the robot is disabled.

**Manual Mode**
This mode takes input in the form of a desired output power to the elevator motor controller. This mode comes into effect when the operator commands a manual input through the left Y axis. 

**Setpoint Mode**
This mode takes input in the form of a target height for the elevator and uses the potentiometer to automatically calculate the output speeds required to go to and maintain that height. This mode is in operation when the operator has commanded a setpoint target. 

