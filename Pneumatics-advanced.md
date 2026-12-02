# Motor groups
This section will focus on motors and what you can do with them, extra coding options and abilities may be located in the [extra syntax section](#extra-stuff)

## Define your motor groups
Now let's define some motor groups. Navigate back to `globals.hpp` and find the motor group lines similar to\
`extern pros::MotorGroup MotorGroup1;`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is a motor group declaration[^4]. It follows a similar declaration format to the drivetrain. `extern pros::MotorGroup` tells us that this is a motor group which will be defined elsewhere. `MotorGroup1` is the name of our declared motor group.\
\
To start, let's change the motor group's name from `MotorGroup1` to something on your robot, try replacing it with `lift`, `claw`, `intake`, or whatever else you may have. Now navigate back to the `globals.cpp` file and find the line that looks like\
`pros::MotorGroup MotorGroup1(1, pros::v5::MotorGearset::green);`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is a motor group definition. It follows a similar definition format to the drivetrain. `pros::MotorGroup` tells us that this is a motor group, and `MotorGroup1` is the name of our defined motor. `{1,1}` are the motor group's port numbers. When assigning ports, remember that motors in pairs could spin opposite ways, you'll likely need to make one negative. `pros::v5::MotorGearset::green` specifies the motor group's cartridge (55-watt motors are considered green), cartridges should be the same for your entire motor group.\
\
Continue on by changing the `MotorGroup1` name to match whatever you wrote in your `globals.hpp` file and give it the port numbers to that part of your robot. Then make sure your motor gearset matches the motor cartridge you're using for your motor group.\
**Example:**
```
In globals.hpp file:
    extern pros::MotorGroup liftGroup;
    extern pros::MotorGroup intakeGroup;
    extern pros::MotorGroup clawGroup;

In globals.cpp file:
    pros::MotorGroup liftGroup({15,-16}, pros::v5::MotorGearset::blue);
    pros::MotorGroup intakeGroup({-5,-10,13,17}, pros::v5::MotorGearset::green);
    pros::MotorGroup clawGroup({2,4,18}, pros::v5::MotorGearset::red);
```
**Notice:** Unlike the template, the MotorGroup4 and MotorGroup5 lines are missing, this is because we can delete them if they're not being used. However, the contrary is also true, if you require more than just 5 motors groups, you may create your own motors on new lines by copying the same format. But be cautious, if you remove the motor group declaration and definition, ensure you remove any other areas where it is used.\
\
Now let's give it a brake mode using the [motorGroup.set_brake_mode function](#motorgroupset_brake_mode-function), navigate to `main.cpp` and scroll until you find something like
```
//Set encoder unit, brake mode, tare position, and zero position here
    MotorGroup1.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup2.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup3.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup4.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
    MotorGroup5.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This section is referring to our template motor groups, notice how they are using the name to call the function. Because we changed the name of the motor group in the definition and declaration, we also have to change it wherever else it's mentioned.\
\
We're going to rename `MotorGroup1` to our chosen name and pick a new brake mode from the [brake modes library](#motor-brake-modes-library), for our example, we'll pick one for each option (if you're following with your own choices, you can use any combination), so our new code will look like this:
```
//Set encoder unit, brake mode, tare position, and zero position here
    intakeGroup.set_brake_mode(pros::E_MOTOR_BRAKE_COAST);
    liftGroup.set_brake_mode(pros::E_MOTOR_BRAKE_HOLD);
    clawGroup.set_brake_mode(pros::E_MOTOR_BRAKE_BRAKE);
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
Under the temporary code section, write `[your motor group's name].move(127);`. This is using the [motorGroup.move function](#motorGroupmove-function) to tell the computer to move your motor at full speed. Then we will write the [pros delay function](#prosdelay-function) `pros::delay(2500);` which tells the computer to wait 2.5 seconds before continuing to the next step. Finally, we can use the [motorGroup.brake function](#motorGroupbrake-function) by writing `[your motor group's name].brake();`, this will tell the motor to brake using our newly selected brake option.\
**Example:**
```
void opcontrol() {
    //temporary code
        liftGroup.move(127);
        pros::delay(2500);
        liftGroup.brake();
```
Now download this by following the same [download instructions](#downloading-code) from before. Once done, run the code and click A to exit the autonomous selector, the motor group should start spinning. If the motor group spins for 2.5 seconds before stopping, you've properly declared, defined, and called a motor! If not, refer back to the above and check for any errors.\
\
**Note:** You can test your other motor groups doing the same thing, but for the sake of simplicity only one is shown.\
\
**Final code for our example:**
```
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
    
    [Other code]

    void opcontrol() {
        //temporary code
            liftGroup.move(127);
            pros::delay(2500);
            liftGroup.brake();
        
        [Other code]
    }
```

## Making motor group helper functions
Helper functions are extremely important. They allow us to tell the robot what to do and when. They also allow us to make code more legible and keep it sorted into nicer groupings which make bugs easier to spot and isolate.\
\
Let's start by declaring a helper function. Navigate to `helpers.hpp` and find the line which says\
`void motorGroupHelper1(const bool forward, const bool backward, const float speed);`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is a helper function declaration included in the template. It serves to show you the structure of helper functions and how you'll write them. In the case of motor group helper functions, they'll normally be structured to take two button inputs (in our case they're the forward and backward parameters) and one speed value (in our case it's called speed). As stated before, declarations tell the computer that this function exists somewhere. Special to the case of functions, though, it also tells the computer what parameters (things like `const bool forward`) the function expects, the parameter types (like `bool` and `float`), and the parameter names (like `forward`,`backward`, and `speed`).\
\
Change the name of this helper function to something fitting for what your declared motor group is going to do, something like `liftGroupControls`,`clawGroupControls`, or `intakeGroupControls`. Then we need to make sure the parameters make sense, ask "does this motor move your part forward/backward, up/down, in/out, open/close, etc?" Once you've decided, change the names of `forward` and `backward` to match your function. Then navigate to your `helpers.cpp` and find the line that looks like\
`void motorGroupHelper1(const bool forward, const bool backward, const float speed) {`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is the helper function's matching definition. Notice it has the same name and contains the same parameter types in the same order as the original declaration, this is what allows the computer to recognize them as the same function. They work together to tell the computer what this function is (declaration) and what it does (definition). We need to make sure we do the same thing and replicate our new name and function parameter names. Finally, the opening curly brackets (This: "{") tell the computer that everything between it and the closing curly bracket (This: "}") is part of our function's code.\
\
Change the name from `motorGroupHelper1` to match the name in your `helpers.hpp` folder, then change the `forward`/`backward` to the new names you picked in your `helpers.hpp`. Some examples are as follows:\
**1. Lift system which moves up/down**
```
In helpers.hpp:
    void liftGroupControls(const bool up, const bool down, const float speed);

In helpers.cpp:
    void liftGroupControls(const bool up, const bool down, const float speed) {
        [Code here]
    }
```
\
**2. Intake system which takes pieces in/out**
```
In helpers.hpp:
    void intakeGroupControls(const bool in, const bool out, const float speed);

In helpers.cpp:
    void intakeGroupControls(const bool in, const bool out, const float speed) {
        [Future code here]
    }
```
**Note:** Similarly to the motor groups, if you do not plan on using these extra motor group helper functions, you can delete them. If you need more, you can copy the format in the `helpers.hpp` file and in the `helpers.cpp` file (or directly from the documentation) and write them into the motorControls function with the same format as the other functions.\
\
Once you've finished that, you're going to scroll further down in your `helpers.cpp` file until you find the `motorControls` function, which should look like\
`void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is the larger motorGroupControls function just to keep later things grouped into one area, you should never touch its definition line (the one above). The function parameters may be new to you, a structure (struct) is a large blueprint which allows us to input multiple related values and assign them defaults. More details on structs will be found later on.\
\
Inside of it, you should find something similar to the following:
```
motorGroupHelper1(
    buttonStatus(options.NA7),
    buttonStatus(options.NA8),
    speedOptions.NA4
);
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is where we call the motorGroupHelper1 function that we've just customized to our own liking. While formatted on multiple lines, you can imagine it as if the parameters were all on one line. As stated earlier, parameters one and two were buttons, so what is happening here is as follows: we pull `options.NA7` from the struct (which will eventually be renamed and assigned a button on the controller) and pass it into the buttonStatus function, the buttonStatus function will then return a boolean[^3] value based on the state of the button. We then repeat these steps for the second parameter. The third parameter doesn't require the buttonStatus function because it's a speed value.\
\
This must be renamed to the same name as your new function, to do this, simply replace `motorGroupHelper1` with your new function name. This will be where your function is called and soon will run a program. But for now, you've made a helper function!
**Example:**
```
liftGroupControls(
    buttonStatus(options.NA1),
    buttonStatus(options.NA2),
    speedOptions.NA1
);
```
\
**Final code for our example:**
```
In helpers.hpp:
    void liftGroupControls(const bool in, const bool out, const float speed);

In helpers.cpp:
    void liftGroupControls(const bool in, const bool out, const float speed) {

    }

    [Other code]

    void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
        liftGroupControls(
            buttonStatus(options.NA7),
            buttonStatus(options.NA8),
            speedOptions.NA4
        );
    }
```
**Notice:** Because our example project doesn't use `motorGroupHelper2` or `motorGroupHelper3` they were removed from the code completely.

## Writing a simple program inside our motor group helper function
Since you've created the helper function, now you need to write code inside it. Look back at your function *definition*, it should currently look something like
```
void liftGroupControls(const bool up, const bool down, const float speed) {

}
```
>[!NOTE]
>Yours may have different names, that's okay, you can copy the project if it makes more sense that way, but the lesson can be adapted to a different/unique function.

We're now going to add code here, let's start on a simple idea: We want a motor to spin forwards when you click the `up` button and backwards when we click the `down` button (for preface, these boolean[^3] inputs are buttons that we will define in [the next section](#defining-motor-group-controls)). Let's start this by writing our `up` conditional, we will write
```
if (up) {
    liftGroup.move(speed);
    return;
}
```
This may seem like a jump, but this can be broken apart.\
The `if (up)` is asking if the `up` boolean[^3] is set to true, in the example code's context, this will eventually mean "is the selected button being held?"\
The `liftGroup.move(speed);` line is simply saying "the liftGroup motors must start spinning at the value of `speed`."\
The `return;` tells the function that it is done doing what it must and can immediately leave.\
Now what about when it should move down? Let's write something similar, under our new code block, we will write something like
```
if (down) {
    liftGroup.move(-speed);
    return;
}
```
This is almost exactly the same, except now the code is asking about the `down` button and is spinning in the opposite direction (due to it being the negative speed value). Finally, what if it should brake when not being pressed? Under the other two block codes, we will write `liftGroup.brake();`. Now the `return;` line has meaning, without it, our robot would see that we pressed a button, move the motor group, and then immediately brake the motor group. With this `return;` line, we tell the function that once it's activated from a button, it can stop looking for more code to run and exits the function.\
The final code for our example looks as follows:
```
void liftGroupControls(const bool up, const bool down, const float speed) {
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** Notice what's happening here, we're asking if our function parameters are true or false. The `if (up)` line asks if the `up` boolean (our button's status) is set to true or false. If it is, then it tells the motor to spin, crucially, the `return;` line keeps the other code from running. Right now, the return line is mostly used to avoid the `liftGroup.brake();` line, keeping our motor group from immediately stopping.\
**Notice:** Again, your code may look slightly different or have different names, that's okay. However, if your code isn't working as desired, follow the example's steps.\
\
Now you've written a simple program inside your helper function! But to make it run, we have to define motor controls.\
\
**Final code for our example:**
```
In helpers.cpp:
void liftGroupControls(const bool up, const bool down, const float speed) {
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
```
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
For our intake function, let's rename `NA1` and `NA2` to `liftGroupUp` and `liftGroupDown` respectively. Though, you can also make your own names. Our example code should look something like the following:
```
struct motorControlOptions {
    /*
    Do NOT touch the assigned type   |           | change amount and  | do not change
                                        v           v names as needed    v given value
    */
    std::optional<pros::controller_digital_e_t> liftGroupUp = std::nullopt;
    std::optional<pros::controller_digital_e_t> liftGroupDown = std::nullopt;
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** Remember those `options.NA1`/`options.NA2` lines from the helpers.cpp file? This is where they come from. This is a structure (when we make them, we only write struct) and it allows us to create a large input of multiple data types, these values are called members. In our case, all of these data types are the same because they're all going to be buttons. The `= std::nullopt` tells us that the value will be defaulted to nothing unless we tell it otherwise. In a moment, we'll overwrite the default with controller buttons.\
**Note:** For these, we can similarly delete and add more as needed, though, any that are deleted need to be removed everywhere. (Hint: `main.cpp` and `helpers.cpp` both have references to `NA1` through `NA6`).\
\
These will soon be our new controls for our intake helper function. To do this, move back to `helpers.cpp` and scroll down to the `motorGroupControls` function, you should see something like:
```
void motorGroupControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
    liftGroupControls(
        buttonStatus(options.NA1),
        buttonStatus(options.NA2),
        speedOptions.NA1
    );

    [Other code here]
}
```
Change the names of the two parameters from `options.NA1` and `options.NA2` to your newly chosen names. For our example project, it would look as follows:
```
void motorControls(const struct motorGroupControlOptions& options, const struct motorGroupSpeedOptions& speedOptions) {
    liftGroupControls(
        buttonStatus(options.liftGroupUp),
        buttonStatus(options.liftGroupDown),
        speedOptions.NA1
    );

    [Other code here]
}
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** You know our `liftGroupControls` function and how we declared a boolean named `up` and then called it? We're doing something very similar here. Structures (structs) have many related variables, so writing only the structure's name when calling it wouldn't be useful. To call the specific values of the struct, we call the struct by name (our struct names are `options` and `speedOptions`) and then put a period and the specific struct value we're calling. In our case, the 2 struct values we're calling for our intake helper function are the `liftGroupUp` button and `liftGroupDown` button. Putting the notation together, we get `options.liftGroupUp` and `options.liftGroupDown`.\
\
You've now told your code which values to use through more clarified naming conventions! However, the controls haven't actually been defined yet. To do this, go your `main.cpp` file and scroll until you find the `motorGroupControls` function in main, it should look as follows:
```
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
**Note:** You can remove .NA3 through .NA6 if you're not using them, you can also add more, but if you add more, make sure you also create them in the struct (Hint: The large `struct motorGroupControlOptions` code block in `helpers.hpp` is where you add/delete lines)\
\
For now, we will only change `.NA1` and `.NA2`. Start by changing their names to match the same ones you typed out earlier, for our example our intake function would be:
```
motorControls({
    //Controls options for motor groups
    //remove entire line for no control of said motor group
    .liftGroupUp = std::nullopt,
    .liftGroupDown = std::nullopt,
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
Finally, we can assign controller buttons to these! To start, assign your first one to some [button](#pros-controller-button-library), for our example, we will assign `.liftGroupUp` to `pros::E_CONTROLLER_DIGITAL_L1` which is the up-arrow [button](#pros-controller-button-library) on the controller. Then for our example, `.liftGroupDown` will be assigned to `pros::E_CONTROLLER_DIGITAL_L2`, the controller down-arrow. Your final should look something like this (with your own naming, of course):
```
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** Earlier, we made `liftGroupUp` and `liftGroupDown` part of our struct, now we need to tell our function that they're going to be buttons in the controller (remember earlier we saw that they're all defaulted to `std::nullopt`). Also notice how only up to `.NA6` is written, earlier you saw that the struct has up to `.NA12`. The reasoning is that the struct has defaults already given, so if you delete `.NA3` through `.NA6` everything would still work since they were also defaulted to `std::nullopt` in the struct definition. Similarly to the extra motor group helper functions (`motorGroupHelper2` and `motorGroupHelper3`), if you don't use these other NA values, they can be deleted in the struct definition (Hint: The large code block in helpers.hpp is the struct definition, struct definitions are different and go in header files).\
\
Now download it and test it! Does holding your first [button](#pros-controller-button-library) move it forward/up/in (our example should be up) and your second [button](#pros-controller-button-library) moves it backward/down/out (our example should be down)? If so, you've successfully coded a working helper function with defined controls!
>[!NOTE]
>If your forward/up/in goes backward/down/out, flip your motor group ports from negative to positive and positive to negative.

But what if your motor intake is spinning too fast? How do we turn it down? Using the speedOptions struct we can set speeds other than the default 100%!\
\
**Final code for our example:**
```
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

    [Other code here]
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
**Notice:** For the example, the other template values (`options.NA3` through `options.NA12`) weren't needed, so they were removed from the code completely.

## Defining motor group speeds
Following similar steps as before, move back to the `helpers.hpp` file and find the `motorGroupSpeedOptions` struct. Change `NA1` to be a name suitable for you, in the case of the example, a good name would be `liftGroupSpeed`. Now move to the `helpers.cpp` file and go to the `motorGroupControls` function, inside of it is your function which still calls `speedOptions.NA1`, change `NA1` to your new name. For our example project, it will now look as follows:
```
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

        [Other code]
    }
```
**Notice:** Because we don't need the status of the button we simply call the struct's member which is named `liftGroupSpeed`.\
\
Now, we need to set the speed. Go to `main.cpp` and find your motorGroupControls code, it should look something like this:
```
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
Change `.NA1` to be your new name, in our case it will become `.liftGroupSpeed`. Now change 127 to be whatever speed you prefer. Now check if it builds and test it, if it works, you've successfully created a working helper function with customizable speed!
>[!TIP]
>There is a [motorVelocity function](#motorvelocity-function) which can be called, it takes integer percentage values from -100 to 100 and converts them to the -127 to 127 range. To use it, you can write something like:\
>`.liftGroupSpeed = motorVelocity(80);`\
>This will run the motor at 80% speed.
\
**Final code for our example:**
```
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

        [Other code]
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
**Notice:** For the example, the other template values (`speedOptions.NA2` through `speedOptions.NA6`) weren't needed, so they were removed from the code completely.

[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file