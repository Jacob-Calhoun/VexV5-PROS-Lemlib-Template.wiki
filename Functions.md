## Function use
Functions have three main purposes: making code easy to read, isolating different parts of the whole, and avoiding writing repetitive blocks of code. These different purposes can be seen throughout the coding template, with functions like the autonomous selector a total of ~150 lines of code—which is also broken into smaller functions.

## Function returns
On function declarations/definitions, they'll have something written before their name, it is normally one of three things: void, a data type, a data structure. This means that when the function is called, it is expected to return a value matching the given return type. However, a function may not need to return anything. In such cases, the function return type is void. Note that non-void functions expect a return type in every possible scenario, if nothing is returned when a value is expected, an error may occur. Another useful property is that the return line exits the function immediately. If there is any code after the executed return, it will not run.\
**Examples:**\
**1. Function which toggles motor and returns boolean**
```cpp
In globals.hpp:
    extern pros::Motor intake;

In globals.cpp:
    pros::Motor intake(1, pros::v5::MotorGears::green);

In helpers.hpp:
    bool isIntakeOn;
    bool intakeToggle();

In helpers.cpp:
    bool isIntakeOn = false;
    bool intakeToggle() {
        if (isIntakeOn) {
            intake.brake();
        } else {
            intake.move(127);
        }
        return !isIntakeOn;
        intake.move(60);     // This will not run, return command is before it
    }

In main.cpp:
    isIntakeOn = intakeToggle();
```
\
**2. Function which moves motor and returns nothing**
```cpp
In globals.hpp:
    extern pros::Motor intake;

In globals.cpp:
    pros::Motor intake(1, pros::v5::MotorGears::green);

In helpers.hpp:
    void intakeJolt();

In helpers.cpp:
    void intakeJolt() {
        intake.move(127);
        pros::delay(250);
        intake.move(-127);
    }

In main.cpp:
    intakeJolt();
```

## Function parameters
Function declarations, definitions, and calls are all followed by a set of parentheses. These parentheses take specified inputs which can then be used inside of the function. These parameters are extremely useful, being used to create templates or easily modifiable code. To create a parameter, go to the declaration and definition of the function, provide a type and name for the parameter—if you add more, place a comma between each. Function parameters can also be assigned defaults. Defaults are normally assigned within the declaration of a function and have 2 rules; a default can only be written once (cannot be written in declaration and definition) and parameters with defaults must go after all parameters without defaults.\
**Examples:**\
**1. Function which takes in a double**
```cpp
In globals.hpp:
    extern pros::Motor intake;

In globals.cpp:
    pros::Motor intake(1, pros::v5::MotorGears::green);

In helpers.hpp:
    double motorVelocity(double given);

In helpers.cpp:
    double motorVelocity(double given) {
        if (-100 <= given && given <= 100) {  
            return 127 * (given / 100);     // Returns proper conversion if in bounds
        }
        return 0;     // Returns 0 (motor does not move) if not in bounds
    }

In main.cpp:
    intake.move(motorVelocity(100));     // Runs at full speed
    intake.move(motorvelocity(45));     // Runs at 45% speed
    intake.move(motorVelocity(105));     // Runs motor at 0 (out of bounds)
```
\
**2. Function which has default start/end values**
```cpp
In globals.hpp:
    extern pros::Motor intake;

In globals.cpp:
    pros::Motor intake(1, pros::v5::MotorGears::green);

In helpers.hpp:
    void clearLCDLines(int start = 0, int end = 7);

In helpers.cpp:
    void clearLCDLines(int start, int end) {
        if (start < 0 || end > 7) {
            return;     // Stops function early if values are out of bounds
        }
        for (int i = start; i <= end; i++) {
            pros::lcd::clear_line(i);     // Clears given lcd lines
        }
    }

In main.cpp:
    clearLCDLines();     // Clears all lines
    clearLCDLines(0, 10);     // Clears nothing (out of bounds)
    clearLCDLines(3, 6);     // Clears lines 3 through 6
```

## Function overloading
Function overloading is a method which allows a function to intake different parameters and behave differently. This is useful when working with slightly different object inputs for a function.\
**Example:**
```cpp
In globals.hpp:
    extern pros::Motor intake;
    extern pros::MotorGroup Lift;

In globals.cpp:
    pros::Motor intake(3, pros::v5::MotorGears::green);
    pros::MotorGroup lift({10, -12}, pros::v5::MotorGears::blue);

In helpers.hpp:
    void moveToPosition(const pros::Motor& motor, const int& position, const int& speed = 127, const double& errorExitRange = 5);
    void moveToPosition(const pros::MotorGroup& motorGroup, const int& position, const int& speed = 127, const double& errorExitRange = 5);

In helpers.cpp:
    void moveToPosition(const pros::Motor& motor, const int& position, const int& speed, const double& errorExitRange) {
        double error = position - motor.get_position();
        if (speed < 0 || speed > 127 || errorExitRange < 0) {
            return;
        }
        while (std::abs(error) > errorExitRange) {
            error = position - motor.get_position();
            if (error < 0) {
                motor.move(speed);
            } else {
                motor.move(-speed);
            }
        }
        motor.brake();
    }

    void moveToPosition(const pros::MotorGroup& motorgroup, const int& position, const int& speed, const double& errorExitRange) {
        double error = position - motor.get_position();
        if (speed < 0 || speed > 127 || errorExitRange < 0) {
            return;
        }
        while (std::abs(error) > errorExitRange) {
            if (error < 0) {
                motor.move(speed);
            } else {
                motor.move(-speed);
            }
        }
    }

In main.cpp:
    moveToPosition(intake, 243);     // Runs and fills in defaults
    moveToPosition(lift, 1245, 98, 15);     // Runs with all given values
    moveToPosition(intake, 0, 150);     // Runs with errorExitRange default
    moveToPosition(lift, 100, -5, 2);     // Runs but exits (speed out of bounds)
```