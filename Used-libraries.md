## Motor gear catrdidge library
The referenced "catridges" are part of a pros class, you will always use one of the following as your catridge:\
`pros::v5::MotorGears::green`\
`pros::v5::MotorGears::red`\
`pros::v5::MotorGears::blue`\
These will be used in motor and motor group definitions. Note that 55 watt motors are absent, this is because they are considered green.\
**Examples:**
```cpp
pros::Motor intake(1, pros::v5::MotorGears::green);     // Defines a motor with a green cartridge
pros::MotorGroup lift({3, 4}, pros::v5::MotorGears::blue);     // Defines a motor group with blue cartridges
pros::Motor claw(14, pros::v5::MotorGears::red);     // Defines a motor with a red cartridge
```

## Motor brake modes library
The referenced "brake modes" are part of a pros class, you will always use one of the following as your brake modes:\
`pros::E_MOTOR_BRAKE_HOLD`\
`pros::E_MOTOR_BRAKE_BRAKE`\
`pros::E_MOTOR_BRAKE_COAST`\
These will be used in the [motor.set_brake_mode function](Functions-you'll-use#motorset_brake_mode-function).\
**Examples:**
```cpp
intake.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);    // Tells the motor to try and hold exactly where it was when told to brake
claw.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);    // Tells the motor to come to a stop but not hold position
lift.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);    // Tells the motor to just turn off and allow spin
```

## Pros controller button library
The referenced "buttons" are part of a pros class, you will always use one of the following as your buttons on the controller:\
`pros::E_CONTROLLER_DIGITAL_UP`\
`pros::E_CONTROLLER_DIGITAL_DOWN`\
`pros::E_CONTROLLER_DIGITAL_LEFT`\
`pros::E_CONTROLLER_DIGITAL_RIGHT`\
`pros::E_CONTROLLER_DIGITAL_L1`\
`pros::E_CONTROLLER_DIGITAL_L2`\
`pros::E_CONTROLLER_DIGITAL_X`\
`pros::E_CONTROLLER_DIGITAL_B`\
`pros::E_CONTROLLER_DIGITAL_Y`\
`pros::E_CONTROLLER_DIGITAL_A`\
`pros::E_CONTROLLER_DIGITAL_R1`\
`pros::E_CONTROLLER_DIGITAL_R2`\
These ask for the button, it will then be passed through the [buttonStatus function](Functions-you'll-use#buttonstatus-function) to get the button's state as a boolean value.\
**Examples:**
```cpp
buttonStatus(pros::E_CONTROLLER_DIGITAL_UP);    // Uses up arrow button
buttonStatus(pros::E_CONTROLLER_DIGITAL_LEFT, buttonPressTypes::HELD);  // Uses left arrow button
buttonStatus(pros::E_CONTROLLER_DIGITAL_B, buttonPressTypes::NEW_PRESS);    // Uses B button
buttonStatus(pros::E_CONTROLLER_DIGITAL_X, buttonPressTypes::NEW_RELEASE);  // Uses A button
```

## Button press types library
The referenced "press types" are part of a custom class, you will always use one of the following as your type:\
`buttonPressTypes::HELD`\
`buttonPressTypes::NEW_PRESS`\
`buttonPressTypes::NEW_RELEASE`\
These tell the [buttonStatus function](#buttonStatus-function) what boolean value to return for a specified button's behavior.
**Examples:**
```cpp
buttonStatus(pros::E_CONTROLLER_DIGITAL_LEFT, buttonPressTypes::HELD);  // Uses held type
buttonStatus(pros::E_CONTROLLER_DIGITAL_B, buttonPressTypes::NEW_PRESS);    // Uses newly pressed type
buttonStatus(pros::E_CONTROLLER_DIGITAL_X, buttonPressTypes::NEW_RELEASE);  // Uses newly released type
```

## Tracking wheels library
The referenced "tracking wheel types" are as follows:\
`NEW_2`\
`NEW_275`\
`OLD_275`\
`NEW_275_HALF`\
`OLD_275_HALF`\
`NEW_32`\
`OLD_325`\
`NEW_325_HALF`\
`OLD_325_HALF`\
`NEW_4`\
`OLD_4`\
`NEW_4_HALF`\
`OLD_4_HALF`\
These will be used in autonomous sensor definitions for your tracking wheels.\
**Examples:**
```cpp
lemlib::TrackingWheel horizontalTrackingWheel(&horizontalEncoder, lemlib::Omniwheel::NEW_2, 0); // Uses new 2 inch wheels
lemlib::TrackingWheel horizontalTrackingWheel(&horizontalEncoder, lemlib::Omniwheel::NEW_275, 0); // Uses new 2.75 inch wheels
lemlib::TrackingWheel horizontalTrackingWheel(&horizontalEncoder, lemlib::Omniwheel::NEW_32, 0); // Uses new 3.2 inch wheels
```
