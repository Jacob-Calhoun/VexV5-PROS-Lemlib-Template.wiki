## Booleans 
Booleans are the simplest data type. They store `true` or `false`. They can be extremely useful for making code more readable and simplifying large operations. When using booleans, we will declare them in our header file by writing `extern bool [name];`, we can then define the boolean by writing `[name] = [true/false];`. 
```
In helpers.hpp: 
	extern bool isDriving;     // Declares a boolean named isDriving 
	extern bool liftMoving     // Declares a boolean named liftMoving 
In helpers.cpp: 
	isDriving = false;     // Defines isDriving  as false 
	liftMoving = true;     // Defines liftMoving as true 
```

## Integers 
Integers are a data type which stores an integer value. We declare them in our header file using `extern int [name];`, we can then define the integer by writing `[name] = [integer];`. 
```
In helpers.hpp: 
	extern int motorCount;     // Declares an integer named motorCount 
	extern int timer;     // Declares an integer named timer 
In helpers.cpp: 
	motorCount = 4;     // Defines motorCount's value as 4 
	timer = 0;     // Defines timer's value as 0
```

## Doubles 
Doubles are a data type which stores a number, non-integer or integer. We declare them in our header file by writing `extern double [name];`, we can then define the double by writing `[name] = [number];`. 
```
In helpers.hpp: 
	extern double liftPosition;     // Declares a double named liftPosition 
	extern double distanceMoved;     // Declares a double named distanceMoved
```

## Arrays
Arrays are a data type which stores a list of another data type, the size is fixed.

## Vectors
Vectors are a data type which stores a list of another data type, its size is not fixed.

## Structs

## Classes

## Objects