The pneumatics control system is composed of software which controls a solenoid valve, which in turn supplies air pressure to actuators (cylinders / pistons).  The term "solenoid" is often used to mean the valve which controls the air pressure/flow, but this is not quite correct.  The solenoid valve assembly consists of an air valve which may be in one of two positions (A or B), and a solenoid (electrical actuator) which controls movement of the valve.  This is an important distinction, as we'll see below.

Pneumatics control is accomplished by the following set of actions:
- Software controls Pneumatics Control Module (PCM) channels - one channel per _solenoid_ (not valve!).
- The PCM channel controls whether an individual solenoid is energized or not energized.
  A solenoid will be energized if software requests it _and_ the robot is enabled.
- When a solenoid is energized, it moves the valve in the direction specified by that solenoid.
  - Single solenoid valves utilize a spring return, so that the valve is in the A position when energized, and the B position when not energized.
  - Double solenoid valves utilize two solenoids; one of them moves the valve to the A position when energized, and the other solenoid moves the valve to the B position when energized.
    When neither is energized, the valve does not move.

For our purposes, we've designated the A position to extend a cylinder, and B retracts a cylinder.  In software, we use the terminology Push and Pull for solenoids which move the valve to positions A and B, respectively.  Further, for `DoubleSolenoid` objects, we specify Push as the Forward channel, and Pull as the Reverse channel, as per the constructor.

### Problem Statement

Initializing the pneumatics actuators is tricky.
- When the robot is disabled, all solenoids (not valves!) are disabled.
  A double-solenoid valve will remain in the position in which it was left.
  A single-solenoid (spring-return) valve will return to the A position.
- Software controls the _desired_ state of each PCM channel; however, the channel (and thus solenoid) will be disabled when the robot is disabled.  This implies that if a channel is set to be energized, it will be disabled when the robot is disabled - and re-energized as soon as the robot is enabled.
- When the robot is enabled, software determines when each individual solenoid is energized.  (The `DoubleSolenoid` class ensures that both A and B solenoids are not energized at the same time.)
- Valves only move when commanded to, which generally can only happen when the robot is enabled.  Additionally, single-solenoid valves may return to the A position when the robot is disabled.

So you can see there are numerous scenarios which need to be considered.  The robot can be in an initial power-up state, disabled, or enabled.  It can be enabled in autonomous or teleop mode, and transition between enabled and disabled states.  While the solenoids are only energized when the robot is enabled and software has set them to the proper state, the valves themselves don't know or care whether the robot is enabled - the valves will _always_ provide force to the cylinders when the pneumatic system is pressurized, and may or may not change state when the robot transitions between enabled and disabled states.  All of these considerations contribute to a matrix of possibilities which must all be considered in determining the state of the system in all possible conditions.

### Resolution

For our purposes, software will disable all solenoid channels when the robot is disabled, and only enable them as needed.  This can be as simple as subsystem calls in `disabledInit()` which disable all solenoids (`set(false)` for SingleSolenoid objects, and `set(kOff)` for DoubleSolenoid objects).  In general, valves will be actuated by operator commands when the robot is enabled, and not actuated otherwise.  Thus, when the robot is enabled, valve state generally should not change from when the robot was disabled.  This means that **pneumatic valve state should be explicitly set by enabling the robot and manually setting state before the robot is placed on the field before each match**.

### Specific Cases

* **Ball Ejector**
* **Disc Ejector**  
  These actuators use single-solenoid, spring return valves.
  The solenoids are normally de-energized, and only activated on command.
  These solenoids should be set to `false` when the robot is disabled.
  Thus when the robot becomes enabled, the actuators will not extend.

* **Lifters**  
  These actuators use double-solenoid valves.
  The lifters should normally be retracted, so it may be tempting to set the solenoids to the retract position when the robot is disabled.
  However, if the lifters retract as soon as the robot is enabled, this could have unintended consequences.
  It's more desirable to have the actuators not change state except by operator command.
  Thus, this DoubleSolenoid should be set to `kOff` when the robot is disabled, so that no action is taken when the robot is enabled.

* **Elevator**  
  These actuators use double-solenoid valves.
  When the robot is enabled, the actuators should not change state, for safety reasons.
  Specifically, human safety as well as not accidentally driving the manipulator into the tower.
  While the elevator subsystem includes code to prevent robot damage, that code depends on the elevator encoder being properly reset, which is not guaranteed.
  Thus, this DoubleSolenoid should be set to `kOff` when the robot is disabled, so that no action is taken when the robot is enabled.

* **Claw**
* **Hatch Arm**  
  These actuators use double-solenoid valves.
  Similar to the Elevator, there isn't really a good reason why these actuators should move when the robot is enabled, and in fact unexpected movement could pose a risk to humans nearby.
  Thus, these DoubleSolenoids should be set to `kOff` when the robot is disabled, so that no action is taken when the robot is enabled.