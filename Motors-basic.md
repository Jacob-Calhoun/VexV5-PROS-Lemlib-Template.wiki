## Define your motors
Now let's define some motors. Navigate back to `globals.hpp` and find the motor lines similar to\
`extern pros::Motor Motor1;`\
To start, let's change the motor's name from `Motor1` to something on your robot, try replacing it with `lift`, `claw`, `intake`, or whatever else you may have. Now navigate back to the `globals.cpp` file and find the line that looks like\
`pros::Motor Motor1(1, pros::v5::MotorGearset::green);`\
This also follows the same format, but we only write a number like `1`/`-1` rather than `{1}`/`{-1}`. Continue on by changing the `Motor1` name to match whatever you wrote in your `globals.hpp` file and give it the port number to that part of your robot. Then make sure your motor gearset matches the motor cartridge you're using.\
**Example:**
```
In globals.hpp file:
    extern pros::Motor intake;
    extern pros::Motor lift;
    extern pros::Motor claw;

In globals.cpp file:
    pros::Motor intake(4, pros::v5::MotorGearset::green);
    pros::Motor lift(-7, pros::v5::MotorGearset::blue);
    pros::Motor claw(12, pros::v5::MotorGearset::red);
```
**Notice:** Unlike the template, the Motor4 and Motor5 lines are missing, this is because we can delete them if they're not being used. However, the contrary is also true, if you require more than just 5 motors, you may create your own motors on new lines by copying the same format. But be cautious, if you remove the motor declaration and definition, ensure you remove any other areas where it is used.\
\
Now let's give it a brake mode using the [motor.set_brake_mode function](#motorset_brake_mode-function), navigate to `main.cpp` and scroll until you find something like
```
//Set encoder unit, brake mode, tare position, and zero position here
    Motor1.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor2.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor3.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor4.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor5.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
```
We're going to rename `Motor1` to our chosen name and pick a new brake mode from the [brake modes library](#motor-brake-modes-library), for our example, we'll pick one for each option (if you're following with your own choices, you can use any combination), so our new code will look like this:
```
//Set encoder unit, brake mode, tare position, and zero position here
    intake.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);
    lift.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);
    claw.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor4.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    Motor5.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
```
**Notice:** If you removed the definitions and declarations of some of these motors (like `Motor4` and `Motor5`), you would also need to remove their corresponding lines. In this case, the corresponding lines are setting the brake mode for the motor.\
\
Now that we have all of this defined, let's test it! Find something in `main.cpp` that looks similar to the following:
```
void opcontrol () {
    //temporary code
```
Under the temporary code section, write `[your motor's name].move(127);`. This is using the [motor.move function](#motormove-function) to tell the computer to move your motor at full speed. Then we will write the [pros delay function](#prosdelay-function) `pros::delay(2500);` which tells the computer to wait 2.5 seconds before continuing to the next step. Finally, we can use the [motor.brake function](#motorbrake-function) by writing `[your motor's name].brake();`, this will tell the motor to brake using our newly selected brake option.\
**Example:**
```
void opcontrol() {
    //temporary code
        intake.move(127);
        pros::delay(2500);
        intake.brake();
```
Now download this by following the same [download instructions](#downloading-code) from before. Once done, run the code and click A to exit the autonomous selector, the motor should start spinning. If the motor spins for 2.5 seconds before stopping, you've properly declared, defined, and called a motor! If not, refer back to the above and check for any errors.\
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
Change the name of this helper function to something fitting for what your declared motor is going to do, something like `liftControls`,`clawControls`, or `intakeControls`. Then we need to make sure the parameters make sense, ask "does this motor move your part forward/backward, up/down, in/out, open/close, etc?" Once you've decided, change the names of `forward` and `backward` to match your function. Then navigate to your `helpers.cpp` and find the line that looks like\
`void motorHelper1(const bool forward, const bool backward, const float speed) {`\
Change the name from `motorHelper1` to match the name in your `helpers.hpp` folder, then change the `forward`/`backward` to the new names you picked in your `helpers.hpp`. Some examples are as follows:\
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
**Note:** Similarly to the motors, if you do not plan on using these extra motor helper functions, you can delete them. If you need more, you can copy the format in the `helpers.hpp` file and in the `helpers.cpp` file (or directly from the documentation) and write them into the motorControls function with the same format as the other functions.\
\
Once you've finished that, you're going to scroll further down in your `helpers.cpp` file until you find the `motorControls` function, which should look like\
`void motorControls(const struct motorControlOptions& options, const struct motorSpeedOptions& speedOptions) {`\
Inside of it, you should find something similar to the following:
```
motorHelper1(
    buttonStatus(options.NA1),
    buttonStatus(options.NA2),
    speedOptions.NA1
);
```
This must be renamed to the same name as your new function, to do this, simply replace `motorHelper1` with your new function name. This will be where your function is called and soon will run a program. But for now, you've made a helper function!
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

We're now going to add code here, let's start on a simple idea: We want a motor to spin forwards when you click the `in` button and backwards when we click the `out` button (for preface, these boolean[^3] inputs are buttons that we will define in [the next section](#defining-motor-controls)). Let's start this by writing our `in` conditional, we will write
```
if (in) {
    intake.move(speed);
    return;
}
```
This may seem like a jump, but this can be broken apart.\
The `if (in)` is asking if the `in` boolean[^3] is set to true, in the example code's context, this will eventually mean "is the selected button being held?"\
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
**Note:** For these, we can similarly delete and add more as needed, though, any that are deleted need to be removed everywhere. (Hint: `main.cpp` and `helpers.cpp` both have references to `NA1` through `NA6`).\
\
These will soon be our new controls for our intake helper function. To do this, move back to `helpers.cpp` and scroll down to the `motorControls` function, you should see something like:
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
You've now told your code which values to use through more clarified naming conventions! However, the controls haven't actually been defined yet. To do this, go your `main.cpp` file and scroll until you find the `motorControls` function in main, it should look as follows:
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
**Note:** You can remove .NA3 through .NA6 if you're not using them, you can also add more, but if you add more, make sure you also create them in the struct (Hint: The large `struct motorControlOptions` code block in `helpers.hpp` is where you add/delete lines)\
\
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
Now download it and test it! Does holding your first [button](#pros-controller-button-library) move it forward/up/in and your second [button](#pros-controller-button-library) moves it backward/down/out? If so, you've successfully coded a working helper function with defined controls!
>[!NOTE]
>If your forward/up/in goes backward/down/out, flip your motor port to be negative.

But what if your motor intake is spinning too fast? How do we turn it down? Using the speedOptions struct we can set speeds other than the default 100%!\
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
