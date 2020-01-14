SRX cofiguration Findings:
There is a chart in this link that will allow us to look through different types of configurations, and libraries.
https://github.com/CrossTheRoadElec/Phoenix-Documentation/blob/master/Legacy/README.md
This table has the the library for all commands in relation to the SRX itself.
The link added extends upon other methods: https://www.ctr-electronics.com/downloads/api/java/html/classcom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1can_1_1_talon_s_r_x_configuration.html
 Talon Srx Users Guide-https://www.ctr-electronics.com/Talon%20SRX%20User's%20Guide.pdf
Talon Srx Software Reference Manual - https://www.ctr-electronics.com/downloads/pdf/Talon%20SRX%20Software%20Reference%20Manual.pdf

public void robotInit() {
    final TalonSRX newmotor = new TalonSRX(3);
    // newmotor.configForwardLimitSwitchSource(type, normalOpenOrClose)
    final TalonSRXConfiguration configuration = new TalonSRXConfiguration();
    //configuration.openloopRamp
newmotor.configAllSettings(configuration);
  }