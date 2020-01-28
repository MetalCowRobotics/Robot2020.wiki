SRX cofiguration Findings:
SRX is essentially a motor control that facilitates the driver's actions and commands. If an SRX is changed during the game, it is usually changed through a slow and sluggish Phenoix Software. Externlizing this will allow for a 'clip and go accesiblity', which will index the commands to the new Talon SRX. This could greatly improve our Robot Game.
There is a chart in this link that will allow us to look through different types of configurations, and libraries.
https://github.com/CrossTheRoadElec/Phoenix-Documentation/blob/master/Legacy/README.md
This table has the the library for all commands in relation to the SRX itself.
The link added extends upon other methods:
https://www.ctrelectronics.com/downloads/api/java/html/classcom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1can_1_1_talon_s_r_x_configuration.html
 Talon Srx Users Guide-https://www.ctr-electronics.com/Talon%20SRX%20User's%20Guide.pdf
Talon Srx Software Reference Manual - https://www.ctr-electronics.com/downloads/pdf/Talon%20SRX%20Software%20Reference%20Manual.pdf

The below code is from the changes we made in Visual Studios. 
public void robotInit() {     
    final TalonSRX newmotor = new TalonSRX(3);  //Calls on the motor [Talon SRX 3]
    // newmotor.configForwardLimitSwitchSource(type, normalOpenOrClose)
    final TalonSRXConfiguration configuration = new TalonSRXConfiguration();   // Allows for configuration to 'reset'
    //configuration.openloopRamp
newmotor.configAllSettings(configuration);   //Sets configuration
  }

NOTE:Per Tim- An Http or Web API, to access these configurations are also present, however no coherent documentation is available.

Looks like you utilize the Pheonix Tuner tool to not only update Firmware, but also configure the SRX and then use relative commands... see https://phoenix-documentation.readthedocs.io/en/latest/ch14_MCSensor.html#software-select-sensor-type

See also https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/PWM.html#setPosition(double)
Our next step is to try to figure out the code and input it into Visual Studios. WE need to complete this in a timely manner. 
