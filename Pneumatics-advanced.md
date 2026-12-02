## Pneumatics
This section will focus on pneumatics and what you can do with them, extras may be located in the [extra stuff section](#extra-stuff)

### Define your pneumatics
Similar to earlier, we're now going to define our pneumatic parts. Navigate back to `globals.hpp` and find the motors lines similar to\
`extern pros::adi::Pneumatics Pneumatic1;`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is the same idea as the motor declaration from earlier. It's telling the computer that a pneumatic named Pneumatic1 exists and is defined elsewhere. Notice how we call `pros::adi::Pneumatics` instead of `pros::Motor`.\
\
These will be pneumatic pistons on your robot. To start, let's change the pneumatic's name from `Pneumatic1` to something on your robot, try replacing it with `clawToggle` or `intakeToggle`. Now navigate back to the `globals.cpp` file and find the line that looks like\
`pros::adi::Pneumatics Pneumatic1('A', startRetracted);`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** Pneumatic definitions are also very similar to motor definitions, notice it's in the same format but the type has changed to `pros::adi::Pneumatics` just like the earlier declaration. Unlike motors, pneumatics use a single capital letter as input for their port. This line declares a pneumatic named Pneumatic1 in port A. It also details if the pneumatic starts extended; in our case, it doesn't because we've written `startRetracted`. Different from motors, you don't flip pneumatic directions in the code, you flip the hoses attached to the pneumatic.\
\
Now let's define our new pneumatic. Give it a port letter and choose `startExtended` or `startRetracted`. For our example, we'll pick to start retracted. Our final should look something like the following:
```
In globals.hpp:
    extern pros::adi::Pneumatics clawToggle;

In globals.cpp:
    pros::adi::Pneumatics clawToggle('C', startRetracted);
```
>[!TIP]
>To test if your pneumatic configuration is proper, set its starting position to extended and [download the code](#downloading-code), if it starts extended then everything works! If not, try flipping the hoses around first. If it still fails, check your definition.

### Making pneumatic helper functions
Navigate to `helpers.hpp` and find the line which says\
`void pneumaticHelper1(const bool out, const bool in);`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is a helper function declaration included in the template. It serves to show you the structure of helper functions and how you'll write them. In the case of motor helper functions, they'll normally be structured to take two button inputs (in our case they're the in and out parameters). As stated before, declarations tell the computer that this function exists somewhere. Special to the case of functions, though, it also tells the computer what parameters (things like `const bool in`) the function expects, the parameter types (like `bool`), and the parameter names (like `in` and `out`).\
\
Change the name of this helper function to something fitting for what your declared motor is going to do, something like `clawToggleControls` or `intakeToggleControls`. Then we need to make sure the parameters make sense, ask "does this pneumatic move your part in/out, up/down, toggle, etc?" Once you've decided, change the names of `in` and `out` to match your function. Then navigate to your `helpers.cpp` and find the line that looks like\
`void pneumaticHelper1(const bool out, const bool in) {`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is the helper function's matching definition. Notice it has the same name and contains the same parameter types in the same order as the original declaration, this is what allows the computer to recognize them as the same function. They work together to tell the computer what this function is (declaration) and what it does (definition). We need to make sure we do the same thing and replicate our new name and function parameter names. Finally, the opening curly brackets (This: "{") tell the computer that everything between it and the closing curly bracket (This: "}") is part of our function's code.\
\
Change the name from `pneumaticHelper1` to match the name in your `helpers.hpp` folder, then change the `in`/`out` to the new names you picked in your `helpers.hpp`. Some examples are as follows:\
**Examples:**\
**1. A claw which toggles between open and closed**
```
In helpers.hpp:
    void clawToggleControls(const bool open, const bool close);

In helpers.cpp:
    void clawToggleControls(const bool open, const bool close) {
        [Code here]
    }
```
\
**2. A motor which switches from intake to lift**
```
In helpers.hpp:
    void intakeToLiftToggle(const bool intake, const bool lift);

In helpers.cpp:
    void intakeToLiftToggle(const bool intake, const bool lift) {
        [Code here]
    }
```
\
Once you've finished that, you're going to scroll further down in your `helpers.cpp` file until you find the `pneumaticControls` function, which should look like\
`void pneumaticControls(const struct pneumaticControlOptions& options) {`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is the larger pneumaticControls function just to keep later things grouped into one area, you should never touch its definition line (the one above). The function parameters may be new to you, a structure (struct) is a large blueprint which allows us to input multiple related values and assign them defaults. More details on structs will be found later on.\
\
Inside of it, you should find something similar to the following:
```
pneumaticHelper1(
    buttonStatus(options.NA1),
    buttonStatus(options.NA2),
);
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is where we call the pneumaticHelper1 function that we've just customized to our own liking. While formatted on multiple lines, you can imagine it as if the parameters were all on one line. As stated earlier, parameters one and two were buttons, so what is happening here is as follows: we pull `options.NA1` from the struct (which will eventually be renamed and assigned a button on the controller) and pass it into the buttonStatus function, the buttonStatus function will then return a boolean[^3] value based on the state of the button. We then repeat these steps for the second parameter.\
\
This must be renamed to the same name as your new function, to do this, simply replace `pneumaticHelper1` with your new function name. This will be where your function is called and soon will run a program. But for now, you've made a helper function!\
\
**Final code for our example:**
```
In helpers.hpp:
    void clawToggleControls(const bool open, const bool closed);

In helpers.cpp:
    void clawToggleControls(const bool open, const bool closed) {

    }

    [Other code]

    void pneumaticControls(const struct pneumaticControlOptions& options) {
        clawToggleControls(
            buttonStatus(options.NA1),
            buttonStatus(options.NA2)
        );
    }
```
**Notice:** Because our example project doesn't use `pneumaticHelper2` or `pneumaticHelper3` they were removed from the code completely.

### Writing a simple program inside our pneumatic helper function
Since you've created the helper function, now you need to write code inside it. Look back at your function *definition*, it should currently look something like our example project:
```
void clawToggleControls(const bool open, const bool closed) {

}
```
>[!NOTE]
>Yours may have different names, that's okay, you can copy the project if it makes more sense that way, but the lesson can be adapted to a different/unique function.

We're now going to add code here, let's start on a simple idea: We want a pneumatic to open the claw when you click the `open` button and close it when we click the `close` button. For preface, these boolean[^3] inputs are buttons that we will define in the next section. For our example, let's start this by writing our `open` conditional, we will write
```
if (open) {
    clawToggle.extend();
    return;
}
```
This may seem like a jump, but this can be broken apart, similarly to the motors helper function.\
The `if (open)` is asking if the `open` boolean[^3] is set to true, in the example code's context, this will eventually mean "was the selected button pressed?"\
The `clawToggle.extend();` line is simply saying "the pneumatic should now extend."\
The `return;` tells the function that it is done doing what it must and can immediately leave.\
Now what about when it should close? Let's write something similar, under our new code block, we will write something like
```
if (close) {
    clawToggle.retract();
}
```
This is almost exactly the same, except now the code is asking about the `close` button and retracting the piston. Now the `return;` line in the "open" statement has meaning; without it, if someone pressed both buttons, our robot would instantly extend and retract the piston, wasting air; now the function ends early so that this doesn't happen.\
The final example code looks as follows:
```
void clawToggleControls(const bool open, const bool close) {
    if (open) {
    clawToggle.extend();
    return;
    }

    if (close) {
    clawToggle.retract();
    }
}
```
**Again, your code may look slightly different or have different names, that's okay. However, if your code isn't working as desired, follow the example's steps.**\
Now you've written a simple program inside your helper function! But to make it run, we have to define pneumatic controls.

### Defining pneumatic controls
To begin, navigate to the `helpers.hpp` file and "struct" block of code. It should look close to this:
```
struct pneumaticControlOptions {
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
The comments directly instruct you on what to do, for our clawToggle example function let's rename `NA1` and `NA2` to `clawOpen` and `clawClose` respectively (replace `NA1` and `NA2` with your own names).\
**Example:**
```
struct pneumaticControlOptions {
    /*
    Do NOT touch the assigned type   |           | change amount and  | do not change
                                        v           v names as needed    v given value
    */
    std::optional<pros::controller_digital_e_t> clawOpen = std::nullopt;
    std::optional<pros::controller_digital_e_t> clawClose = std::nullopt;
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
These will soon be our new controls for our claw helper function. To do this, move back to `helpers.cpp` and scroll down to the `pneumaticControls` function, you should see something like:
```
void pneumaticControls(const struct pneumaticControlOptions& options) {
    clawToggleControls(
        buttonStatus(options.NA1),
        buttonStatus(options.NA2)
    );

    [Other code here]
}
```
Change the names of the two parameters from `options.NA1` to `options.clawOpen` and `options.NA2` to `options.clawClose` (or whatever names you've chosen). Then, add a new parameter to the [buttonStatus function](#buttonstatus-function) by putting a comma after the first parameter, now type `buttonPressTypes::NEW_PRESS`. This is telling the buttonStatus function to look for a new press of the [button](#pros-controller-button-library), so if the [button](#pros-controller-button-library) is held it will only activate once.\
**Example:**
```
void pneumaticControls(const struct pneumaticControlOptions& options) {
    clawToggleControls(
        buttonStatus(options.clawOpen, buttonPressTypes::NEW_PRESS),
        buttonStatus(options.clawClose, buttonPressTypes::NEW_PRESS)
    );

    [Other code here]
}
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** You know our `clawToggleControls` function and how we declared a boolean named `open` and then called it? We're doing something very similar here. Structures (structs) have many related variables, so writing only the structure's name when calling it wouldn't be useful. To call the specific values of the struct, we call the struct by name (our struct name is `options`) and then put a period and the specific struct value we're calling. In our example's case, the 2 struct values we're calling for our claw helper function are the `clawOpen` button and `clawClose` button. Putting the notation together, we get `options.clawOpen` and `options.clawClose`.\
\
You've now told your code which values to use through more clarified naming conventions! Though, the controls haven't actually been defined yet. To do this, go your `main.cpp` file and scroll until you find the `pneumaticControls` function in main, it should look as follows:
```
pneumaticControls({
    //Controls options for pneumatics
    //remove entire line for no control of said motor
    .NA1 = std::nullopt,
    .NA2 = std::nullopt,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt
});
```
**Note:** You can remove .NA3 through .NA6 if you're not using them, you can also add more, but if you add more, make sure you also create them in the struct (Hint: The large `struct pneumaticControlOptions` code block in `helpers.hpp` is where you add/delete lines)\
\
For now, we will only change `.NA1` and `.NA2`. Start by changing their names to match the same ones you typed out earlier, for our example it would be:
```
pneumaticControls({
    //Controls options for pneumatics
    //remove entire line for no control of said motor
    .clawOpen = std::nullopt,
    .clawClose = std::nullopt,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt
});
```
Finally, we can assign controller [buttons](#pros-controller-button-library) to these! To start, assign your first one to some [button](#pros-controller-button-library). For our example, we will assign `.clawOpen` to `pros::E_CONTROLLER_DIGITAL_LEFT` which is the left-arrow button on the controller. Then for our example, `.clawClose` will be assigned to `pros::E_CONTROLLER_DIGITAL_RIGHT`, the controller right-arrow. Your final should look something like this:
```
pneumaticControls({
    //Controls options for pneumatics
    //remove entire line for no control of said motor
    .clawOpen = pros::E_CONTROLLER_DIGITAL_LEFT,
    .clawClose = pros::E_CONTROLLER_DIGITAL_RIGHT,
    .NA3 = std::nullopt,
    .NA4 = std::nullopt,
    .NA5 = std::nullopt,
    .NA6 = std::nullopt
});
```
Now download it and test it! Does pressing your first button open the claw? Does pressing the second [button](#pros-controller-button-library) close the claw? If so, you've successfully coded a pneumatic helper function and its controls!
>[!NOTE]
>If your open instead closes, flip your attached hoses on the pneumatic.

**Final code for our example:**
```
In helpers.hpp:
    struct pneumaticControlOptions {
        /*
        Do NOT touch the assigned type   |           | change amount and  | do not change
                                            v           v names as needed    v given value
        */
        std::optional<pros::controller_digital_e_t> clawOpen = std::nullopt;
        std::optional<pros::controller_digital_e_t> clawClose = std::nullopt;
    };

In helpers.cpp:
    void pneumaticControls(const struct pneumaticControlOptions& options) {
        clawToggleControls(
            buttonStatus(options.clawOpen, buttonPressTypes::NEW_PRESS),
            buttonStatus(options.clawClose, buttonPressTypes::NEW_PRESS)
        );

        [Other code here]
    }

In main.cpp:
    pneumaticControls({
        //Controls options for pneumatics
        //remove entire line for no control of said motor
        .clawOpen = pros::E_CONTROLLER_DIGITAL_LEFT,
        .clawClose = pros::E_CONTROLLER_DIGITAL_RIGHT
    });
```
[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file