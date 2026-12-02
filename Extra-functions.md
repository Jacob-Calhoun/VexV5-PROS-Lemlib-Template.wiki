# Functions you can use
This section will talk about extra functions at your disposal within the template and how to use them.

## Drivetrain speed modifier function
Has your team or driver ever needed to be fast but then slow down for moments to get accurate placement? Maybe even vice versa and you only want to be fast at certain times? Built into your drivetrain is a speed modifier function!
**Note: This feature is for holding a button, currently it doesn't support a toggle system.**\
Navigate to `main.cpp` and scroll down until you find the lines that look like this:
```
int leftY = drivetrainSpeedModifier() * master.get_analog(pros::E_CONTROLLER_ANALOG_LEFT_Y);
int rightX = drivetrainSpeedModifier() * master.get_analog(pros::E_CONTROLLER_ANALOG_RIGHT_X);
```
pick a [button](#pros-controller-button-library) for holding to slow down, for our example, let's pick Y. Inside the empty parentheses we will write our [button](#pros-controller-button-library). So in our case it is `pros::E_CONTROLLER_DIGITAL_Y`. Afterwards, it should look something like this:
```
int leftY = drivetrainSpeedModifier(pros::E_CONTROLLER_DIGITAL_Y) * master.get_analog(pros::E_CONTROLLER_ANALOG_LEFT_Y);
int rightX = drivetrainSpeedModifier(pros::E_CONTROLLER_DIGITAL_Y) * master.get_analog(pros::E_CONTROLLER_ANALOG_RIGHT_X);
```
Now navigate to `helpers.cpp` and near the top should be something like\
`float drivetrainSpeedConstant = 0.85;`\
This is the second value of the drive speed, it should be between 0 and 1 at all times. Set it to whatever value you like. Now download the code using [the download section](#downloading-code) and test it.

## motorVelocity function
The motorVelocity function is a function which takes `motor.move();` values in the -127 to 127 domain and restructures them into the -100 to 100 domain, effectively making your entered value a percentage rather than a standalone number. It has one restriction, it only takes integer values, but you normally shouldn't need decimal percentage values. To use it, rather than writing `motor.move(127);` you would write `motor.move(motorVelocity(100));`. While it does seem annoying, it can come in handy for autonomous and other functions. Unlike some other functions, if this function is written, you **have** to provide a parameter.\
**Note: Because this function is meant to return a value, you should normally only call it inside the .move**

[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file