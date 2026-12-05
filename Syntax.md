## Files
We write in code in files. Some examples of our files are `globals.hpp`, `globals.cpp`, `helpers.hpp`, and `helpers.cpp`. Notice the period, it separates the name (right side of the period) and the file type (left side of the period). While names are customizable, file types matter. When coding, we write in a variation of the C language, specifically C++. Because of this, we end our files in the C++ type (C plus plus is turned into the acronym cpp) hence the .cpp type at the end of some files. Now, other files are not for coding, these files are called headers because they function as the summary of our coding file. These files end in the .hpp file type to pair them to a .cpp file while still marking them as headers and not coding files. 

## Variables
Variables are names which store values, our later mentioned [data types](Data-types) are all different variable types which can be used in coding. While coding, coming across mentions of variables is not uncommon, keep in mind that it's synonomous with data type.

## Declarations 
Declarations are put in header files. They serve to announce to the code that data types with the given names exist, the computer then attempts to find them when they're called.\
**Examples:**
```cpp
extern bool isIntaking;	    // Creates a boolean  variable named isIntaking 
extern int motorCount;     // Creates an integer variable named motorCount 
extern double totalRobotMovement;     // Creates a double named totalRobotMovement 
```

## Definitions
Definitions are put in coding files. They serve to tell the computer what value the data type has. The computer will search for this when a data type is called.\
**Examples:**
```cpp
isIntaking = false;     // Defines the boolean isIntaking to be false
motorCount = 5;     // Defines the motorCount to be 5
totalRobotMovement = 158.23;     // Defines totalRobotMovement to be 158.23
``` 