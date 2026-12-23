## Define your motor groups
Now let's define some motor groups. Navigate back to `globals.hpp` and find the motor group lines similar to\
`extern pros::MotorGroup MotorGroup1;`\
\
To start, let's change the motor group's name from `MotorGroup1` to something on your robot, try replacing it with `lift`, `claw`, `intake`, or whatever else is on your robot. Navigate to the `globals.cpp` file and find the line that looks like\
`pros::MotorGroup MotorGroup1(1, pros::v5::MotorGearset::green);`\
\
Change the `MotorGroup1` name to match whatever you wrote in your `globals.hpp`. Then make sure your [motor gearset](Used-libraries#motor-gear-catrdidge-library) matches the motor cartridge you're using for your motor group.\
**Example:**
```cpp
In globals.hpp file:
    extern pros::MotorGroup liftGroup;
    extern pros::MotorGroup intakeGroup;
    extern pros::MotorGroup clawGroup;

In globals.cpp file:
    pros::MotorGroup liftGroup({15,-16}, pros::v5::MotorGearset::blue);
    pros::MotorGroup intakeGroup({-5,-10,13,17}, pros::v5::MotorGearset::green);
    pros::MotorGroup clawGroup({2,4,18}, pros::v5::MotorGearset::red);
```
>The `MotorGroup4` and `MotorGroup5` lines are missing, this is because we can delete them if they're not being used. Ensure ever mention of the motor group is deleted, though. If you require more than just 5 motors groups, you may create your own motors on new lines by copying the same format.

Now let's give it a brake mode using the [motorGroup.set_brake_mode function](Used-functions#motorgroupset_brake_mode-function), navigate to `main.cpp` and scroll until you find something like:
```cpp
//Set encoder unit, brake mode, tare position, and zero position here
    MotorGroup1.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup2.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup3.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup4.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup5.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
```
We're going to rename `MotorGroup1` to our chosen name and pick a new brake mode from the [brake modes library](Used-libraries#motor-brake-modes-library), for the example, its code would look like this:
```cpp
//Set encoder unit, brake mode, tare position, and zero position here
    intakeGroup.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);
    liftGroup.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);
    clawGroup.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
```
>If you removed the definitions and declarations of some of these motors (like `Motor4` and `Motor5`), you would also need to remove their corresponding lines. In this case, the corresponding lines are setting the brake mode for the motor.

Let's test it. Find something in `main.cpp` that looks similar to the following:
```cpp
void opcontrol () {
    //temporary code
```
Under the temporary code section, write `[your motor group's name].move(127);`,`pros::delay(2500);`, and `[your motor group's name].brake();`.
**Example:**
```cpp
void opcontrol() {
    //temporary code
        liftGroup.move(127);
        pros::delay(2500);
        liftGroup.brake();
```
Now download the code and run it, if the motor group moves forward for 2.5 seconds and then stops, the code is working.\
\
**Final code for our example:**
```cpp
In globals.hpp:
    extern pros::MotorGroup liftGroup;
    extern pros::MotorGroup intakeGroup;
    extern pros::MotorGroup clawGroup;

In globals.cpp:
    pros::MotorGroup liftGroup({15,-16}, pros::v5::MotorGearset::blue);
    pros::MotorGroup intakeGroup({-5,-10,13,17}, pros::v5::MotorGearset::green);
    pros::MotorGroup clawGroup({2,4,18}, pros::v5::MotorGearset::red);

In main.cpp:
    //Set encoder unit, brake mode, tare position, and zero position here
        intakeGroup.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);
        liftGroup.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);
        clawGroup.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    
    // [Other code]

    void opcontrol() {
        //temporary code
            liftGroup.move(127);
            pros::delay(2500);
            liftGroup.brake();
        
        // [Other code]
    }
```

## Making motor group helper functions
Helper functions are extremely important. They allow us to tell the robot what to do and when. They also allow us to make code more legible and keep it sorted into nicer groupings which make bugs easier to spot and isolate.\
\
Let's start by declaring a helper function. Navigate to `helpers.hpp` and find the line which says\
`void motorGroupHelper1(const bool forward, const bool backward, const double speed);`\
Change the name of this helper function to something fitting for what your declared motor group is going to do, something like `liftGroupControls`,`clawGroupControls`, or `intakeGroupControls`. Then make sure the parameters make sense, ask "does this motor group move your part forward/backward, up/down, in/out, open/close, etc?" Once you've decided, change the names of `forward` and `backward` to match your function. Then navigate to your `helpers.cpp` and find the line that looks like\
`void motorGroupHelper1(const bool forward, const bool backward, const double speed) {`\
\
Change the name from `motorGroupHelper1` to match the name in your `helpers.hpp` folder, then change the `forward`/`backward` to the new names you picked in your `helpers.hpp`. Some examples are as follows:\
**1. Lift system which moves up/down**
```cpp
In helpers.hpp:
    void liftGroupControls(const bool up, const bool down, const double speed);

In helpers.cpp:
    void liftGroupControls(const bool up, const bool down, const double speed) {
        // [Code here]
    }
```
\
**2. Intake system which takes pieces in/out**
```cpp
In helpers.hpp:
    void intakeGroupControls(const bool in, const bool out, const double speed);

In helpers.cpp:
    void intakeGroupControls(const bool in, const bool out, const double speed) {
        // [Code here]
    }
```
>Similarly to the motor groups, if you do not plan on using these extra motor group helper functions, you can delete them. If you need more, you can copy the format in the `helpers.hpp` file and in the `helpers.cpp` file (or directly from the documentation) and write them into the motorControls function with the same format as the other functions.

Once you've finished that, you're going to scroll further down in your `helpers.cpp` file until you find the `motorControls` function, which should look like\
`void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {`\
\
Inside of it, you should find something similar to the following:
```cpp
motorGroupHelper1(
    buttonStatus(options.NA7),
    buttonStatus(options.NA8),
    speedOptions.NA4
);
```
\
This must be renamed to the same name as your new function, to do this, simply replace `motorGroupHelper1` with your new function name. This will be where your function is called and soon will run a program. But for now, you've made a helper function!
**Example:**
```cpp
liftGroupControls(
    buttonStatus(options.NA1),
    buttonStatus(options.NA2),
    speedOptions.NA1
);
```
\
**Final code for our example:**
```cpp
In helpers.hpp:
    void liftGroupControls(const bool in, const bool out, const double speed);

In helpers.cpp:
    void liftGroupControls(const bool in, const bool out, const double speed) {

    }

    // [Other code]

    void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
        liftGroupControls(
            buttonStatus(options.NA7),
            buttonStatus(options.NA8),
            speedOptions.NA4
        );
    }
```
>Because our example project doesn't use `motorGroupHelper2` or `motorGroupHelper3` they were removed from the code completely.

## Writing a simple program inside our motor group helper function
Since you've created the helper function, now you need to write code inside it. Look back at your function definition, it should currently look something like
```cpp
void liftGroupControls(const bool up, const bool down, const double speed) {

}
```
>Yours may have different names, which is dependent on what the robot is doing.

We're now going to add code here, let's start on a simple idea: We want a motor to spin forwards when you click the `up` button and backwards when we click the `down` button . Let's start this by writing our `up` conditional, we will write
```cpp
if (up) {
    liftGroup.move(speed);
    return;
}
```
This code block simply tells the motor to move if the button is being pressed. The `return;` line tells the function to exit early, stopping any other code within the function from running for that iteration.\
\
Now what about when it should move down? Let's write something similar, under our new code block, we will write something like
```cpp
if (down) {
    liftGroup.move(-speed);
    return;
}
```
This is almost exactly the same, except now the code is asking about the `down` button and is spinning in the opposite direction (due to it being the negative speed value). Finally, what if it should brake when not being pressed? Under the other two block codes, write `[your motor group's name].brake();`. The `return;` line avoids the braking command unless you're not pressing any button.\
The final code for our example looks as follows:
```cpp
void liftGroupControls(const bool up, const bool down, const double speed) {
    if (up) {
        liftGroup.move(speed);
        return;
    }

    if (down) {
        liftGroup.move(-speed);
        return;
    }

    liftGroup.brake();
}
```
>Again, your code may look slightly different or have different names, that's okay. However, if your code isn't working as desired, follow the example's steps.

Now you've written a simple program inside your helper function! But to make it run, we have to define motor controls.\
\
**Final code for our example:**
```cpp
In helpers.cpp:
void liftGroupControls(const bool up, const bool down, const double speed) {
    if (up) {
        liftGroup.move(speed);
        return;
    }

    if (down) {
        liftGroup.move(-speed);
        return;
    }

    liftGroup.brake();
}
```

## Defining motor group controls
Defining motor group controls is probably one of the silliest looking parts, but with practice it should make sense. To begin, navigate to the `helpers.hpp` file and find this block of code:
```cpp
struct motorGroupControlOptions {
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
For our intake function, let's rename `NA1` and `NA2` to `liftGroupUp` and `liftGroupDown` respectively. Our example code looks like the following:
```cpp
struct motorControlOptions {
    /*
    Do NOT touch the assigned type   |           | change amount and  | do not change
                                        v           v names as needed    v given value
    */
    std::optional<pros::controller_digital_e_t> liftGroupUp = std::nullopt;
    std::optional<pros::controller_digital_e_t> liftGroupDown = std::nullopt;
};
```
>For these, we can similarly delete and add more as needed, though, any that are deleted need to be removed everywhere.\
>Hint: `main.cpp` and `helpers.cpp` both have references to `NA1` through `NA6`.

These will soon be our new controls for our intake helper function. To do this, move back to `helpers.cpp` and scroll down to the `motorGroupControls` function, you should see something like:
```cpp
void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
    liftGroupControls(
        buttonStatus(options.NA1),
        buttonStatus(options.NA2),
        speedOptions.NA1
    );

    // [Other code here]
}
```
Change the names of the two parameters from `options.NA1` and `options.NA2` to your newly chosen names. For our example project, it would look as follows:
```cpp
void motorControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
    liftGroupControls(
        buttonStatus(options.liftGroupUp),
        buttonStatus(options.liftGroupDown),
        speedOptions.NA1
    );

    // [Other code here]
}
```
\
You've now told your code which values to use through more clarified naming conventions! However, the controls haven't actually been defined yet. To do this, go your `main.cpp` file and scroll until you find the `motorGroupControls` function in main, it should look as follows:
```cpp
motorGroupControls({
    //Controls options for motor groups
    //remove entire line for no control of said motor group
    .NA1 = std::nullopt,
    .NA2 = std::nullopt,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt,

},{
    //Speed options for the motor groups
    //remove entire line for default speed of 100% for said motor group
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
For now, we will only change `.NA1` and `.NA2`. Start by changing their names to match the same ones you typed out earlier, for our example our intake function would be:
```cpp
motorControls({
    //Controls options for motor groups
    //remove entire line for no control of said motor group
    .liftGroupUp = std::nullopt,
    .liftGroupDown = std::nullopt,

},{
    //Speed options for the motor groups
    //remove entire line for default speed of 100% for said motor group
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
>The extra lines were removed because they were not being used

Finally, we can assign controller buttons to these! To start, assign your first one to some [button](#pros-controller-button-library), for our example, we will assign `.liftGroupUp` to `pros::E_CONTROLLER_DIGITAL_L1` which is the up-arrow [button](#pros-controller-button-library) on the controller. Then for our example, `.liftGroupDown` will be assigned to `pros::E_CONTROLLER_DIGITAL_L2`, the controller down-arrow. Your final should look something like this (with your own naming, of course):
```cpp
motorGroupControls({
    //Controls options for motor groups
    //remove entire line for no control of said motor group
    .liftGroupUp = pros::E_CONTROLLER_DIGITAL_L1,
    .liftGroupDown = pros::E_CONTROLLER_DIGITAL_L2,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt,

},{
    //Speed options for the motor groups
    //remove entire line for default speed of 100% for said motor group
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
Now download it and test it! Does holding your first button move it forward/up/in (our example should be up) and your second button moves it backward/down/out (our example should be down)? If so, you've successfully coded a working helper function with defined controls!
>[!NOTE]
>If your forward/up/in goes backward/down/out, flip your motor group ports from negative to positive and positive to negative.

But what if your motor lift is spinning too fast? How do we turn it down? Using the speedOptions struct we can set speeds other than the default 100%!\
\
**Final code for our example:**
```cpp
In helpers.hpp:
    struct motorGroupControlOptions {
        /*
        Do NOT touch the assigned type   |           | change amount and  | do not change
                                            v           v names as needed    v given value
        */
        std::optional<pros::controller_digital_e_t> liftGroupUp = std::nullopt;
        std::optional<pros::controller_digital_e_t> liftGroupDown = std::nullopt;
    };

In helpers.cpp:
    void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
    liftGroupControls(
        buttonStatus(options.liftGroupUp),
        buttonStatus(options.liftGroupDown),
        speedOptions.NA1
    );

    // [Other code here]
    }

In main.cpp:
    motorControls({
        //Controls options for motor groups
        //remove entire line for no control of said motor group
        .liftGroupUp = pros::E_CONTROLLER_DIGITAL_L1,
        .liftGroupDown = pros::E_CONTROLLER_DIGITAL_L2

    },{
        //Speed options for the motor groups
        //remove entire line for default speed of 100% for said motor group
        .NA1 = 127,
        .NA2 = 127,
        .NA3 = 127
    });
```
>For the example, the other template values (`options.NA3` through `options.NA12`) weren't needed, so they were removed from the code completely.

## Defining motor group speeds
Move to the `helpers.hpp` file and find the `motorGroupSpeedOptions` struct, it looks similar to the following:
```cpp
    struct motorGroupSpeedOptions {
        double NA1 = 127;
        double NA2 = 127;
        double NA3 = 127;
        double NA4 = 127;
        double NA5 = 127;
        double NA6 = 127;
    };
```
Change `NA1` to be a name suitable for you, in the case of the example, a good name would be `liftGroupSpeed`. Now move to the `helpers.cpp` file and go to the `motorGroupControls` function, inside of it is your function which still calls `speedOptions.NA1`, change `NA1` to your new name. For our example project, it will now look as follows:
```cpp
In helpers.hpp:
    struct motorGroupSpeedOptions {
        double liftGroupSpeed = 127;
        double NA2 = 127;
        double NA3 = 127;
        double NA4 = 127;
        double NA5 = 127;
    };

In helpers.cpp:
	void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
        liftGroupControls(
            buttonStatus(options.liftGroupUp),
            buttonStatus(options.liftGroupDown),
            speedOptions.liftGroupSpeed
        );

        // [Other code]
    }
```
>Because we don't need the status of the button we simply call the struct's member which is named `liftGroupSpeed`.

Now, the motor's speed may not have to be 100%. Go to `main.cpp` and find the motorGroupControls code, it should look something like this:
```cpp
motorGroupControls({
    //Controls options for motor groups
    //remove entire line for no control of said motor group
    .liftGroupUp = pros::E_CONTROLLER_DIGITAL_L1,
    .liftGroupDown = pros::E_CONTROLLER_DIGITAL_L2,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt,

},{
    //Speed options for the motor groups
    //remove entire line for default speed of 100% for said motor group
    .NA1 = 127,
    .NA2 = 127,
    .NA3 = 127
});
```
Change `.NA1` to be your new name, in our case it will become `.liftGroupSpeed`. Now change 127 to be whatever speed you prefer. Now check if it builds and test it, if it works, you've successfully created a working helper function with customizable speed!\
\
**Final code for our example:**
```cpp
In helpers.hpp:
    struct motorGroupSpeedOptions {
        double liftGroupSpeed = 127;
    };

In helpers.cpp:
	void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
        liftGroupControls(
            buttonStatus(options.liftGroupUp),
            buttonStatus(options.liftGroupDown),
            speedOptions.liftGroupSpeed
        );

        // [Other code]
    }

In main.cpp:
    motorGroupControls({
        //Controls options for motor groups
        //remove entire line for no control of said motor group
        .liftGroupUp = pros::E_CONTROLLER_DIGITAL_L1,
        .liftGroupDown = pros::E_CONTROLLER_DIGITAL_L2,

    },{
        //Speed options for the motor groups
        //remove entire line for default speed of 100% for said motor group
        .liftGroupSpeed = 127,
    });
```
>For the example, the other template values (`speedOptions.NA2` through `speedOptions.NA6`) weren't needed, so they were removed from the code completely.
