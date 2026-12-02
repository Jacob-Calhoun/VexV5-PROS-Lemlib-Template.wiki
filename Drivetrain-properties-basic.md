# Drivetrain properties
This section will talk about drivetrains and what you can do with them for driver control.

## Define your drivetrain
When opening your project, you should see files in the "src" and "include" folder dropdowns, these files will be where you do all your coding. Starting the project, we have to navigate to the proper files. Within the "include" dropdown, click on the `globals.hpp` file and look around.
>[!TIP]
>All of the .hpp files will be under the "include" dropdown, all of the .cpp files will be under the "src" dropdown.

Near the top of this file, you should see a line like\
`extern pros::MotorGroup drivetrainLeft;`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** These are motor group declarations[^4]. A declaration[^4] is what goes in your .hpp files, it tells your code that this group of motors exist and are named drivetrainLeft, but it will not be defined in this file.\
\
Now navigate to the `globals.cpp` file, in there you should find\
```
pros::MotorGroup drivetrainLeft({1,1}, pros::v5::MotorGearset::green);
pros::MotorGroup drivetrainRight({1,1}, pros::v5::MotorGearset::green);
```
We are going to change these `{1,1}` sections to match your actual drivetrain. Take the port numbers that your left drivetrain is plugged into and replace the 1's with those numbers. Now, repeat this for your right side motors. If you have a 6-motor drivetrain, add another comma and the third port number.\
**Examples:**\
**1. 4-motor drivetrain motor ports**
```
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({2,3}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({4,9}, pros::v5::MotorGearset::green);
```
\
**2. 6-motor drivetrain motor ports**
```
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({2,3,5}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({4,9,11}, pros::v5::MotorGearset::green);
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Explanation:** This is where we can define our drivetrain. The `{2,3}`/`{2,3,5}` are the lists of ports for the motors in the drivetrain. The `pros::v5::MotorGearset::green` part is telling the computer what gear cartridge you're using for your drivetrain.\
\
We're not done, though! Motors on opposite sides of your drivetrain need to spin in the same direction (both spinning forwards should move your drivetrain forward), if your motors on the left are oriented the same and motors on the right are oriented the same, they would be `{1,2}`/`{1,2,3}` and `{-3,-4}`/`{-4,-5,-6}` respectively. A negative number for a port number means inverted, forward becomes backward and vice versa. When we test it in a moment, if the drivetrain drives incorrectly, that's okay! Just change the negative/positive ports until it begins working, you should be able to figure out which should be negative and positive by talking to your builder and experimenting. Some examples are the following:\
**1. 4-motor drivetrain with motors facing opposite ways**
```
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({4,-8}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({12,-9}, pros::v5::MotorGearset::green);
```
\
**2. 4-motor drivetrain with motors facing the same way**
```
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({-3,-2}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({5,17}, pros::v5::MotorGearset::green);
```
\
**3. 6-motor drivetrain with motors facing the same way**
```
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({-4,-8,-3}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({12,9,18}, pros::v5::MotorGearset::green);
```
\
**Note:** There are more examples which may end up with these configurations, these are not the only way that these happen.

[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file