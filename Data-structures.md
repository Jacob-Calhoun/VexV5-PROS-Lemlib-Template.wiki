## Arrays
Arrays are a data type which stores a list of another data type, its size is fixed. They can be declared in the header file by writing `extern array<[data type], [length of array]> [name];`, then defined using `[name] = {[value], [value], [value], etc.}` until your length matches your declared length.\
**Examples:**
```cpp
In helpers.hpp:
	extern std::array<int, 3> motorPositions;
	extern std::array<std::string, 10> autonomousNames;
In helpers.cpp:
	motorPositions = {     // Opens the definition for motorPositions
		0,     // Defines element 0
		-65,     // Defines element 1
		90     // Defines element 2
	}     // Closes the definition for motorPositions
	autonomousNames = {     // Opens the definition for autonomousNames
		"None",     // Defines element 0
		"N/A1",     // Defines element 1
		"N/A2",     // Defines element 2
		"N/A3",     // Defines element 3
		"N/A4",     // Defines element 4
		"N/A5",     // Defines element 5
		"N/A6",     // Defines element 6
		"N/A7",     // Defines element 7
		"N/A8",     // Defines element 8
		"N/A9",     // Defines element 9
	}     // Closes the definition for autonomousNames
```

## Vectors
Vectors are a data type which stores a list of another data type, its size is not fixed. They can be declared in the header file by writing `extern std::vector<[data type]> [name];`, then they can be defined using `[name] = {[value], [value], [value], etc.}` until your length matches your declared length.\
**Examples:**
```cpp
In helpers.hpp:
	extern std::vector<std::string> motorsRunning;
    extern std::vector<int> motorTemperatures;
In helpers.cpp:
    motorsRunning = {     // Opens the definition for motorsRunning
        "Intake",     // Defines element 0
        "Claw"     // Defines element 1
    }     // Closes the definition for motorsRunning
    motorTemperatures = {     // Opens the definition for motorTemperatures
        15,     // Defines element 0
        85,     // Defines element 1
        90,     // Defines element 2
        53,     // Defines element 3
        76,     // Defines element 4
        82     // Defines element 5
    }     // Closes the definition for motorTemperatures
```

## Structs
Structs are a data type which allow you to input multiple data types at once, effectively a 'package' of data. Unlike other data types, structs are defined within header files. To write the definition, we write `struct [name] = {[data type] [name] = [optional default], [data type] [name] = [optional default], etc.};`
**Examples:**
```cpp
In helpers.hpp:
    struct motorPIDValues = {     // Opens the definition for motorPIDValues
        double kP;     // Declares a double named kP
        double kI = 0;     // Defines a double named kI and assigns it a default value of 0
        double kD;     // Declares a double named kD
        double maxSpeed = 127.0;     // Defines a double named maxSpeed and assigns it a default value of 127.0
        double minSpeed = 0.0;     // Defines a double named minSpeed and assigns it a default value of 0.0
    };     // Closes the definition for motorPIDValues
    struct motorInformation = {     // Opens the definition for motorInformation
        int motorSpeed;     // Declares an int named motorSpeed
        double motorPosition = 0;     // Defines a double named motorPosition and assigns it a default value of 0
        int motorTemperature;     // Declares an integer name motorTemperature
        pros::motor_brake_mode_e = pros::E_MOTOR_BRAKE_HOLD;     // Defines a pros::motor_brake_mode_e and assigns a default value of pros::E_MOTOR_BRAKE_HOLD
    };     // Closes defintion for motorInformation
```

## Classes

## Enums