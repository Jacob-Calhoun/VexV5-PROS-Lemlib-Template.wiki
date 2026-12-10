## motor.move function
The motor.move function is a function which tells motors to move based off a signed input from the domain of -127 to 127. The function requires you to write the name of the motor before being followed by `.move(n)` (where `-127≤n≤127`).\
**Examples:**
```cpp
intake.move(127);   // Moves forward at full speed
claw.move(-100);    // Moves backward at 100/127 speed
lift.move(35);  // Moves forward at 35/127 speed
```

## motorGroup.move function
The motorGroup.move function is a function which tells motor groups to move based off a signed input from the domain of -127 to 127. The function requires you to write the name of the motor group before being followed by `.move(n)` (where `-127≤n≤127`).\
**Examples:**
```cpp
intakeGroup.move(127);   // Moves forward at full speed
clawGroup.move(-100);    // Moves backward at 100/127 speed
liftGroup.move(35);  // Moves forward at 35/127 speed
```

## motor.set_brake_mode function
The motor.set_brake_mode function is a function which tells motors which braking method to use.\
**Examples:**
```cpp
intake.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);    // Tells the motor to try and hold exactly where it was when told to brake
claw.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);    // Tells the motor to come to a stop but not hold position
lift.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);    // Tells the motor to just turn off and allow spin
```
The available options are listed in the [motor brake modes class](Libraries-you'll-use#motor-brake-modes-library)

## motorGroup.set_brake_mode function
The motorGroup.set_brake_mode function is a function which tells motor groups which braking method to use.\
**Examples:**
```cpp
intake.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);    // Tells the motor group to try and hold exactly where it was when told to brake
claw.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);    // Tells the motor group to come to a stop but not hold position
lift.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);    // Tells the motor group to just turn off and allow spin
```
The available options are listed in the [motor brake modes class](Libraries-you'll-use#motor-brake-modes-library)

## motor.brake function
The motor.brake function is a function which tells motors to brake based off a previously defined choice. Some examples are
```cpp
intake.brake(); // Intake motor brakes
claw.brake();   // Claw motor brakes
lift.brake();   // Lift motor brakes
```
To choose the brake mode, use the [motor brake modes class](Libraries-you'll-use#motor-brake-modes-library) and the [motor set brake mode function](#motorset_brake_mode-function).

## motorGroup.brake function
The motorGroup.brake function is a function which tells motors to brake based off a previously defined choice.\
**Examples:**
```cpp
intakeGroup.brake(); // Intake motor brakes
clawGroup.brake();   // Claw motor brakes
liftGroup.brake();   // Lift motor brakes
```
To choose the brake mode, use the [motor brake modes class](Libraries-you'll-use#motor-brake-modes-library) in the [motor group set brake mode function](#motorGroupset_brake_mode-function).

## buttonStatus function
The buttonStatus function is a function which takes an input of an optional button type (`std::optional<pros::controller_digital_e_t>`) and outputs a boolean value. To use it, write `buttonStatus([button])`. You may also include a second parameter, this parameter tells it whether to process all presses or only new presses/releases. Including the second parameter means you'll write `buttonStatus([button], [press type])`.\
**Examples:**
```cpp
buttonStatus(pros::E_CONTROLLER_DIGITAL_UP);    // Defaults to buttonPressTypes::HELD, sends signal if held
buttonStatus(pros::E_CONTROLLER_DIGITAL_LEFT, buttonPressTypes::HELD);  // Sends signal if held
buttonStatus(pros::E_CONTROLLER_DIGITAL_B, buttonPressTypes::NEW_PRESS);    // Sends signal only when newly pressed
buttonStatus(pros::E_CONTROLLER_DIGITAL_X, buttonPressTypes::NEW_RELEASE);  // Sends signal only when newly released
```
>[!TIP]
>To make a "when *not* pressed/released/held" function, pass `!buttonStatus([chosen button], [optional param])"

## chassis.setPose function
The chassis.setPose function is a function which tells the robot what to set its new position to, it will then base any future instructions off the new position. This can be useful for 'checkpoints' in autonomous programs, checkpoints are places where the robot is forced into a specific position every time. There should always be a `set.pose` function at the start of your autonomous programs. When using it, it takes 3 parameters, an x value, y value, and theta value.\
**Examples:**
```cpp
chassis.setPose(0, 0, 0);   // Sets the position to (0,0) while facing straight forward
chassis.setPose(10, 1, 45); // Sets the position to (10,1) while facing 45 degrees
```
For positional values, x and y should be in inches while the theta value should be in degrees.

## chassis.moveToPoint function
The chassis.moveToPoint function is a function which tells the robot to move to a specific coordinate, unlike the moveToPose function, it doesn't allow you to specify a final heading for the robot. It requires 3 arguments to run, an x value, y value, and a timeout value. The timeout value is the value which decides how long the robot will attempt this move command before continuing in the code.\
**Examples:**
```cpp
chassis.moveToPoint(10, 10, 3000);  // Tries to move to the point (10,10) with any theta value within 3 seconds
chassis.moveToPoint(-10, 10, 4700);  // Tries to move to the point (-10,10) with any theta value within 4.7 seconds
chassis.moveToPoint(3, -7, 8000);  // Tries to move to the point (3,-7) with any theta value within 8 seconds
```
For positional values, x and y should be in inches while the timeout value should be in milliseconds.

## chassis.moveToPose function
The chassis.moveToPose function is a function which tells the robot to move to a specific coordinate with a desired theta value. It requires 4 arguments to run, an x value, y value, a theta value, and a timeout value. The timeout value is the value which decides how long the robot will attempt this move command before continuing in the code.\
**Examples:**
```cpp
chassis.moveToPose(10, 10, 0, 3200);  // Tries to move to the point (10,10) with a theta value of 0 within 3.2 seconds
chassis.moveToPose(-10, 10, 75, 8100);  // Tries to move to the point (-10,10) with a theta value of 75 within 8.1 seconds
chassis.moveToPose(3, -7, -53, 700);  // Tries to move to the point (3,-7) with a theta value of -53 within 0.7 seconds
```
For positional values, x and y should be in inches, theta should be in degrees. The timeout value should be in milliseconds.

## chassis.turnToHeading function
The chassis.turnToHeading function is a function which tells the robot to turn to a specific theta value. It requires 2 arguments to run, a theta value and a timeout value. The timeout value is the value which decides how long the robot will attempt this turn command before moving on.\
**Examples:**
```cpp
chassis.turnToHeading(45,1000);    // Tries to face the heading 45 degrees within 1 second
chassis.turnToHeading(-70, 4000);   // Tries to face the heading -70 degrees within 4 seconds
chassis.turnToHeading(126, 3250);   // Tries to face the heading 126 degrees within 3.25 seconds
```

## pros::delay function
The pros::delay function is a function which tells the robot to wait a specific amount of time before continuing to the next line. It requires 1 argument, an amount of time in milliseconds.\
**Examples:**
```cpp
pros::delay(500);   // Waits 0.5 seconds
pros::delay(8000);  // Waits 8 seconds
pros::delay(3520);  // Waits 3.52 seconds
```
