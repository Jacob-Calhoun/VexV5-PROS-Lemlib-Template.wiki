## Booleans 
Booleans are the simplest data type. They store `true` or `false`. They can be extremely useful for making code more readable and simplifying large operations. When using booleans, we will declare them in our header file by writing `extern bool [name];`, we can then define the boolean by writing `[name] = [true/false];`.\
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
Integers are a data type which stores an integer value. We declare them in our header file using `extern int [name];`, we can then define the integer by writing `[name] = [integer];`.\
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
Doubles are a data type which stores a number, non-integer or integer. We declare them in our header file by writing `extern double [name];`, we can then define the double by writing `[name] = [number];`.\
**Examples:**
```
In helpers.hpp: 
	extern double liftPosition;     // Declares a double named liftPosition 
	extern double distanceMoved;     // Declares a double named distanceMoved
In helpers.cpp:
	liftPosition = 165.3;     // Defines liftPosition's value as 165.3
	distanceMoved = 0.0;     // Defines distanceMoved's value as 0.0
```

## Strings
Strings are a data type which stores a piece of text. We can declare them in the header file by writing `extern std::string [name];`, we can then define the string by writing `[name] = "[text]";`\
**Examples:**
```
In helpers.hpp:
	extern std::string robotName;     // Declares a string named robotName
	extern std::string gameName;     // Declares a string named gameName
In helpers.cpp:
	robotName = "Bob";     // Defines robotName's value as Bob
	gameName = "Pushback";     // Defines gameName's value as Pushback
```

## Arrays
Arrays are a data type which stores a list of another data type, its size is fixed. We can declare them in the header file by writing `extern array<[data type], [length of array]> [name];`, then define it using `[name] = {[value], [value], [value], etc.}` until your length matches your defined length.\
**Examples:**
```
In helpers.hpp:
	extern std::array<int, 3> motorPositions;
	extern std::array<std::string, 10> autonomousNames;
In helpers.cpp:
	motorPositions = {
		0,
		-65,
		90
	}
	autonomousNames = {
		"None",
		"N/A1",
		"N/A2",
		"N/A3",
		"N/A4",
		"N/A5",
		"N/A6",
		"N/A7",
		"N/A8",
		"N/A9",
	}
```

## Vectors
Vectors are a data type which stores a list of another data type, its size is not fixed. We can declare them in the header file by writing `extern std::vector<[data type]> [name];`, then we define it using `[name] = {}
**Examples:**
```
In helpers.hpp:
	extern std::vector<>
```

## Structs
**Examples:**
```

```

## Classes

## Objects