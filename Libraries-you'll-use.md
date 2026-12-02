# Libraries you'll use
This section has a bank of the libraries you'll be using so when writing code you know what you can call and where.

## Motor brake modes library
The referenced "brake modes" are part of a pros class, you will always use one of the following as your brake modes:\
`pros::E_MOTOR_BRAKE_HOLD`\
`pros::E_MOTOR_BRAKE_BRAKE`\
`pros::E_MOTOR_BRAKE_COAST`\
These will be used in the [motor.set_brake_mode function](#motorset_brake_mode-function).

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
These ask for the button, it then must be passed through the [buttonStatus function](#buttonstatus-function) (or the\
`master.get_digital`/`master.get_digital_new_press`/`master.get_digital_new_release`\
function family for those more advanced) to get the button's state as a boolean[^3] value.

## Button press types library
The referenced "press types" are part of a custom class, you will always use one of the following as your type:\
`buttonPressTypes::HELD`\
`buttonPressTypes::NEW_PRESS`\
`buttonPressTypes::NEW_RELEASE`\
These tell the [buttonStatus function](#buttonStatus-function) what boolean[^3] value to return for a specified button's behavior.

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
These will be used in [autonomous sensor definitions](#defining-autonomous-sensors) for your tracking wheels.

[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file