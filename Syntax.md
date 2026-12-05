## Files
We write in code in files. Some examples of our files are `globals.hpp`, `globals.cpp`, `helpers.hpp`, and `helpers.cpp`. Notice the period, it separates the name (left side of the period) and the file type (right side of the period). While names are customizable, file types matter. When coding, we write in a variation of the C language, specifically C++. Because of this, we end our files in the C++ type (C plus plus is turned into the acronym cpp) hence the .cpp type at the end of some files. Now, other files are not for coding, these files are called headers because they function as the summary of our coding file. These files end in the .hpp file type to pair them to a .cpp file while still marking them as headers and not coding files. 

## Variables
Variables are named storage locations that store values. Each variable has a [data type](Data-types), which determines what kind of value it can store. While coding, you'll frequently encounter variables. Keep in mind that the variable is the name used to access the stored value.

## Declarations 
Declarations are put in header files. They serve to announce to the code that data types with the given names exist, the computer then attempts to find them when they're called.\
**Examples:**
```cpp
extern bool isIntaking;	    // Declares a boolean  variable named isIntaking 
extern int motorCount;     // Declares an integer variable named motorCount 
extern double totalRobotMovement;     // Declares a double named totalRobotMovement 
```

## Initializations
Initializations are normally put in coding files. They serve to tell the computer what value the data type will start with. The computer will then use this value until it's reassigned.\
**Examples:**
```cpp
bool isIntaking = false;     // Initializes the boolean isIntaking to be false
int motorCount = 5;     // Initializes the motorCount to be 5
double totalRobotMovement = 158.23;     // Initializes totalRobotMovement to be 158.23
```

## Definitions
Definitions come after the initialization. They allow the variable's value to change multiple times. Writing them is simply `[name] = [new value];`.\
**Examples:**
```cpp
isIntaking = true;
motorCount = 2;
totalRobotMovement = 243.56;
```

## Namespaces
Namespaces are a way to create more organized code and prevent naming conflicts. They're declared by writing `namespace [name] {[declarations]}` and then initialized by writing `namespace [name] {[initializations]}`. This allows you to then access the internal parts by writing `[namespace name]::[thing you want to call]`.\
**Examples:**
```cpp
In helpers.hpp:
    namespace Robot {     // Opens declaration of Robot namespace
        extern int motorCount;     // Declares an integer named motorCount in the Robot namespace
        extern double robotPosition;     // Declares a double named robotPosition in the Robot namespace
        extern std::string robotName;     // Declares a string named robotName in the Robot namespace
        bool isTooManyMotors();     // Declares a function named isTooManyMotors in the Robot namespace
    }     // Closes declaration of Robot namespace

In helpers.cpp:
    namespace Robot {     // Opens initialization of Robot namespace
        int motorCount = 0;     // Initializes motorCount as equal to 0
        double robotPosition = 0;     // Initializes robotPosition as equal to 0
        std::string robotName = "Unknown";     // Initializes robotName as equal to "Unknown"

        bool isTooManyMotors() {     // Opens definition of isTooManyMotors function
            return motorCount > 5;     // Returns a value of true if more than 5 motors, false if not
        }     // Closes initialization of isTooManyMotors function
    }     // Closes definition of Robot namespace

In main.cpp:
    Robot::motorCount = 3;     // Defines motorCount to be 3
    if (Robot::isTooManyMotors()) {     // Checks if there are too many motors
        Robot::robotName = "Bob";     // If too many, robotName is defined as "Bob"
    } else {
        Robot::robotName = "Michael";     // If not too many, robotName is defined as "Michael"
    }
```