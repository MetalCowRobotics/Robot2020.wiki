Plant UML

Formatting options
~~~
skinparam monochrome true
skinparam classAttributeIconSize 0
skinparam handwritten true
~~~

Static class diagram
~~~
@startuml
' add a comment
skinparam monochrome true
left to right direction
skinparam shadowing false
skinparam class {
BackgroundColor<<External>> PaleGreen
BackgroundColor<<Singleton>> LightBlue
}
hide empty members
title
 <b>MetalCow Robotics</b> 2020 robot code 
 Package Diagram
end title
!define implements(a,b) b <|.. a : implements
!define uses(a,b) a ..> b : uses
!define extends(a,b) b <|-- a : extends
package "robot" {
  class Robot
  class RobotMap <<static>>
  class RobotDashboard <<Singleton >>
  Robot -() TimedRobot
}
package "systems" {
  class DriveTrain <<Singleton>>
  class Shooter <<Singleton>>
  class Intake << Singleton >>
  class ColorWheel << Singleton >>
  class Climber << Singleton >>
  class MasterControls << Singleton >> 
  class Magazine << Singleton >>
  class Funnel << Singleton >>
  class Hood << Singleton >>
  class Turret << Singleton >>
  class Vision << Singleton >> 
}
package "autonomous" {
  class NoAuto  -() MCRCommand
  class ShooAndGo -() MCRCommand
  class ShootAndGather -() MCRCommand
}
package "commands" {
  class DriveStraightInches -() MCRCommand
  class TurnDegrees -() MCRCommand
  class IntakeDeployRun -() MCRCommand
  class ShootBall -() MCRCommand
  abstract class TimedCommand
  extends(DriveStraightInches, TimedCommand)
  'force layout vertically
   DriveStraightInches -[hidden]> TimedCommand
}
package "lib14" {
  class XboxControllerMetalCow -() XboxController
  class MCR_SRX -() SpeedController
  class MCR_SPX -() SpeedController
  class FC_JE_0149Encoder
  class LightBar
  class LightRing
  interface MCRCommand {
    +void run()
    +boolean isFInished()
  }
  class ParallelCommands
  class SequentialCommands
  class TimedCommandSet
  class CommandPause
  class PIDController {
    +PIDController(double setPoint, double kP, double kI, double kD)
    +PIDController(double setPoint, double kP, double kI, double kD, double Iz)    
    ..
    +double calculateAdjustment(double curPosition)
    +void setSetPoint(double setPoint)
    +double getSetPoint()   
    +void set_kP(double kP)
    +void set_kI(double kI)
    +void set_kD(double kD)
    +void set_Iz(double iZ)
  } 
  class UtilityMethods <<static>> {
    +static double copySign(double source, double target)
    +static boolean between(double value, double lower, double upper)
    +static double deadZoneCalculation(double input)
    +static double round(double number, int precision)
    +static double absMax(double input, double maxValue)
    +static double absMin(double input, double minValue)
    +static double map(double in, double in_min, double in_max, double out_min, double out_max)
    +static double limit(double input, double lowerBound, double upperBound)
  } 
  implements(ParallelCommands, MCRCommand)
  implements(SequentialCommands, MCRCommand)
  implements(TimedCommands, MCRCommand)
  implements(CommandPause, MCRCommand)
}

package "third-party libraries" <<rectangle>> {
class ADIS16470 <<(L,Yellow) External>>
class Phoenix <<(L,Yellow) External>>
class REVColorSensorV3 <<(L,Yellow) External>>
class REVRobotics <<(L,Yellow) External>>
class WPILIBNewCommands <<(L,Yellow) External>>
}
  'force layout
  'horizontal
  Robot --[hidden]> NoAuto
  UtilityMethods --[hidden]> PIDController
  NoAuto --[hidden]> TurnDegrees
  'vertical
  DriveTrain -[hidden]> RobotDashboard
@enduml
~~~
Teleop class structure
~~~
@startuml
skinparam shadowing false
skinparam monochrome true
hide empty members
title
 <b>MetalCow Robotics</b> 2020 robot code 
 class structure (teleop)
end title

!define call(a,b) a --> b
!define implements(a,b) b <|.. a

class Robot{
  +void robotInit()
  +void autonomousInit()
  +void teleopInit()
  +void autonomousPeriodic()
  +void teleopPeriodic()
  -void runSystemStateMachines()
  -void applyOperatorInputs()    
}
class DriveTrain << Singleton >>
class Shooter << Singleton >>
class Intake << Singleton >>
class ColorWheel << Singleton >>
class Climber << Singleton >>
class Magazine << Singleton >>
class Funnel << Singleton >>
class Hood << Singleton >>
class Turret << Singleton >>
class Vision << Singleton >>
class MasterControls <<Singleton >> {
  +double forwardSpeed()
  +double reverseSpeed()
  +double direction()
  +boolean isSprintToggle()
  +boolean isCrawlToggle()
  +boolean invertDrive()
  +boolean raiseIntake()
  +boolean lowerIntake()
  +boolean intakeOnOff()
  +boolean prepareToShoot()
  +boolean shootNow()
  +boolean shootWhenReady()
  +double hoodAdjustment()
  +boolean changeMode()
  +void climberSpeed()
}
call(Robot, MasterControls)
call(Robot, DriveTrain) : drive
call(Robot, Intake) 
call(Robot, Shooter) 
call(Robot, ColorWheel) 
call(Robot, Climber) 
call(DriveTrain, MasterControls)
call(Shooter, Magazine)
call(Shooter, Funnel)
call(Shooter, Hood)
call(Shooter, Turret)
call(Shooter, Vision)
@enduml
~~~
Autonomous class structure
~~~
@startuml
skinparam monochrome true
skinparam shadowing false
hide empty members
title
                                                                                                                
 <b>MetalCow Robotics</b> 2020 robot code 
 class structure (autonomous)
end title

!define call(a,b) a --> b
!define call2(a,b) a ---> b
!define implements(a,b) b <|.. a : implements
!define uses(a,b) a ..> b : uses
!define extends(a,b) b <|-- a : extends
together {
class Robot{
  +void robotInit()
  +void autonomousInit()
  +void teleopInit()
  +void autonomousPeriodic()
  +void teleopPeriodic()
  -void runSystemStateMachines()
  -void applyOperatorInputs()    
}
interface MCRCommand {
  +void run()
  +boolean isFInished()
}

MCRCommand ()- ShootAndGather
ShootAndGo -() MCRCommand
}
class DriveTrain << Singleton >>
class Shooter << Singleton >>
class Intake << Singleton >>

  class MCRCommand ()- DriveInches
  class TurnDegrees -() MCRCommand
  class IntakeDeployRun -() MCRCommand
  class MCRCommand ()- ShootBall
  
  class spacer
  hide spacer

call(Robot, ShootAndGo) 
call(ShootAndGo, ShootBall )
call(ShootAndGo, DriveInches)
call(ShootAndGo, IntakeDeployRun)
call(Robot, ShootAndGather)
call(ShootAndGather, ShootBall )
call(ShootAndGather, DriveInches)
call(ShootAndGather, TurnDegrees)
call(ShootAndGather, IntakeDeployRun)
call(DriveInches, DriveTrain)
call(TurnDegrees, DriveTrain)
call(ShootBall, Shooter)
call(IntakeDeployRun, Intake)

class TimedCommandSet
class SequentialCommands
class ParallelCommands
class CommandPause

'formatting
DriveInches -[hidden]> TurnDegrees
TurnDegrees -[hidden]>spacer
spacer-[hidden]>ShootBall
ShootBall -[hidden]> IntakeDeployRun
DriveTrain --[hidden]> TimedCommandSet
TimedCommandSet -[hidden]>SequentialCommands
SequentialCommands-[hidden]>ParallelCommands
ParallelCommands-[hidden]>CommandPause
@enduml
~~~
State machine
~~~
@startuml
skinparam shadowing false
title
 <b>MetalCow Robotics</b> 2020 robot code 
 Shooter State Machine 
end title
'scale 600 width

    state Shooter {
        Waiting --> Shooting : prepareToShoot
        Shooting --> Waiting 
    }
    state Magazine {
        'Loading --> Stopped : no \nballInChute
        'Stopped --> Loading : waiting \nand\n ballInChute
        'Feeding --> Stopped : waiting
        'Stopped --> Feeding : shooting
        state Loading {
            WaitToLoad --> LoadBall : ballInChute \nAND \nno ballAtTop
            LoadBall --> WaitToLoad : no\nballInChute
        }
        state Feeding {
            LoadToTop --> WaitToFeed : ballAtTop
            WaitToFeed --> LoadToTop : no\nBallAtTop
            LoadToTop --> FeedBall : shoot\nball
            FeedBall --> LoadToTop : ball\nshot
        }
        Loading --> Feeding : shooting
        Feeding -> Loading : waiting
        
    }
    state Funnel {
        Running --> Wait : ballInChute
        Wait --> Running : no\nballInChute \nAND \nno\nballAtTop
    }

@enduml
~~~
State machine take 2
~~~
@startuml
skinparam monochrome true
'scale 600 width
!define BL15 \l<b>               </b>
!define BC15 \n<b>               </b>
 
    state "Shooter Drum" as Shooter {
        state "maintain shooter drum speed" as Shooting
        state "stop shooter drum" as Waiting
        Waiting --> Shooting : prepare\nto shoot BC15
        Shooting --> Waiting : stop\lshooting BL15
    }
    state Magazine {
        state FillMagazine {
            state "run magazine" as LoadBall
            state "stop magazine" as WaitToLoad
            WaitToLoad --> LoadBall : ball in chute\nAND\nno ball at top
            LoadBall --> WaitToLoad : no ball\lin chute BL15
        }
        state LoadToTop {
          state "run magazine" as RunToTop
          state "stop magazine" as WaitToRun
          RunToTop --> WaitToRun : ball\lat top BL15
          WaitToRun --> RunToTop : no ball\nat top BC15
        }
        state FeedShooter {
            state "run magazine" as FeedBall
        }
        FillMagazine --> LoadToTop : prepare\nto shoot BL15
        LoadToTop --> FeedShooter : shooting BL15
        FeedShooter --> LoadToTop : ball shot BC15
        LoadToTop --> FillMagazine : stop\lshooting BL15
    }
    state "Hopper and Agitator" as hopper {
        state "run hopper and agitator" as Running
        state "stop hopper and agitator" as Wait
        Running --> Wait : ball\lin chute BL15
        Wait --> Running : no ball\nin chute\nAND\nno ball\nat top BC15
    }
 
@enduml
~~~