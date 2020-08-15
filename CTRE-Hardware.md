## CTRE Base
**Note:** These properties are shared by all CTRE controllers
**Note:** Same values will be accessed regardless of PID slot
### Supported Functions
 - BaseMotorController.set(ControlMode, double) &rightarrow; void
 - BaseMotorController.getSelectedSensorPosition(int?) &rightarrow; int;
 - BaseMotorController.getSelectedSensorVelocity(int?) &rightarrow; int;
 - BaseMotorController.config_kP(int, double, int?) &rightarrow; void;
 - BaseMotorController.config_kI(int, double, int?) &rightarrow; void;
 - BaseMotorController.config_kD(int, double, int?) &rightarrow; void;
 - BaseMotorController.config_kF(int, double, int?) &rightarrow; void;
### Tracks
 - **controlMode**: The last-set control mode
   - Set by `set(ControlMode, double)`
 - **setpoint**: The last-set setpoint
   - Set by `set(ControlMode, double)`
 - **position**: The last-set setpoint with `ControlMode.Position`
   - Set by `set(ControlMode.Position, double)`
   - Read by `getSelectedSensorPosition(int?)
 - **velocity**: The last-set setpoint with `ControlMode.Velocity`
   - Set by `set(ControlMode.Velocity, double)`
   - Read by `getSelectedSensorVelocity(int?)`
 - **kP**: The current P constant
   - Set by `config_kP(int, double, int?)`
 - **kI**: The current I constant
   - Set by `config_kI(int, double, int?)`
 - **kD**: The current D constant
   - Set by `config_kD(int, double, int?)`
 - **kF**: The current F constant
   - Set by `config_kF(int, double, int?)`
### Utils
 - getPID(args) &rightarrow; double[]: Get the current PID constants, returns array of {kP, kI, kD}
 - setPID(double[]) &rightarrow; boolean: Set the PID constants, with an array of {kP, kI, kD}. Returns false if there is an invalid number of elements.
 - getPIDF(args) &rightarrow; double[]: Get the current PIDF constants, returns array of {kP, kI, kD, kF}
 - setPIDF(double[]) &rightarrow; boolean: Set the PIDF constants, with an array of {kP, kI, kD, kF}. Returns false if there is an invalid number of elements.

## TalonSRX
No additional functions

## VictorSPX
No additional functions

## TalonFX
No additional functions