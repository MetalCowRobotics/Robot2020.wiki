(https://blog.wesleyac.com/posts/intro-to-control-part-zero-whats-this)

# PID gains
Proportional, integral, and derivative gains control how hard the servo tries to correct or reduce the error between the commanded and actual values. Using a PID loop is the most common method for servo tuning.
* Proportional gain (Kp) is essentially a measure of system stiffness. It determines the amount of restoring force that should be applied to overcome position error. The term “proportional” is used because it is directly proportional to the amount of error. In other words, the error value is multiplied by the proportional gain to determine the controller output that will correct the error.
* Integral gain (Ki) is related to static torque load on the system. The Ki value “pushes” the system to zero positioning error at the end of the move. This term is referred to as “integral” because it increases with time at the end of the move. The integral gain is multiplied by the sum of errors over time. Integral gain is not always needed, and is primarily used when the system experiences static loads.
* Derivative gain (Kd) represents the damping effects on the system, working with proportional gain to reduce overshoot and oscillations. The term “derivative” is used because this parameter is proportional to the rate of change (derivative) of the error.
 
 
# IZone
I Zone is specified in the same units as sensor position (ADC units or quadrature edges). If pos/vel error is outside of this value, the integrated error will auto-clear:
~~~
if IZone != 0 and abs(err) > IZone:
    ClearIaccum()
~~~
This is very useful in preventing integral windup and is highly recommended if using full PID to keep stability low
~~~
CANTalon.setIZone(izone)
~~~
Set the integration zone of the current Closed Loop profile.
Whenever the error is larger than the izone value, the accumulated integration error is cleared so that high errors aren’t racked up when at high errors.
An izone value of 0 means no difference from a standard PIDF loop.
Parameters: izone – Width of the integration zone.
 
# setIMaxAccum
~~~
public CANError setIMaxAccum​(double iMaxAccum, int slotID)
~~~
Configure the maximum I accumulator of the PID controller. This value is used to constrain the I accumulator to help manage integral wind-up
Parameters:
iMaxAccum - The max value to contrain the I accumulator to
slotID - Is the gain schedule slot, the value is a number between 0 and 3. Each slot has its own set of gain values.
 
# Feed-forward
Feed-forward, is, in my opinion, the most important part of the control loop. It isn’t a single term, but a combination of things that model how the system works. It’s like if you take a virtual model of your system, figure out how the state of the system changes based on your control input (voltage), then invert that to find out what control input you need to use to get the system to a desired state. This depends on the setpoint and the current state of the system. I’m writing a paper with some physical derivations of common systems, but there’s some basic explanations on the PDR as well.
Again, FF is just added to the output of the controller, so you have 
~~~
Vout = FF(t) + kP * E + kI * int(E) + kD * dE/dt. 
~~~
If you have a good feedforward, you probably don’t need to do a lot of tuning on the other gains.
PID controllers work on error.
You’ve got a setpoint, where you want your system to be at. You’ve also got a measurement (the feedback), where your system is at. The PID controller does math on the error (the difference between setpoint and measurement) and then changes your control variable to try and correct for the error.
Suppose you knew something about your system and had a model for it. You knew that in order to control to a certain point (run the shooter wheel at 600 rpm), you had to have a specific output (throttle motors at 70%). Instead of relying on the PID to react to your setpoint to control the error to get what you already know, you can feed forward the model as an input into your control variable (output is PID only versus 70% plus PID).
If you’ve ever used a microscope, it’s similar to using one of either the fine adjustment or the coarse adjustment to focus versus using the coarse adjustment to get close (feedforward), then using the fine adjustment (PID feedback) to focus better.
setOutputRange

# Limit output
~~~
public CANError setOutputRange​(double min, double max)
~~~
Set the min amd max output for the closed loop mode.
Parameters:
* min - Reverse power minimum to allow the controller to output
* max - Forward power maximum to allow the controller to output
  
# what are pid slots?

# PID.setAbsoluteTolerance(0.01)

# string pot
~~~
armAngleSensor = new AnalogPotentiometer(RobotMap.ClawArmAngleSensor,270);
~~~

(https://www.programcreek.com/java-api-examples/?api=edu.wpi.first.wpilibj.AnalogPotentiometer)

string pot
~~~
armAngleSensor = new AnalogPotentiometer(RobotMap.ClawArmAngleSensor,270);
~~~
(https://www.programcreek.com/java-api-examples/?api=edu.wpi.first.wpilibj.AnalogPotentiometer)
