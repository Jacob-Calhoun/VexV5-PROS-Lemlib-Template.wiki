## Define your motors
Now let's define some motors, within the `globals.hpp` file, there should be something similar to\
`extern pros::Motor Motor1`\
This is a motor declaration, all motors will be declared with this type. Rename it to a part on your robot. Then move to the definition in `globals.cpp`, it looks similar to\
`pros::Motor Motor1(1, pros::v5::MotorGearset::green);`\
This is the initialization  of the motor object, currently it's initializing a template motor with port 1 and a green cartridge. Rename this initialization to match your motor declaration's name and then input the proper parameters of your motor. Use the [motor cartridge library](Used-libraries#motor-gear-catrdidge-library).\
**Example:**
```cpp
In globals.hpp file:
    extern pros::Motor intake;
    extern pros::Motor lift;
    extern pros::Motor claw;

In globals.cpp file:
    pros::Motor intake(4, pros::v5::MotorGearset::green);
    pros::Motor lift(-7, pros::v5::MotorGearset::blue);
    pros::Motor claw(12, pros::v5::MotorGearset::red);
```
Unlike the template, extra motor lines were deleted because they're not needed.
\
Now let's give it a brake mode using the [motor.set_brake_mode function](#motorset_brake_mode-function), navigate to `main.cpp` and scroll until you find something like
```cpp
//Set encoder unit, brake mode, tare position, and zero position here
    Motor1.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor2.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor3.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor4.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor5.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
```
This section is setting the normal brake mode for all of the template motors. `Motor1` was renamed, though, so its name has to match the new names given within the motor declaration.\
**Example:**
```cpp
//Set encoder unit, brake mode, tare position, and zero position here
    intake.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);
    lift.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);
    claw.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor4.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor5.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
```
Now that we have all of this defined, let's test it! Find something in `main.cpp` that looks similar to the following:
```
void opcontrol () {
    //temporary code
```
This is opcontrol, the code that runs when the driver would normally drive. For now, we're going to put temporary code inside to test the newly defined motor. Write a move command, wait command, and brake command.\
**Example:**
```
void opcontrol() {
    //temporary code
        intake.move(127);
        pros::delay(2500);
        intake.brake();
```
Now download this by following the download instructions from before. Once done, run the code and click A to exit the autonomous selector, the motor should start spinning. If the motor spins for 2.5 seconds before stopping, you've properly declared, defined, and called a motor! If not, refer back to the above and check for any errors.\
\
**Note:** You can test your other motors doing the same thing, but for the sake of simplicity only one is shown.\
\
**Final code for our example:**
```
In globals.hpp:
    extern pros::Motor intake;
    extern pros::Motor lift;
    extern pros::Motor claw;

In globals.cpp:
    pros::Motor intake(4, pros::v5::MotorGearset::green);
    pros::Motor lift(-7, pros::v5::MotorGearset::blue);
    pros::Motor claw(12, pros::v5::MotorGearset::red);

In main.cpp:
    //Set encoder unit, brake mode, tare position, and zero position here
        intake.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);
        lift.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);
        claw.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    
    [Other code]

    void opcontrol() {
        //temporary code
            intake.move(127);
            pros::delay(2500);
            intake.brake();
        
        [Other code]
    }
```

## Making motor helper functions
Helper functions are extremely important. They allow us to tell the robot what to do and when. They also allow us to make code more legible and keep it sorted into nicer groupings which make bugs easier to spot and isolate.\
\
Let's start by declaring a helper function. Navigate to `helpers.hpp` and find the line which says\
`void motorHelper1(const bool forward, const bool backward, const float speed);`\
These helper functions are declared with three parameters: button input 1, button input 2, and a motor speed. To use it for the newly defined motor, simply give the function and parameters fitting nammes.\
\
Then look for the line like this:\
`void motorHelper1(const bool forward, const bool backward, const float speed) {`\
This is the corresponding function definition, make sure its name and parameters match the ones written for the declaration.\
**Examples:**\
**1. Lift system which moves up/down**
```
In helpers.hpp:
    void liftControls(const bool up, const bool down, const float speed);

In helpers.cpp:
    void liftControls(const bool up, const bool down, const float speed) {
        [Code here]
    }
```
\
**2. Intake system which takes pieces in/out**
```
In helpers.hpp:
    void intakeControls(const bool in, const bool out, const float speed);

In helpers.cpp:
    void intakeControls(const bool in, const bool out, const float speed) {
        [Future code here]
    }
```
Just like the motor declarations/definitions, delete the extra motor helper functions to not clog up your code. Ensure that you delete all calls/declarations/definitions, though.\
\
Once you've finished that, you're going to scroll further down in your `helpers.cpp` file until you find the `motorControls` function, which should look like\
`void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {`\
This larger function simply contains the smaller motor helper functions to group them and their controls in one place. It also allows for commenting out specific functions in order to isolate parts of the robot. Inside of it, there should be a call to the renamed function:
```
motorHelper1(
    buttonStatus(options.NA1),
    buttonStatus(options.NA2),
    speedOptions.NA1
);
```
This must be renamed to the same name as your new function.\
**Example:**
```
intakeControls(
    buttonStatus(options.NA1),
    buttonStatus(options.NA2),
    speedOptions.NA1
);
```
\
**Final code for our example:**
```
In helpers.hpp:
    void intakeControls(const bool in, const bool out, const float speed);

In helpers.cpp:
    void intakeControls(const bool in, const bool out, const float speed) {

    }

    [Other code]

    void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {
        intakeControls(
            buttonStatus(options.NA1),
            buttonStatus(options.NA2),
            speedOptions.NA1
        );
    }
```
**Notice:** Because our example project doesn't use `motorHelper2` or `motorHelper3` they were removed from the code completely.

## Writing a simple program inside our motor helper function
Since you've created the helper function, now you need to write code inside it. Look back at your function *definition*, it should currently look something like
```
void intakeControls(const bool in, const bool out, const float speed) {

}
```
>[!NOTE]
>Yours may have different names, that's okay, you can copy the project if it makes more sense that way, but the lesson can be adapted to a different/unique function.

We're now going to add code here, let's start on a simple idea: We want a motor to spin forwards when you click the `in` button and backwards when we click the `out` button (for preface, these boolean inputs are buttons that we will define in [the next section](#defining-motor-controls)). Let's start this by writing our `in` conditional, we will write
```
if (in) {
    intake.move(speed);
    return;
}
```
This may seem like a jump, but this can be broken apart.\
The `if (in)` is asking if the `in` boolean is set to true, in the example code's context, this will eventually mean "is the selected button being held?"\
The `intake.move(speed);` line is simply saying "the intake motor must start spinning at the value of `speed`."\
The `return;` tells the function that it is done doing what it must and can immediately leave.\
Now what about when it should move out? Let's write something similar, under our new code block, we will write something like
```
if (out) {
    intake.move(-speed);
    return;
}
```
This is almost exactly the same, except now the code is asking about the `out` button and is spinning in the opposite direction (due to it being the negative speed value). Finally, what if it should brake when not being pressed? Under the other two block codes, we will write `intake.brake();`. Now the `return;` line has meaning, without it, our robot would see that we pressed a button, move the motor, and then immediately brake the motor. With this `return;` line, we tell the function that once it's activated from a button, it can stop looking for more code to run and exits the function.\
The final code for our example looks as follows:
```
void intakeControls(const bool in, const bool out, const float speed) {
    if (in) {
        intake.move(speed);
        return;
    }

    if (out) {
        intake.move(-speed);
        return;
    }

    intake.brake();
}
```
This code is using boolean inputs to ask which button is being pressed. From that information, it then decides what to activate, notice that even if both buttons are being pressed, the `in` parameter will beat the brake command and the `out` parameter.\
\
Now you've written a simple program inside your helper function! But to make it run, we have to define motor controls.\
\
**Final code for our example:**
```
In helpers.cpp:
void intakeControls(const bool in, const bool out, const float speed) {
    if (in) {
        intake.move(speed);
        return;
    }

    if (out) {
        intake.move(-speed);
        return;
    }

    intake.brake();
}
```

## Defining motor controls
Defining motor controls is probably one of the silliest looking parts, but with practice it should make sense. To begin, navigate to the `helpers.hpp` file and find this block of code:
```
struct motorControlOptions {
    /*
    Do NOT touch the assigned type   |           | change amount and  | do not change
                                        v           v names as needed    v given value
    */
    std::optional<pros::controller_digital_e_t> NA1 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA2 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA3 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA4 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA5 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA6 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA7 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA8 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA9 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA10 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA11 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA12 = std::nullopt;
};
```
For our intake function, let's rename `NA1` and `NA2` to `intakeIn` and `intakeOut` respectively. Though, you can also make your own names. Our example code should look something like the following:
```
struct motorControlOptions {
    /*
    Do NOT touch the assigned type   |           | change amount and  | do not change
                                        v           v names as needed    v given value
    */
    std::optional<pros::controller_digital_e_t> intakeIn = std::nullopt;
    std::optional<pros::controller_digital_e_t> intakeOut = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA3 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA4 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA5 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA6 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA7 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA8 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA9 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA10 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA11 = std::nullopt;
    std::optional<pros::controller_digital_e_t> NA12 = std::nullopt;
};
```
This is a struct, it's the struct we use for our motorControls, what it allows us to do is feed a large amount of related data to a function at once, so in our case we can feed all of the motor controls at once and easily change names.
\
Move back to `helpers.cpp` and scroll down to the `motorControls` function, you should see something like:
```
void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {
    intakeControls(
        buttonStatus(options.NA1),
        buttonStatus(options.NA2),
        speedOptions.NA1
    );

    [Other code here]
}
```
Change the names of the two parameters from `options.NA1` and `options.NA2` to your newly chosen names. For our example project, it would look as follows:
```
void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {
    intakeControls(
        buttonStatus(options.intakeIn),
        buttonStatus(options.intakeOut),
        speedOptions.NA1
    );

    [Other code here]
}
```
The intake controls struct is now inputting the newly named struct elements, meaning that whatever we assign to `intakeIn` and `intakeOut` will now be used here.
\
The controls haven't actually been defined yet. To do this, go your `main.cpp` file and scroll until you find the `motorControls` function in main, it should look as follows:
```
motorControls({
    //Controls options for motors
    //remove entire line for no control of said motor
    .NA1 = std::nullopt,
    .NA2 = std::nullopt,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt,

},{
    //Speed options for the motors
    //remove entire line for default speed of 100% for said motor
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
For now, we will only change `.NA1` and `.NA2`. Start by changing their names to match the same ones you typed out earlier, for our example our intake function would be:
```
motorControls({
    //Controls options for motors
    //remove entire line for no control of said motor
    .intakeIn = std::nullopt,
    .intakeOut = std::nullopt,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt,

},{
    //Speed options for the motors
    //remove entire line for default speed of 100% for said motor
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
Finally, we can assign controller buttons to these! To start, assign your first one to some [button](#pros-controller-button-library), for our example, we will assign `.intakeIn` to `pros::E_CONTROLLER_DIGITAL_UP` which is the up-arrow [button](#pros-controller-button-library) on the controller. Then for our example, `.intakeOut` will be assigned to `pros::E_CONTROLLER_DIGITAL_DOWN`, the controller down-arrow. Your final should look something like this (with your own naming, of course):
```
motorControls({
    //Controls options for motors
    //remove entire line for no control of said motor
    .intakeIn = pros::E_CONTROLLER_DIGITAL_UP,
    .intakeOut = pros::E_CONTROLLER_DIGITAL_DOWN,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt,

},{
    //Speed options for the motors
    //remove entire line for default speed of 100% for said motor
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
Earlier, we made `intakeIn` and `intakeOut` part of our struct, now we need to tell our function that they're going to be buttons in the controller (remember earlier we saw that they're all defaulted to `std::nullopt`). Also notice how only up to `.NA6` is written, earlier you saw that the struct has up to `.NA12`. The reasoning is that the struct has defaults already given, so if you delete `.NA3` through `.NA6` everything would still work since they were also defaulted to `std::nullopt` in the struct definition. Similarly to the extra motor helper functions (`motorHelper2` and `motorHelper3`), if you don't use these other NA values, they can be deleted in the struct definition.\
\
Now download it and test it! Does holding your first [button](#pros-controller-button-library) move it forward/up/in and your second [button](#pros-controller-button-library) moves it backward/down/out? If so, you've successfully coded a working helper function with defined controls!\
\
**Final code for our example:**
```
In helpers.hpp:
    struct motorControlOptions {
        /*
        Do NOT touch the assigned type   |           | change amount and  | do not change
                                            v           v names as needed    v given value
        */
        std::optional<pros::controller_digital_e_t> intakeIn = std::nullopt;
        std::optional<pros::controller_digital_e_t> intakeOut = std::nullopt;
    };

In helpers.cpp:
    void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {
    intakeControls(
        buttonStatus(options.intakeIn),
        buttonStatus(options.intakeOut),
        speedOptions.NA1
    );

    [Other code here]
    }

In main.cpp:
    motorControls({
        //Controls options for motors
        //remove entire line for no control of said motor
        .intakeIn = pros::E_CONTROLLER_DIGITAL_UP,
        .intakeOut = pros::E_CONTROLLER_DIGITAL_DOWN

    },{
        //Speed options for the motors
        //remove entire line for default speed of 100% for said motor
        .NA1 = 127,
        .NA2 = 127,
        .NA3 = 127
    });
```
**Notice:** For the example, the other template values (`options.NA3` through `options.NA12`) weren't needed, so they were removed from the code completely.

## Defining motor speeds
Following similar steps as before, move back to the `helpers.hpp` file and find the `motorSpeedOptions` struct. Change `NA1` to be a name suitable for you, in the case of the example, a good name would be `intakeSpeed`. Now move to the `helpers.cpp` file and go to the `motorControls` function, inside of it is your function which still calls `speedOptions.NA1`, change `NA1` to your new name. For our example project, it will now look as follows:
```
In helpers.hpp:
    struct motorSpeedOptions {
        double intakeSpeed = 127;
        double NA2 = 127;
        double NA3 = 127;
        double NA4 = 127;
        double NA5 = 127;
    };

In helpers.cpp:
	void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {
        intakeControls(
            buttonStatus(options.intakeIn),
            buttonStatus(options.intakeOut),
            speedOptions.intakeSpeed
        );

        [Other code]
    }
```
**Notice:** Because we don't need the status of the button we simply call the struct's member which is named `intakeSpeed`.\
\
Now, we need to set the speed. Go to `main.cpp` and find your motorControls code, it should look something like this:
```
motorControls({
    //Controls options for motors
    //remove entire line for no control of said motor
    .intakeIn = pros::E_CONTROLLER_DIGITAL_UP,
    .intakeOut = pros::E_CONTROLLER_DIGITAL_DOWN,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt,

},{
    //Speed options for the motors
    //remove entire line for default speed of 100% for said motor
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
Change `.NA1` to be your new name, in our case it will become `.intakeSpeed`. Now change 127 to be whatever speed you prefer. Now check if it builds and test it, if it works, you've successfully created a working helper function with customizable speed!
>[!TIP]
>There is a [motorVelocity function](#motorvelocity-function) which can be called, it takes integer percentage values from -100 to 100 and converts them to the -127 to 127 range. To use it, you can write something like:\
>`.intakeSpeed = motorVelocity(80);`\
>This will run the motor at 80% speed.
\
**Final code for our example:**
```
In helpers.hpp:
    struct motorSpeedOptions {
        double intakeSpeed = 127;
    };

In helpers.cpp:
	void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {
        intakeControls(
            buttonStatus(options.intakeIn),
            buttonStatus(options.intakeOut),
            speedOptions.intakeSpeed
        );

        [Other code]
    }

In main.cpp:
    motorControls({
        //Controls options for motors
        //remove entire line for no control of said motor
        .intakeIn = pros::E_CONTROLLER_DIGITAL_UP,
        .intakeOut = pros::E_CONTROLLER_DIGITAL_DOWN,

    },{
        //Speed options for the motors
        //remove entire line for default speed of 100% for said motor
        .intakeSpeed = 127,
    });
```
**Notice:** For the example, the other template values (`speedOptions.NA2` through `speedOptions.NA6`) weren't needed, so they were removed from the code completely.

