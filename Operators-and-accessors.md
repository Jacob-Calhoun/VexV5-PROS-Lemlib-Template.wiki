## Assignment operator (=)
The assignment operator is used on variables to assign/reassign their values. It cannot be used on constant variables.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern bool motorMoving;     // Declares a boolean named motorMoving
    const double goodMotorTemperature = 50;     // Initializes a constant double named goodMotorTemperature as 50 
    extern double motorTemperature;     // Declares a double named motorTemperature

In helpers.cpp:
    int motorSpeed = 0;     // Initializes motorSpeed as equal to 0
    bool motorMoving = false;     // Initializes motorMoving as equal to false
    double motorTemperature = 30;     // Initialized motorTemperature as equal to 30

In main.cpp:
    motorSpeed = 50;     // Reassigns motorSpeed to 50
    motorMoving = true;     // Reassigns motorMoving to true
    if (motorTemperature > goodMotorTemperature) {
        goodMotorTemperature = motorTemperature;     // Gives an error because constant cannot be changed
    }
```
## Addition assignment operator (+=)
The addition assignment operator is a useful shorthand for adding a value to a variable. Rather than writing `var = var + value` we can simply write `var += value`.
```cpp
In helpers.hpp:
    extern int timer;     // Declares an integer named timer

In helpers.cpp:
    int timer = 0;     // Initializes timer as 0
    timer += 15;      // Adds 15 to timer, making it 15
    timer += 50;     // Adds 50 to timer, making it 65
```

## Subtraction assignment operator (-=)
The subtraction assignment operator is a useful shorthand for subtracting a value from a variable. Rather than writing `var = var - value` we can simply write `var -= value`.
```cpp
In helpers.hpp:
    extern int countdown;     // Declares an integer named countdown

In helpers.cpp:
    int countdown = 60;     // Initializes countdown as 60
    countdown -= 13;      // Subtracts 13 from countdown, making it 47
    countdown -= 25;     // Subtracts 25 from countdown, making it 22
```

## Equality operator (==)
The equality operator is used to make a comparison between two expressions, asking if they are equal. If the compared expressions are equal, it returns true, else it returns false. Equality operators can be stacked using and/or operators. They are mostly used within conditional statements.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern bool motorRightSpeed;     // Declares a boolean named motorRightSpeed

In helpers.cpp:
    int motorSpeed = 75;     // Initializes motorSpeed as 75
    bool motorRightSpeed = false;     // Initializes motorRightSpeed as false
    if (motorSpeed == 75) {     // Compares motorSpeed to 75, returns true in this case
        motorRightSpeed = true;     // Sets motorRightSpeed to true
    }

    motorSpeed = 50;     // Sets motorSpeed to be 50

    if (motorSpeed == 75) {     // Compares motorSpeed to 75, returns false in this case
        motorRightSpeed = true;
    } else {     // Runs if the conditional statement returns as false
        motorRightSpeed = false;     // Sets motorRightSpeed to false
    }
```

## Inequality operator (!=)
The inequality operator is used to make a comparison between two expressions, asking if they are not equal. If the compared expressions are not equal, it returns true, else it returns false. Inequality operators can be stacked using and/or operators. They are mostly used within conditional statements.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern bool motorRightSpeed;     // Declares a boolean named motorRightSpeed

In helpers.cpp:
    int motorSpeed = 75;     // Initializes motorSpeed as 75
    bool motorRightSpeed = true;     // Initializes motorRightSpeed as true
    if (motorSpeed != 75) {     // Compares motorSpeed to 75, returns false in this case
        motorRightSpeed = false;
    }

    motorSpeed = 50;     // Sets motorSpeed to be 50

    if (motorSpeed != 75) {     // Compares motorSpeed to 75, returns true in this case
        motorRightSpeed = false;     // Sets motorRightSpeed to false
    } else {     // Runs if the conditional statement returns as false
        motorRightSpeed = true;
    }
```

## Greater than operator (>)
The greater than operator is used to make a comparison between two expressions, asking if the left side is greater than the right. If the left is greater, it returns true, else it returns false. The greater than operator can only be used for numerical data types. The operator can be stacked using and/or operators.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern bool motorTooFast;     // Declares a boolean named motorTooFast
    extern bool motorRightSpeed;     // Declares a boolean named motorRightSpeed

In helpers.cpp:
    int motorSpeed = 75;     // Initializes motorSpeed as 75
    bool motorTooFast = false;     // Initializes motorTooFast as false
    bool motorRightSpeed = true;     // Initializes motorRightSpeed as true
    if (motorSpeed > 75) {     // Compares motorSpeed to 75, returns false in this case
        motorTooFast = true;
    }

    motorSpeed = 90;     // Sets motorSpeed to be 90

    if (motorSpeed > 75) {     // Compares motorSpeed to 75, returns true in this case
        motorTooFast = true;     // Sets motorTooFast to true
    } else {     // Runs if the conditional statement returns as false
        motorTooFast = false;
    }
```

## Greater than equal to operator (>=)
The greater than or equal to operator is used to make a comparison between two expressions, asking if the left side is greater than or equal to the right. If the left side is greater than or equal to the right, it returns true, else it returns false. The operator can be combined with and/or operators to compare multiple expressions.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern bool motorTooFast;     // Declares a boolean named motorTooFast

In helpers.cpp:
    int motorSpeed = 75;     // Initializes motorSpeed as 75
    bool motorTooFast = false;     // Initializes motorTooFast as false

    if (motorSpeed >= 75) {     // Compares motorSpeed to 75, returns true in this case
        motorTooFast = true;     // Sets motorTooFast to true
    }

    motorSpeed = 50;     // Sets motorSpeed to be 50

    if (motorSpeed >= 75) {     // Compares motorSpeed to 75, returns false in this case
        motorTooFast = true;
    } else {
        motorTooFast = false;     // Sets motorTooFast to false
    }
```

## Less than operator (<)
The less than to operator is used to make a comparison between two expressions, asking if the left side is smaller than or equal to the right. If the left side is smaller than or equal to the right, it returns true, else it returns false. The operator can be combined with and/or operators to compare multiple expressions.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern bool motorTooSlow;     // Declares a boolean named motorTooSlow

In helpers.cpp:
    int motorSpeed = 50;     // Initializes motorSpeed as 50
    bool motorTooSlow = false;     // Initializes motorTooSlow as false

    if (motorSpeed < 75) {     // Compares motorSpeed to 75, returns true in this case
        motorTooSlow = true;     // Sets motorTooSlow to true
    }

    motorSpeed = 90;     // Sets motorSpeed to be 90

    if (motorSpeed < 75) {     // Compares motorSpeed to 75, returns false in this case
        motorTooSlow = true;
    } else {
        motorTooSlow = false;     // Sets motorTooSlow to false
    }
```

## Less than equal to operator (<=)
The less than or equal to operator is used to make a comparison between two expressions, asking if the left side is smaller than or equal to the right. If the left side is smaller than or equal to the right, it returns true, else it returns false. The operator can be combined with and/or operators to compare multiple expressions.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern bool motorTooSlow;     // Declares a boolean named motorTooSlow

In helpers.cpp:
    int motorSpeed = 75;     // Initializes motorSpeed as 75
    bool motorTooSlow = false;     // Initializes motorTooSlow as false

    if (motorSpeed <= 75) {     // Compares motorSpeed to 75, returns true in this case
        motorTooSlow = true;     // Sets motorTooSlow to true
    }

    motorSpeed = 90;     // Sets motorSpeed to be 90

    if (motorSpeed <= 75) {     // Compares motorSpeed to 75, returns false in this case
        motorTooSlow = true;
    } else {
        motorTooSlow = false;     // Sets motorTooSlow to false
    }
```

## Addition operator (+)
The addition operator is used to add two expressions together. It returns the sum of the two expressions. It can be used with numerical data types and can be combined with other arithmetic operators.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern int motorAcceleration;     // Declares an integer named motorAcceleration
    extern int totalSpeed;     // Declares an integer named totalSpeed

In helpers.cpp:
    int motorSpeed = 50;     // Initializes motorSpeed as 50
    int motorAcceleration = 25;     // Initializes motorAcceleration as 25

    int totalSpeed = motorSpeed + motorAcceleration;     // Initializes totalSpeed by adding both values, resulting in 75

    motorSpeed = motorSpeed + 10;     // Increases motorSpeed by 10, resulting in 60
```

## Increment operator (++)
The increment operator is used to increase a variable's value by 1. It can be placed before or after a variable. When placed before a variable (prefix), the variable is incremented before its value is used. When placed after a variable (postfix), its original value is used before it is incremented. It can also be standalone to increment the value by 1.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern int newSpeed;     // Declares an integer named newSpeed

In helpers.cpp:
    int motorSpeed = 50;     // Initializes motorSpeed as 50
    int newSpeed = motorSpeed;     // Initializes newSpeed as motorSpeed

    newSpeed = motorSpeed++;     // Sets newSpeed to motorSpeed, then adds 1 to motorSpeed
    // newSpeed is equal to 50, motorSpeed is equal to 51

    newSpeed = ++motorSpeed;     // Adds 1 to motorSpeed, then sets newSpeed to motorSpeed
    // newSpeed is equal to 52, motorSpeed is equal to 52

    motorSpeed++;     // Adds 1 to motorSpeed, making it 53
```

## Subtraction operator (-)
The subtraction operator is used to subtract one expression from another. It returns the difference between the left expression and the right expression. It can be used with numerical data types and can be combined with other arithmetic operators.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern int speedReduction;     // Declares an integer named speedReduction

In helpers.cpp:
    int motorSpeed = 75;     // Initializes motorSpeed as 75
    int speedReduction = 25;     // Initializes speedReduction as 25

    int totalSpeed = motorSpeed - speedReduction;     // Initializes totalSpeed by subtracting both values, resulting in 50

    motorSpeed = motorSpeed - 10;     // Decreases motorSpeed by 10, resulting in 65
```

## Decrement operator (--)
The decrement operator is used to decrease a variable's value by 1. It can be placed before or after a variable. When placed before a variable (prefix), the variable is decremented before its value is used. When placed after a variable (postfix), its original value is used before it is decremented. It can also be standalone to decrement the value by 1.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;     // Declares an integer named motorSpeed
    extern int newSpeed;     // Declares an integer named newSpeed

In helpers.cpp:
    int motorSpeed = 50;     // Initializes motorSpeed as 50
    int newSpeed = motorSpeed;     // Initializes newSpeed as motorSpeed

    newSpeed = motorSpeed--;     // Sets newSpeed to motorSpeed, then subtracts 1 from motorSpeed
    // newSpeed is equal to 50, motorSpeed is equal to 49

    newSpeed = --motorSpeed;     // Subtracts 1 from motorSpeed, then sets newSpeed to motorSpeed
    // newSpeed is equal to 48, motorSpeed is equal to 48

    motorSpeed--;     // Subtracts 1 from motorSpeed, making it 47
```

## Multiplication operator (*)
The multiplication operator is used to multiply two expressions together. It returns the product of the two expressions. It can be used with numerical data types and can be combined with other arithmetic operators.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;          // Declares an integer named motorSpeed
    extern int speedMultiplier;     // Declares an integer named speedMultiplier

In helpers.cpp:
    int motorSpeed = 10;            // Initializes motorSpeed as 10
    int speedMultiplier = 3;        // Initializes speedMultiplier as 3

    int totalSpeed = motorSpeed * speedMultiplier; // Multiplies both values, resulting in 30

    motorSpeed = motorSpeed * 2;    // Multiplies motorSpeed by 2, resulting in 20
```

## Division operator (/)
The division operator is used to divide the left expression by the right expression. It returns the quotient of the two expressions. It can be used with numerical data types and can be combined with other arithmetic operators. Division can come in two methods: integer division and division. If both values of the division operation are integers, the division will be rounded down rather than including the decimal. To avoid this issue, you can run `static_cast<double>` on one of the variables, if it's a constant then simply add `.0` to the end.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;          // Declares an integer named motorSpeed
    extern int speedDivider;        // Declares an integer named speedDivider

In helpers.cpp:
    int motorSpeed = 100;           // Initializes motorSpeed as 100
    int speedDivider = 4;           // Initializes speedDivider as 4

    int totalSpeed = motorSpeed / speedDivider;     // Divides both values, resulting in 25
    speedDivider = 3;
    int totalSpeed = motorSpeed / speedDivider;     // Divides both values as integers, resulting in 33
    int totalSpeed = static_cast<double>(motorSpeed) / speedDivider;     // Divides both values with static cast double, resulting in 33.33...

    motorSpeed = motorSpeed / 2;    // Divides motorSpeed by 2, resulting in 50
    motorSpeed = 100;
    motorSpeed = motorSpeed / 40;     // Divides motorSpeed by 40, resulting in 2
    motorSpeed = 100;
    motorSpeed = motorSpeed / 40.0;     // Divides motorSpeed by 40.0, resulting in 2.5
```

## Not operator (!)
The not operator is used to reverse a boolean expression. If the expression is true, it returns false. If the expression is false, it returns true. It is commonly used within conditional statements to check if something is not true, but can also be used to invert a boolean data type.\
**Examples:**
```cpp
In helpers.hpp:
    extern bool motorMoving;     // Declares a bool named motorMoving

In helpers.cpp:
    bool motorMoving = false;    // Initializes motorMoving as false

    if (!motorMoving) {          // Returns true because motorMoving is false
        motorMoving = true;     // Sets motorMoving to true
    }

    motorMoving = !motorMoving;     // Flips motorMoving value
```

## And operator (&&)
The and operator is used to combine two or more boolean expressions. It returns true only if all expressions are true. If even one expression is false, it returns false. It is commonly used within conditional statements to require multiple conditions to be met.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;          // Declares an integer named motorSpeed
    extern bool motorMoving;         // Declares a boolean named motorMoving

In helpers.cpp:
    int motorSpeed = 75;             // Initializes motorSpeed as 75
    bool motorMoving = true;         // Initializes motorMoving as true

    if (motorSpeed > 50 && motorMoving) { // Returns true because both conditions are true
        motorSpeed = 100;
    }

    if (motorSpeed > 50 && !motorMoving) { // Returns false because motorMoving is true
        motorSpeed = 0;
    }
```

## Or operator (||)
The or operator is used to combine two or more boolean expressions. It returns true if at least one expression is true. It only returns false if all expressions are false. It is commonly used within conditional statements when any one of multiple conditions can be met.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motorSpeed;          // Declares an int named motorSpeed
    extern bool motorMoving;         // Declares a bool named motorMoving

In helpers.cpp:
    int motorSpeed = 25;             // Initializes motorSpeed as 25
    bool motorMoving = false;        // Initializes motorMoving as false

    if (motorSpeed > 50 || motorMoving) {     // Returns false because both conditions are false
        motorSpeed = 100;
    }

    if (motorSpeed > 50 || !motorMoving) {     // Returns true because !motorMoving is true
        motorSpeed = 75;
    }
```

## Address of operator (&)
The address of operator is used to receive the memory address of a data type or function. They are primarily used in pointer initializations/redefinitions. To call it, simply put an ampersand (&) before the data type.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motor1Speed;     // Declares an int named motor1Speed
    extern int motor2Speed;     // Declares an int named motor2Speed
    extern int motor3Speed;     // Declares an int named motor3Speed
    extern int* desiredMotorSpeed;     // Declares an int pointer named desiredMotorSpeed

In helpers.cpp:
    int motor1Speed = 20;     // Initializes motor1Speed as 20
    int motor2Speed = 50;     // Initializes motor2Speed as 50
    int motor3Speed = 0;     // Initializes motor3Speed as 0
    int* desiredMotorSpeed = &motor1Speed;     // Initializes desiredMotorSpeed with motor1Speed's address
```

## Dereference operator (*)
The dereference operator is used to retrieve the value at a memory location. They are normally used when working with pointers. To call it, simply put an asterisk (*) before the pointer.\
**Examples:**
```cpp
In helpers.hpp:
    extern int motor1Speed;     // Declares an int named motor1Speed
    extern int motor2Speed;     // Declares an int named motor2Speed
    extern int motor3Speed;     // Declares an int named motor3Speed
    extern int* desiredMotorSpeed;     // Declares an int pointer named desiredMotorSpeed

In helpers.cpp:
    int motor1Speed = 20;     // Initializes motor1Speed as 20
    int motor2Speed = 50;     // Initializes motor2Speed as 50
    int motor3Speed = 0;     // Initializes motor3Speed as 0
    int* desiredMotorSpeed = &motor1Speed;     // Initializes desiredMotorSpeed with motor1Speed's address
    if (*desiredMotorSpeed == 30) {     // Asks if the value at desiredMotorSpeed's address is equal to 30
        *desiredMotorSpeed = 10;     // Reassigns the value at desiredMotorSpeed's address to 10
    }
```

## Member access operator (.)
The member access operator is used to access variables and functions belonging to an object, class instance, or structure. Using it follows the format of `[member or struct name].[variable name]` or `[member or struct name].[function name](function parameters)`.\
**Examples:**
```cpp
In globals.hpp:
    class Motor {
        public:     // Tells the computer that these things can be called from outside the class
            int portNumber;     // Declares an integer named portNumber
            double motorPosition;     // Declares a double named motorPosition
            double motorSpeed = 0;     // Initializes a double named motorSpeed

            void move(int velocity) {
                // Code would be here to make motor move
            }
            void brake() {
                // Code would be here to make motor brake
            }
            double get_position() {
                return motorPosition;     // Returns motor's position using motorPosition variable
            }

            Motor(int motorPortNumber, double motorStartPosition) {     // Opens definition of constructor
                portNumber = motorPortNumber;     // Assigns given port number to portNumber
                motorPosition = motorStartPosition;     // Assigns starting position to motorPosition
            }     // Closes definition of constructor
        
        private:     // Tells the computer that these things cannot be called from outside the class
            int maxSpeed = 100;     // Initializes a private integer named maxSpeed
            int minSpeed = 0;     // Initializes a private integer named minSpeed
    };

    extern Motor intake;     // Declares a motor named intake
In globals.cpp:
    Motor intake(4, 0);     // Initializes intake

In helpers.cpp:
    intake.move(100);     // Dot operator calls the move function inside the Motor object
```
## Member access through pointer operator (->)
The member access through pointer operator serves mainly with pointer variables. It it shorthand for dereferencing members/objects and calling internal parts of them.\
**Examples:**
```cpp
In globals.hpp:
    class Motor {
        public:     // Tells the computer that these things can be called from outside the class
            int portNumber;     // Declares an integer named portNumber
            double motorPosition;     // Declares a double named motorPosition
            double motorSpeed = 0;     // Initialized a double named motorSpeed

            void move(int velocity) {
                // Code would be here to make motor move
            }
            void brake() {
                // Code would be here to make motor brake
            }
            double get_position() {
                return motorPosition;     // Returns motor's position using motorPosition variable
            }

            Motor(int motorPortNumber, double motorStartPosition) {     // Opens definition of constructor
                portNumber = motorPortNumber;     // Assigns given port number to portNumber
                motorPosition = motorStartPosition;     // Assigns starting position to motorPosition
            }     // Closes definition of constructor
        
        private:     // Tells the computer that these things cannot be called from outside the class
            int maxSpeed = 100;     // Initializes a private integer named maxSpeed
            int minSpeed = 0;     // Initialized a private integer named minSpeed
    };

    extern Motor intake;     // Declares a motor named intake
    extern Motor* desiredMotor;     // Declares a pointer named desiredMotor
In globals.cpp:
    Motor intake(4, 0);     // Initializes intake
    Motor* desiredMotor = &intake;

In helpers.cpp:
    desiredMotor->move(100);     // Arrow operator dereferences desiredMotor and calls the move function
    desiredMotor->get_position();     // Arrow operator dereferences desiredMotor and calls the get_position function
```

## Scope resolution operator (::)
The scope resolution operator is used to specify the scope in which a variable, function, or other declaration belongs. It is commonly used to access members of namespaces. It can be called by writing `[namespace]::[name of accessed thing]`.\
**Examples:**
```cpp
In helpers.hpp:
    namespace MotorControl {     // Opens namespace of MotorControl
        int motorSpeed = 100;     // Initializes an int named motorSpeed

        void move() {
            // Motor movement code
        }
    }     // Closes namespace of MotorControl

In helpers.cpp:
    MotorControl::move();     // Scope resolution looks inside MotorControl for a move function
    int speed = MotorControl::motorSpeed;     // Scope resolution looks inside MotorControl for a motorSpeed variable
```

## Indexing operator ([])
The indexing operator is used to access or modify individual elements within an array or other indexable data structures. It uses an index inside square brackets ([]) to specify which element we want to access.\
**Examples:**
```cpp
In helpers.hpp:
    int motorSpeeds[3] = {20, 50, 100};     // Initializes an int array named motorSpeeds
    extern int firstMotorSpeed;     // Declares an integer named firstMotorSpeed
    extern int secondMotorSpeed;     // Declares an integer named secondMotorSpeed

In helpers.cpp:
    int firstMotorSpeed = motorSpeeds[0];   // Returns 20
    int secondMotorSpeed = motorSpeeds[1];  // Returns 50
    motorSpeeds[2] = 75;    // Changes the third element to 75
```
