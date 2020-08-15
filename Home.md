Wiki outlining the hardware components mocked by the library.

# Wiki Format
Component entries have four major components
#### Supported Functions
This sections outlines the robocode functions that are supported by the mock. While these can be called by test functions, this is not the intended use.<br/>
These functions are described in the format: `Class.name(param, optionalParam?) → returnType`
#### Tracked values
This section outlines the variables that are tracked by the mock wrapper. Names in **bold** are directly accessible from test functions, while those not in bold will have access information attached. Variables are followed by a description of their meaning/use, and instructions for setting/reading from robocode.
#### Utils
This sections outlines the various utility functions that are available to the test code (but not the robocode). If no such functions are available, this section will be omitted.

#### Example
## [Component Name]
### Supported Functions
 - DoubleSolenoid.set(DoubleSolenoid.Value) &rightarrow; void
 - DoubleSolenoid.get() &rightarrow; DoubleSolenoid.Value
### Tracks
 - **[variableName]**: Description
   - Set by `setFunction()`
   - Read by `getFunction()`
### Utils
 - functionName(args) &rightarrow; returnType: description