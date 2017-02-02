# Best drive train links 

* https://www.chiefdelphi.com/forums/showthread.php?t=135360

* https://github.com/yonip/team449-2016/blob/master/src/main/java/org/usfirst/frc/team449/robot/drive/tank/TankDriveSubsystem.java

* https://www.chiefdelphi.com/forums/showthread.php?t=142037

* https://www.chiefdelphi.com/forums/showthread.php?t=84964

* https://www.chiefdelphi.com/forums/showthread.php?t=98358

* https://github.com/Kauaibots/FRC/blob/master/Software/2016/DriveMule2016/src/org/usfirst/frc2465/Robot/subsystems/Drive.java

* https://github.com/Team3309/FRC2016/blob/master/src/org/usfirst/frc/team3309/subsystems/Drive.java

* https://github.com/CrossTheRoadElec/FRC-Examples/blob/master/JAVA_PositionClosedLoop/src/org/usfirst/frc/team469/robot/Robot.java

* https://www.chiefdelphi.com/forums/showthread.php?t=154032

* https://www.chiefdelphi.com/forums/showthread.php?t=154110

# Best shooter links

* https://www.chiefdelphi.com/media/papers/2663

* https://www.reddit.com/r/FRC/comments/41lvbe/using_talonsrx_for_flywheel_rpm_control/

* https://github.com/Team254/FRC-2013/blob/master/src/com/team254/lib/control/impl/FlywheelController.java

* https://github.com/FRC1360/Stronghold2016/blob/master/src/main/java/org/usfirst/frc/team1360/robot/subsystems/ShooterSubsystem.java

* Best link so far :
https://github.com/RickHansenRobotics/FRC-2016-1241-SH/blob/master/src/com/team1241/frc2016/subsystems/Shooter.java
# 1/23

* https://www.chiefdelphi.com/forums/showthread.php?t=154032

* https://github.com/yonip/team449-2016/blob/master/src/main/java/org/usfirst/frc/team449/robot/drive/tank/components/PIDAngleController.java

# 1/18

* https://github.com/Team254/FRC-2013/blob/master/src/com/team254/lib/control/impl/FlywheelController.java

* http://www.embedded.com/design/prototyping-and-development/4211211/PID-without-a-PhD

# 1/17

* https://github.com/Team3309/FRC2016/

* https://www.chiefdelphi.com/media/papers/2663

* https://github.com/CrossTheRoadElec/FRC-Examples

* https://github.com/CrossTheRoadElec/FRC-Examples/blob/master/JAVA_VelocityClosedLoop/src/org/usfirst/frc/team469/robot/Robot.java

* https://www.reddit.com/r/FRC/comments/41lvbe/using_talonsrx_for_flywheel_rpm_control/


# 1/10

* http://robotics.stackexchange.com/questions/1711/approach-to-using-pid-to-get-a-differential-robot-driving-straight

* http://robotics.stackexchange.com/questions/1232/how-can-i-use-the-arduino-pid-library-to-drive-a-robot-in-a-straight-line

* http://arduino.net.ua/upload/information_system_8/1/3/1/item_131/information_items_property_171.pdf

* https://www.reddit.com/r/FRC/comments/42gkod/pid_control_in_teleop/

* https://www.chiefdelphi.com/forums/showthread.php?t=103964

* https://www.chiefdelphi.com/forums/showthread.php?p=1446751#post1446751

* https://www.chiefdelphi.com/forums/showthread.php?t=135360

* https://www.chiefdelphi.com/forums/showthread.php?t=84964

* https://www.chiefdelphi.com/forums/showthread.php?t=98358

* http://wpilib.screenstepslive.com/s/4485/m/13809/l/599700-getting-your-robot-to-drive-with-the-robotdrive-class

* https://github.com/Kauaibots/FRC/blob/master/Software/2016/DriveMule2016/src/org/usfirst/frc2465/Robot/subsystems/Drive.java

* https://github.com/flamingchickens1540/frc-software-releases

* http://wpilib.screenstepslive.com/s/3120/m/7912/l/79828-operating-the-robot-with-feedback-from-sensors-pid-control

* http://nacsvn.aasd.k12.wi.us/repos/nac-software-publish/Utilities/Team93PIDController.java

* http://www.stormgears.org/uploads/2/9/8/9/2989377/control_systems_white_paper_5422.pdf

* https://wpilib.screenstepslive.com/s/3120/m/7882/l/79335-writing-the-code-for-a-pidsubystem-in-java

* https://wpilib.screenstepslive.com/s/3120/m/7882/l/79336-operating-a-pidsubsystem-from-a-command-in-java

* https://www.chiefdelphi.com/forums/showthread.php?t=101244 ( look at ether's post )

* https://github.com/FRC-236/ExampleCode/wiki/Learning-Java-for-FRC

* https://github.com/FRC-236/ExampleCode/blob/master/SimpleDrive/src/ticks/robots/subsystems/Elevator.java

* http://first.wpi.edu/FRC/roborio/stable/docs/java/edu/wpi/first/wpilibj/PIDController.html

* http://frc-west.github.io/courses/CSE1240/5-Input,OutputAndProgrammingMethodology/2-PIDControl/

* http://wpilib.screenstepslive.com/s/4485/m/13809/l/599736-pidsubsystems-for-built-in-pid-control

* Someone's reply on Reddit 

Ah, alright. Yeah, their docs are not the most helpful. There's some Java/software-heavy parts, some more theory-focused parts, and some stuff kind of specific to the problem you're having below. And I'm a little rusty on WPILib. I'm happy to answer more questions and/or clarify what's here already.
API stuff
The basics are that you need a PIDController object that does the magic, and it takes the P, I, and D constants and the input and output. The input is an object whose class implements the PIDSource interface, and the output similarly implements the PIDOutput interface.
The PIDSource interface means that the class has a pidGet() function. It's already implemented in the following wpilibj classes: Encoder, Counter, AnalogInput, Ultrasonic, Gyro, AnalogPotentiometer, and AnalogAccelerometer, meaning these will work out of the box when you pass one as the PIDSource in the constructor.
Roughly the same applies to PIDOutput and its pidWrite() function. Out of the box you can use any of CANJaguar, CANTalon, Victor, Jaguar, TalonSRX, Talon, and VictorSP as a PIDOutput.
You can also write your own classes that can act as a PIDSource or PIDOutput if you need to do funky stuff, or want to combine multiple inputs or outputs or something.
Setup
Anyhow, basic setup is actually pretty straightforward:
Encoder liftEncoder = ...;
Victor liftMotor = ...;
PIDController pid = new PIDController(kp, ki, kd, liftEncoder, liftMotor);
pid.enable();  //enable the PID controller
When enabled, the PIDController pid automatically and regularly samples liftEncoder and sets/updates liftMotor. The rate is configurable, but the default of 50ms should be fine for a physical system like this.
On its own, this will probably go haywire. Your feedback is rotary encoder ticks (like you would see with liftEncoder.get()) and you want a motor speed (like you'd use with liftMotor.set()) out. pid.setInputRange(double min, double max)and pid.setOutputRange(double min, double max) will help with that. This also lets you cap the speed the motor can move, in a case like if full speed is way too fast.
You can also enable() and disable() the PID controller at any time to give the motor a break. The encoder should keep track of counts all the time, so starting and stopping the PID shouldn't affect it, but it may behave erratically if it's enable()'d to a far away setpoint. More on setpoints below.
Use
So, with pid set up, the ranges configured, and the control loop running, it shouldn't do more than just sit there. The motor might hum or buzz a little, but that means it's working. To move your lift, you'll need to set a setpoint. The call for this is pid.setSetpoint(value). You'll want value going in to be the number of encoder ticks that correspond to the position you want.
You can use pid.onTarget() to check if the error is 0, or "close enough" to it as specified by pid.setTolerance(), pid.setAbsoluteTolerance(), or pid.setPercentTolerance().
To have this perform reliably, you'll have to zero out the encoder at a known position (when the robot starts and/or on demand), and know roughly the number of ticks to get to the position you want. You can make it easier with an intermediate function to convert your lift's position to encoder ticks.
Tuning
For tuning PIDs, it's best to start with adjusting P (proportional), leaving the I and D (integral and derivative) 0 at first, then moving on to I, and then D. The goal is to ultimately make the output approach the setpoint as fast as you can without going past it, but in practice it's hard to get perfect, especially by hand-tuning. And sometimes a little overshoot is allowed for faster movement, and sometimes systems go a little slower to get very precise positioning.
As far as setting P, I, and D, you can do it statically in the code, in a settings file, or have inputs on the robot or driver's station so you can tune it on the fly. The third approach is especially useful for the initial tuning. Just make sure to disable the PID before updating the values.
Wikipedia is a reasonably good resource for the theory, ignoring the math, and here's a decent illustration of manual tuning.

https://en.wikipedia.org/wiki/PID_controller#PID_controller_theory
https://en.wikipedia.org/wiki/File:PID_Compensation_Animated.gif

