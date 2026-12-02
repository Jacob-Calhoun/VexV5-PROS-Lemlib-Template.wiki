#Syntax 

##Files 

We write in code in files. Some examples of our files are `globals.hpp`, `globals.cpp`, `helpers.hpp`, and `helpers.cpp`. Notice the period, it separates the name (right side of the period) and the file type (left side of the period). While names are customizable, file types matter. When coding, we write in a variation of the C language, specifically C++. Because of this, we end our files in the C++ type (C plus plus is turned into the acronym cpp) hence the .cpp type at the end of some files. Now, other files are not for coding, these files are called headers because they function as the summary of our coding file. These files end in the .hpp file type to pair them to a .cpp file while still marking them as headers and not coding files. 

 

##Declarations 

Declarations are what we put in our header files. They serve to announce to the code that data types with given names exist. Some examples are as follows: 

`` 

extern bool isIntaking;	// Creates a boolean  variable named isIntaking 

extern int motorCount;	// Creates an integer variable named motorCount 

extern double totalRobotMovement;	// Creates a double named totalRobotMovement 

`` 

Notice the `extern` line, it tells the computer that this data will be defined somewhere else (our cpp file), but for now the computer knows it exists. This is an extremely important line, if you don't put it before these declarations, the computer will not look for your later definition (causing an error). However, not  all data types are declared in the header file. Some things, like structs and classes, are defined within the header file. Some examples are as follows: 

`` 

struct  motorPositions =  {     // Creates a struct named motorPositions 

	double motor1;     // Adds a double-type element named motor1 

	double motor2;     // Adds a double-type element named motor2 

	double motor3 = 0;     // Adds a double-type element named motor3 

	double motor4 = 90;     // Adds a double-type element named motor4 

} 

enum class buttons = {     // Creates a class named buttons 

	DIGITAL_BUTTON_A,	     // Creates a member named DIGITAL_BUTTON_A 

	DIGITAL_BUTTON_B,	     // Creates a member named DIGITAL_BUTTON_B 

	DIGITAL_BUTTON_X,	     // Creates a member named DIGITAL_BUTTON_X 

	DIGITAL_BUTTON_Y     // Creates a member named DIGITAL_BUTTON_Y 

} 

`` 