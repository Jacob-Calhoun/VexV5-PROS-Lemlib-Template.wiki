## Booleans 
Booleans are the simplest data type. They store `true` or `false`. They can be extremely useful for making code more readable and simplifying large operations. When using booleans, they can be declared in our header file by writing `extern bool [name];`, they can then be initiliazed in the coding file by writing `[name] = [true/false];`.\
**Examples:**
```cpp
In helpers.hpp: 
	extern bool isDriving;     // Declares a boolean named isDriving 
	extern bool liftMoving;     // Declares a boolean named liftMoving

In helpers.cpp: 
	isDriving = false;     // Initializes isDriving  as false 
	liftMoving = true;     // Initializes liftMoving as true 
```

## Integers 
Integers are a data type which stores an integer value. They are declared in our header file using `extern int [name];`, they can then be initiliazed in the coding file by writing `[name] = [integer];`.\
**Examples:**
```cpp
In helpers.hpp: 
	extern int motorCount;     // Declares an integer named motorCount 
	extern int timer;     // Declares an integer named timer 

In helpers.cpp: 
	motorCount = 4;     // Initializes motorCount's value as 4 
	timer = 0;     // Initializes timer's value as 0
```

## Doubles 
Doubles are a data type which stores a number, non-integer or integer. They are declared in our header file by writing `extern double [name];`, they can then be initiliazed in the coding file by writing `[name] = [number];`.\
**Examples:**
```cpp
In helpers.hpp: 
	extern double liftPosition;     // Declares a double named liftPosition 
	extern double distanceMoved;     // Declares a double named distanceMoved

In helpers.cpp:
	liftPosition = 165.3;     // Initializes liftPosition's value as 165.3
	distanceMoved = 0.0;     // Initializes distanceMoved's value as 0.0
```

## Chararacters
Characters are a data type which stores a single character. They are declared in the header file by writing `extern char [name];`, they can then be initiliazed in the coding file by writing `[name] = '[character]';`\
**Examples:**
```cpp
In helpers.hpp:
	extern char autonomousPath;     // Declares a char named autonomousPath
	extern char pneumaticPort;     // Declares a char named pneumaticPort

In helpers.cpp:
	autonomousPath = 'A';     // Initializes autonomousPath's value as A
	pneumaticPort = 'D';     // Initializes pneumaticPort's value as D
```

## Strings
Strings are a data type which stores a piece of text. They are declared in the header file by writing `extern std::string [name];`, they can then be initiliazed in the coding file by writing `[name] = "[text]";`\
**Examples:**
```cpp
In helpers.hpp:
	extern std::string robotName;     // Declares a string named robotName
	extern std::string gameName;     // Declares a string named gameName

In helpers.cpp:
	robotName = "Bob";     // Initializes robotName's value as Bob
	gameName = "Pushback";     // Initializes gameName's value as Pushback
```

## References
References are a data type which refers to another data type with its own name. References, though, are different from other data types in two main ways. References cannot be declared, only initialized and redefined. Furthermore, the definition is written in either the header or coding file depending on the use-case of the reference. Defining within either file is written as `[data type]& [name] = [variable of same data type];`\
**Examples:**
```cpp
In helpers.hpp:
	const double Pi = 3.14;     // Initializes a constant value named Pi as 3.14
	double& wheelConst = Pi;     // Initializes a reference named wheelConst which is equal to 3.14
	pros::Motor intake;     // Declares a motor named intake

In helpers.cpp:
	pros::Motor intake(-3, pros::v5::MotorGearset::green);     // Initializes the motor named intake
    pros::Motor& motor1 = intake;     // Initializes a reference named motor1 which references the motor named intake
```

## Pointers
Pointers are a data type which stores the address of another data type. Whenever they store no address, we point them to nothing by setting the pointer value to `nullptr`. Due to the adversity of pointers, there are a few ways which they can be first initialized. Sometimes they are initialized in header files, sometimes declared and later initialized in coding files, sometimes both occur within the coding file. Declarations are written as `[data type]* [name];` with the initialization being written as `[name] = &[variable of same data type]`.\
**Examples:**
```cpp
In helpers.hpp:
    extern int* motorCount;     // Declares a pointer to an integer named motorCount
    extern double* liftPosition;     // Declares a pointer to a double named liftPosition
    extern int* clawPortNumber;     // Declares a pointer to an int named clawPortNumber

In helpers.cpp:
    int motorCountValue = 4;    // Initializes an integer named motorCountValue with a value of 4
    double liftPositionValue = 165.3;     // Initializes a double named liftPositionValue with a value of 165.3
    motorCount = &motorCountValue;     // Initializes motorCount to point to motorCountValue
    liftPosition = &liftPositionValue;     // Initializes liftPosition to point to liftPositionValue
    clawPortNumber = nullptr;     // Initializes liftPosition to point to nullptr
```

## Constants
Constants are a data type which modify another data type. They tell the computer that this data type cannot be used to change its value. They can be especially useful when writing functions that shouldn't modify something, helping to ensure that no unintended bugs emerge. To make a data type a constant, simply write `const` before its declaration. If it doesn't have a declaration, then write `const` before its initialization.\
**Examples:**
```cpp
In helpers.hpp:
    extern const bool robotOn;     // Declares a constant boolean named robotOn
    extern const double pi;     // Declares a constant double named pi

In helpers.cpp:
    robotOn = true;     // Initializes robotOn as equal to true
    pi = 3.14159;     // Initializes pi as equal to 3.14159
```
## Optionals
Optionals are a data type which contain another data type. They tell the computer that the internal data type may or may not exist at any time. A nonexistent value is denoted as `std::nullopt`, else write a value. To use it, we write `std::optional<[data type]>` and the rest of the declaration notation stays the same. If you have no declaration, do it for your initialization.\
**Examples:**
```cpp
In helpers.hpp:
    extern std::optional<int> testingMotorSpeed;     // Declares an optional integer named testingMotorSpeed
    extern std::optional<double> testingMotorPosition;     // Declares an optional double named testingMotorPosition

In helpers.cpp:
    testingMotorSpeed = std::nullopt;     // Initializes testingMotorSpeed as nullopt
    testingMotorPosition = 0.0;     // Initializes testingMotorPosition as 0.0
```