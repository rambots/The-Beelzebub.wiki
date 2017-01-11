~~1. Where are the 2 joysticks in the code?~~

2. Making Drive SS better 
 - Using PID to keep driving straight
 - Using the Gyro 
 - Using NavX

~~3. Do we have 2 speed controllers or 4 speed controllers?~~

~~4. How are we turning left or right using the tank drive?~~

5. Can we turn in position?
6. Using PIDController v/s writing your own?
7. Where do we do measurements for PID based on wheel diameter, circumference etc? like in https://github.com/Kauaibots/FRC/blob/master/Software/2016/DriveMule2016/src/org/usfirst/frc2465/Robot/subsystems/Drive.java
8. Figure out how to make the Drive Train rock solid
9. Where is logging happening? Display logs on the smart dashboard
10. Add everything to be pushed to the smart dashboard
11. Ask Mahim to send a pull request to be code reviewed and explain to him the process.
12. Clean up the develop branch
13. Add PID functionality to Crate Robot
14. Should you have 1 PID controller for the entire drive subsystem or 1 PID controller per speed controller?  
~~15. Do we have NavX/gyro?~~
16. Come up with plan to introduce other subsystems to the team( shooter, gear dropper, intake, drive )
17. Figure out how are we layering in the code for each subsystem?
 - Basic commands + subsystem
 - Sensor inputs
 - PIDs
 etc etc 
~~18. Do we need to invert the motors?~~

19. Remove joystick code from the subsystem and just keep it in commands
20. What is "setExpiration" for in RobotDrive.java?