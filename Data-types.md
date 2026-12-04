## Booleans 
Booleans are the simplest data type. They store `true` or `false`. They can be extremely useful for making code more readable and simplifying large operations. When using booleans, they can be declared in our header file by writing `extern bool [name];`, they can then be defined in the coding file by writing `[name] = [true/false];`.\
**Examples:**
```
In helpers.hpp: 
	extern bool isDriving;     // Declares a boolean named isDriving 
	extern bool liftMoving     // Declares a boolean named liftMoving 
In helpers.cpp: 
	isDriving = false;     // Defines isDriving  as false 
	liftMoving = true;     // Defines liftMoving as true 
```

## Integers 
Integers are a data type which stores an integer value. They are declared in our header file using `extern int [name];`, they can then be defined in the coding file by writing `[name] = [integer];`.\
**Examples:**
```
In helpers.hpp: 
	extern int motorCount;     // Declares an integer named motorCount 
	extern int timer;     // Declares an integer named timer 
In helpers.cpp: 
	motorCount = 4;     // Defines motorCount's value as 4 
	timer = 0;     // Defines timer's value as 0
```

## Doubles 
Doubles are a data type which stores a number, non-integer or integer. They are declared in our header file by writing `extern double [name];`, they can then be defined in the coding file by writing `[name] = [number];`.\
**Examples:**
```
In helpers.hpp: 
	extern double liftPosition;     // Declares a double named liftPosition 
	extern double distanceMoved;     // Declares a double named distanceMoved
In helpers.cpp:
	liftPosition = 165.3;     // Defines liftPosition's value as 165.3
	distanceMoved = 0.0;     // Defines distanceMoved's value as 0.0
```

## Chararacters
Characters are a data type which stores a single character. They are declared in the header file by writing `extern char [name];`, they can then be defined in the coding file by writing `[name] = '[character]';`\
**Examples:**
```
In helpers.hpp:
	extern char autonomousPath;     // Declares a char named autonomousPath
	extern char pneumaticPort;     // Declares a char named pneumaticPort
In helpers.cpp:
	autonomousPath = 'A';     // Defines autonomousPath's value as A
	pneumaticPort = 'D';     // Defines pneumaticPort's value as D
```

## Strings
Strings are a data type which stores a piece of text. They are declared in the header file by writing `extern std::string [name];`, they can then be defined in the coding file by writing `[name] = "[text]";`\
**Examples:**
```
In helpers.hpp:
	extern std::string robotName;     // Declares a string named robotName
	extern std::string gameName;     // Declares a string named gameName
In helpers.cpp:
	robotName = "Bob";     // Defines robotName's value as Bob
	gameName = "Pushback";     // Defines gameName's value as Pushback
```

## References
References are a data type which stores the address of another data type. References, though, are different from other data types in two main ways. References cannot be declared, only defined. Furthermore, the definition is written in either the header or coding file depending on the use-case of the reference. Defining within either file is written as `[data type]& [name] = [variable of same data type];`\
**Examples:**
```
In helpers.hpp:
	const double Pi = 3.14;     // Defines a constant value named Pi as 3.14
	double& wheelConst = Pi;     // Defines a reference named wheelConst which is equal to 3.14
	pros::Motor intake;     // Declares a motor named intake
In helpers.cpp:
	pros::Motor intake(-3, pros::v5::MotorGearset::green);     // Defines the motor named intake
	pros::Motor& motor1 = intake;     // Defines a reference named motor1 which references the motor named intake
```

## Pointers

## Constants