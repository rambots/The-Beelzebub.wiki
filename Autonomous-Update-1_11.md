## Housekeeping

1. Overview of what the design is gonna look like and how we will have subsystems ( mill, hood, drive, intake, shooter, peg ), actuators( pneumatics, servos ) and sensors ( encoders, camera ) on those
2. Assignment of tasks 
3. We have some wiggle room until the other teams catchup, so lets perfect the drive subsystem.
4. Once the drive system current version is fixed per steps below, send pull request to merge into "Develop" [Mahim]
5. Autonomous mode strategy 

## Drive subsystem

1. Lets get the Driver station connected to the basic setup we have and see whats happening
2. Fix the current iteration as per the following steps 
   * No need to have the joystick code in Robot.teleOpPeriodic(). Remove that!
   * We will have 4 speed controllers, not 2
   * Left side is non inverted, right is inverted
   * No joystick in subsystem code
3. Next steps for the drive subsystem
  * Assign sensitivity to joystick
  * PID
    * Driving straight controller ( wheel optical encoders + NavX )
    * RotateToAngle controller ( wheel optical encoders + NavX )
    * Collision detection ( NavX )
  * Push important driving data to the Smart Dashboard
  * Add some logging to check drive system performance

## PID

1. PID overview for Mahim, Arlenis
   * P, I, D, F
   * Using wheel encoders for the drive subsystem is the first task
2. Using NavX ( Collision detection, AutoBalance and RotateToAngle ) [ http://www.kauailabs.com/public_files/navx-mxp/apidocs/java/com/kauailabs/navx/frc/AHRS.html ] ( Example code : https://github.com/frc4571/ExternalLibrarySampleCode )

## Subsystem ownership

1. Drive : R2D2
2. Intake : Leslie
3. Mill : Sharom
4. Shooter : Mahim
5. Peg : Arlenis
6. Hood : Mahim