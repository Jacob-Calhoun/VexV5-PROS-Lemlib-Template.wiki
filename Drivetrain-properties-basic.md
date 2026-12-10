# Define your drivetrain
When opening your project, you should see files in the "src" and "include" folder dropdowns, these files will be where you do all your coding. Starting the project, we have to navigate to the proper files. Within the "include" dropdown, click on the `globals.hpp` file and look around.
>[!TIP]
>All of the .hpp files will be under the "include" dropdown, all of the .cpp files will be under the "src" dropdown.

Near the top of this file, you should see a line like\
`extern pros::MotorGroup drivetrainLeft;`\
\
Now navigate to the `globals.cpp` file, in there you should find\
```cpp
pros::MotorGroup drivetrainLeft({1,1}, pros::v5::MotorGearset::green);
pros::MotorGroup drivetrainRight({1,1}, pros::v5::MotorGearset::green);
```
We are going to change these `{1,1}` sections to match your actual drivetrain. Take the port numbers that your left drivetrain is plugged into and replace the 1's with those numbers. Now, repeat this for your right side motors. If you have a 6-motor drivetrain, add another comma and the third port number.\
**Examples:**\
**1. 4-motor drivetrain motor ports**
```cpp
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({2,3}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({4,9}, pros::v5::MotorGearset::green);
```
\
**2. 6-motor drivetrain motor ports**
```cpp
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({2,3,5}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({4,9,11}, pros::v5::MotorGearset::green);
```
Though, this won't drive properly. Currently, all your motors have a direction set to forwards in regards to their orientation. This means that when telling motors on your drivetrain to spin forward, they may spin in opposite directions. This issue is solved by making specific ports negative, negative ports flip a motor's direction. By changing which ports are negative based on their orientation, the drivetrain should eventually tell every motor on your drivetrain to move in the same direction when going forwards.
**1. 4-motor drivetrain**
```cpp
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({4,-8}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({12,-9}, pros::v5::MotorGearset::green);
```
\
**2. 4-motor drivetrain**
```cpp
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({-3,-2}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({5,17}, pros::v5::MotorGearset::green);
```
\
**3. 6-motor drivetrain**
```cpp
In globals.cpp file:
    pros::MotorGroup drivetrainLeft({-4,-8,-3}, pros::v5::MotorGearset::green);
    pros::MotorGroup drivetrainRight({12,9,18}, pros::v5::MotorGearset::green);
```
\
**Note:** There are many more scenarios which can occur.
