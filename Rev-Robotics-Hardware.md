## CANSparkMax
### Supports
 - CANSparkMax.set(double) &rightarrow; CANError.kOK
 - CANSparkMax.getEncoder() &rightarrow; CANEncoder
 - CANSparkMax.getPIDController() &rightarrow; CANPIDController
### Tracks
 - **encoder**: The built-in encoder (See [CANEncoder](#CANEncoder))
   - Cannot be set
   - Read by `getEncoder()`
 - **pidController**: The built-in PID controller (See [CANPIDController](#CANPIDController))
   - Cannot be set
   - Read by `getPIDController()`
 - **setPoint**: The current setpoint, may be open- or closed-loop
   - Set by last value passed to `set()` or `CANPIDController.setReference()`
   - Cannot be read
 - **pidMode**: Flag indicating whether the spark is running open- or closed-loop
   - Set by whether last setpoint came from `set()` or `CANPIDController.setReference()`
   - Cannot be read
 - **controlType**: Active closed-loop control type (*if pidMode is true*)
   - Set by `CANPIDController.setReference()`
## CANEncoder
### Supports
 - CANEncoder.getVelocity() &rightarrow; double
 - CANEncoder.setVelocityConversionFactor(double) &rightarrow; CANError.kOK
 - CANEncoder.getVelocityConversionFactor() &rightarrow; double
 - CANEncoder.getPosition() &rightarrow; double
 - CANEncoder.setPositionConversionFactor(double) &rightarrow; CANError.kOK
 - CANEncoder.getPositionConversionFactor() &rightarrow; double
### Tracks
 - **position**: The position of the encoder, not simulated and must be manually set
   - Set by  `setReference(ControlType.kPosition or ControlType.kSmartMotion)`
   - Read by `getPosition()`
 - **positionConversionFactor**: User-defined multiplier, this has no effect on `position`
   - Set by  `setPositionConversionFactor()`
   - Read by `getPositionConversionFactor()`
 - **velocity**: The velocity of the encoder, not simulated and must be manually set
   - Set by  `setReference(ControlType.kVelocity or ControlType.kSmartVelocity)`
   - Read by `getVelocity()`
 - **velocityConversionFactor**: User-defined multiplier, this has no effect on `velocity`
   - Set by  `setVelocityConversionFactor()`
   - Read by `getVelocityConversionFactor()`
## CANPIDController
### Supports
 - CANPIDController.setP(double, int?) &rightarrow; CANError.ok
 - CANPIDController.setI(double, int?) &rightarrow; CANError.ok
 - CANPIDController.setD(double, int?) &rightarrow; CANError.ok
 - CANPIDController.setFF(double, int?) &rightarrow; CANError.ok
 - CANPIDController.setReference(double, ControlType) 🠦 CANError.ok
### Tracks
 - **kP**,**kI**,**kD**,**kF**: PIDF constants, stored individually
  - Set by `setX()` functions
  - Cannot be read
 - ControlType (tracked by parent [CANSparkMax](#CANSparkMax))
 - setpoint (tracked by parent [CANSparkMax](#CANSparkMax))
