# Autonomous programs
In this section, you'll learn about the auton selector and making autonomous programs.\
**Note: It is highly recommended that you first code a full and working driver control system for your robot before moving to autonomous.**

## Defining autonomous sensors
For a robot to do an autonomous program, you'll need the following 3 sensors:
1. An IMU
2. A horizontal tracking wheel (wheel parallel to drivetrain wheels)
3. A vertical tracking wheel (wheel perpendicular to drivetrain wheels)
To start, your IMU should be placed flat and protected for best results. Then your tracking wheels must be placed firmly against the ground but able to smoothly roll with your robot (this is usually done through the use of rubber bands). Once these have been set up properly by your builder, we can define them. Move into the `globals.cpp` file and find the code that looks like this:
```
//Sensors
	pros::Imu imu(1);

//Tracking Wheels
	pros::Rotation verticalEncoder(1);
	lemlib::TrackingWheel verticalTrackingWheel(&verticalEncoder, lemlib::Omniwheel::NEW_2, 0);

	pros::Rotation horizontalEncoder(1);
	lemlib::TrackingWheel horizontalTrackingWheel(&horizontalEncoder, lemlib::Omniwheel::NEW_2, 0);
```
These are your 3 main sensors. We need to change those number 1's to the corresponding ports. Then for the following line where it says\
`lemlib::Omniwheel::NEW_2`\
please refer to [the libraries section](#tracking-wheels-library) and ask your builder which is the correct one.\
**Note: If you're unsure, try NEW_2.**\
Finally, the `0` is the signed distance of how far away the wheel is (in inches) from the center of your robot on the opposite axis.\
**Examples:**
```
lemlib::TrackingWheel verticalTrackingWheel(&verticalEncoder, lemlib::Omniwheel::NEW_2, -5);    // Vertical tracking wheel 5 inches to the left
lemlib::TrackingWheel verticalTrackingWheel(&verticalEncoder, lemlib::Omniwheel::NEW_2, 3);    // Vertical tracking wheel 3 inches to the right
lemlib::TrackingWheel horizontalTrackingWheel(&horizontalEncoder, lemlib::Omniwheel::NEW_2, 2);   // Horizontal tracking wheel 2 inches forward
lemlib::TrackingWheel horizontalTrackingWheel(&horizontalEncoder, lemlib::Omniwheel::NEW_2, -7);   // Horizontal tracking wheel 7 inches back
```
Once you've done this, you've successfully declared your sensors!

## Defining an autonomous program
So now you've got a working driver control system, or at least an idea on how to make one. Now we need an autonomous for skills and the 15 second auton in teamwork! Let's start by coding a simple program to help us calibrate our robot. First, go to the `autons.hpp` folder, there should be something that looks similar to this:
```
//Auton functions
    void autonRoute1();
    void autonRoute2();
    void autonRoute3();
```
This is where we will be declaring any autonomous functions we make. Let's change the name of `autonRoute1` to something more fitting, like `calibrationAuton`. Our end result should be this:
```
//Auton functions
    void calibrationAuton();
    void autonRoute2();
    void autonRoute3();
```
Now we need to add code to it! Go to `autons.cpp` and find the original function:
```
//Route 1
    void autonRoute1() {

    }
```
Now rename it to match our other. Your final should look like this:
```
//Route 1
    void calibrationAuton() {

    }
```
Though, it's still missing from the autonomous selector! Let's add it there, go to `autonSelector.cpp` and look for the block of code that looks similar to this:
```
std::array<std::string, 10> autons = {
    //Stays none
    "None",
    //Set to name of corresponding function
    "autonRoute1",
    "autonRoute2",
    "autonRoute3",
    "N/A 4",
    "N/A 5",
    "N/A 6",
    "N/A 7",
    "N/A 8",
    "N/A 9"
};

void (*autonFunctions[])() = {
    //Stays nullptr
    nullptr,
    //Set to name of corresponding function
    autonRoute1,
    autonRoute2,
    autonRoute3,
    nullptr,
    nullptr,
    nullptr,
    nullptr,
    nullptr,
    nullptr
};
```
We are going to change the display name from "autonRoute1" to "Calibration auton", we will then change the function call name from `autonRoute1` to `calibrationAuton` so that it matches our newly defined function. Now our code should look as follows:
```
std::array<std::string, 10> autons = {
    //Stays none
    "None",
    //Set to name of corresponding function
    "Calibration auton",
    "autonRoute2",
    "autonRoute3",
    "N/A 4",
    "N/A 5",
    "N/A 6",
    "N/A 7",
    "N/A 8",
    "N/A 9"
};

void (*autonFunctions[])() = {
    //Stays nullptr
    nullptr,
    //Set to name of corresponding function
    calibrationAuton,
    autonRoute2,
    autonRoute3,
    nullptr,
    nullptr,
    nullptr,
    nullptr,
    nullptr,
    nullptr
};
```
You've now defined an autonomous program! Now let's add some simple code to the function.

## Simple auton program
We've define an autonomous program, but it currently does nothing. Let's first use it to test our tracking wheels. Go to `autons.cpp` and find your newly defined function, we're going to add some code. First, we'll set the position to be (0, 0) and facing a heading of 0 degrees, we'll do this using the [chassis.setPose function](#chassissetpose-function). Then we can tell the robot to move to (0, 15), we'll use the [chassis.moveToPoint function](#chassismovetopoint-function) for this. Our current code should look as follows:
```
//Route 1
    void calibrationAuton() {
        chassis.setPose(0, 0, 0);
        chassis.moveToPoint(0, 15, 5000);
    }
```
Let's now [download](#downloading-code) this and run the code. When we run the code, a menu should appear and prompt us to select an autonomous. Use the up/down arrows on the controller to get the ">" arrow pointing at our new calibration autonomous, then click A to select it. The robot should begin moving forwards and stop near the value (0, 15)! If it instead keeps going forwards and reports a negative y-value, try flipping your vertical tracking wheel port to a negative number. If the issue persists, ensure you've follow the directions properly.

## Calibration autonomous program
While this is a good start, this isn't a square yet. We're then going to point to a heading of 90 using the [chassis.turnToHeading function](#chassisturntoheading-function), then moving to (15, 15) within 5 seconds. For (0, 15), we'll combine the heading and point using the [chassis.moveToPose function](#chassismovetopose-function) and tell it to move to (0, 15) with a theta value of -180. Now we have code that looks as follows:
```
//Route 1
    void calibrationAuton() {
        chassis.setPose(0, 0, 0);
        chassis.moveToPoint(0, 15, 5000);
        chassis.turnToHeading(90, 3000);
        chassis.moveToPoint(15, 15, 5000);
        chassis.moveToPose(0, 15, -180, 5000);
    }
```
We will then finish it with three more lines, facing (0, 0), returning to (0, 0), and spinning it to face a theta of 0 degrees once more. Turning the robot to a heading can be done using the [chassis.turnToHeading function](#chassisturntoheading-function) and we already know how to move the robot. Our final will look like this:
```
//Route 1
    void calibrationAuton() {
        chassis.setPose(0, 0, 0);
        chassis.moveToPoint(0, 15, 5000);
        chassis.turnToHeading(90, 3000);
        chassis.moveToPoint(15, 15, 5000);
        chassis.moveToPose(0, 15, -180, 5000);
        chassis.turnToHeading(-270, 3000);
        chassis.moveToPoint(0, 0, 5000);
        chassis.turnToHeading(0, 5000);
    }
```
Now download and test this, hopefully it runs roughly in a square. If not, ensure that you followed the steps properly. If it did work, you've coded a calibration program!

## Calibrating PID values
Now we have a calibrating program, but what are we calibrating? Put simply, we're calibrating the values for how the robot moves. These values are called the PID values because those are the 3 we work with. Their full names are proportional, integral, and derivative, but that won't be discussed here (it's in [the extras area](#extra-stuff)). For our basics, we won't even modify I.\
\
Think of our P and D values as parts of a rubber band. Our P value is how far we are from where we want the robot to be, think of it as how much you stretch the rubber band out. Then our D value stops the P value from growing too large, think of it as being how unelastic the rubber band is, pulling back on D to make it 0. We need to balance these values so that P and D don't undershoot or overshoot our robot's desired position.\
\
Navigate to `globals.cpp` and find the block that looks as follows:
```
// lateral PID controller
lemlib::ControllerSettings LateralController(
    7, // proportional gain (kP)
    0, // integral gain (kI)
    15, // derivative gain (kD)
    0, // anti windup
    0, // small error range, in inches
    0, // small error range timeout, in milliseconds
    0, // large error range, in inches
    0, // large error range timeout, in milliseconds
    0 // maximum acceleration (slew)
);
```
This is where we'll be changing values, right now we'll be specifically changing the proportional gain and derivative gain lines. Now run your autonomous program again and wait for it to move forwards, then try to look at the screen quickly, is the y value above or below 15?\
If it's above 15:\
-Turn up your kD value slightly\
If it's below 15:\
-Turn up your kP value slightly\
Repeat this process until it gets incredibly close to (0, 15).\
\
Now we need to tune our turning, find the block that looks as follows:
```
// angular PID controller
lemlib::ControllerSettings AngularController(
    2, // proportional gain (kP)
    0, // integral gain (kI)
    10, // derivative gain (kD)
    0, // anti windup
    0, // small error range, in degrees
    0, // small error range timeout, in milliseconds
    0, // large error range, in degrees
    0, // large error range timeout, in milliseconds
    0 // maximum acceleration (slew)
);
```
Now run the code and watch it turn at each point, is it turning too far or not far enough?\
If it's too far:\
-Turn up your kD value slightly\
If it's not far enough:\
-Turn up your kP value slightly\
Repeat until it aligns with the right angle almost perfectly.

## Autonomous clarifications and examples
When configuring an autonomous, remember that unless you set position with the proper offset and heading, everything you do will be relative to the robot's starting position. This isn't ideal when coding larger autonomous projects, so please attempt to figure out the actual coordinates you'll be starting at based off your own determined orientation.\
\
**Examples:**
```
void rightHalf() {
    chassis.setPose(0, -25, 0); // Sets starting position
    chassis.moveToPoint(10, 15, 2000);  // Tells the robot to move forward/right within 2 seconds
    chassis.turnToHeading(75, 1500);  // Tells the robot to turn and face 75 degrees within 1.5 seconds
    intake.move(127);   // Tells the robot to start spinning the intake motor at full speed
    chassis.moveToPoint(15, 20, 2000);   // Tells the robot to move further up/left within 2 seconds
                                         // For our example, imagine this is it picking up a piece
    intake.brake(); // Tells the intake motor to stop spinning
}
```
[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file