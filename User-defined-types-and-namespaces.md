## Classes
Classes are blueprints for creating objects. They allow us to group related variables and functions together into a single structure. Each object created from a class has its own set of member variables and access to the member functions defined by that class. For instance, we commonly declare a motor using pros::Motor. The pros namespace contains the Motor class, which defines the properties and functionality available to motor objects. When a motor object is initialized, it is created as an instance of the Motor class. We can then use the class's provided functions and variables to interact with and control that motor. When creating classes, there are 3 important components to understand: public members, private members, and the class constructor. Public members (anything under the `public:` section) can be accessed directly from outside the class. Private members (anything under the `private:` section) can only be accessed directly from within the class or by its friends. This allows us to protect certain variables from being modified directly by outside code. Finally, the constructor initializes an object when it is created from the class. If values need to be provided when creating an object, they can be passed through the constructor's parameters. Constructors are written as `[name of class]([parameters]) {[constructor code]}`.\
**Examples:**
```cpp
In helpers.hpp:
    class Motor {     // Opens initialization of Motor class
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
    };     // Closes initialization of Motor class
```

## Objects
Objects are the things created from class blueprints.
```cpp
In globals.hpp:
    extern Motor intake;     // Declares a Motor object named intake
    
In globals.cpp:
    Motor intake(1, 0);     // Initialized a Motor object named intake

In main.cpp:
    intake.move(35);     // Tells intake object to move at speed of 35
    pros::delay(1000);
    if(intake.get_position() > 10) {     // Checks if intake motor is further than 10 degrees
        intake.brake();     // Brakes intake motor
    }
```

# Namespaces
Namespaces are useful for grouping related things together and organizing code. They allow us to place variables, functions, classes, and other identifiers inside a named scope. This helps prevent naming conflicts when multiple parts of a program use the same names.\
**Examples:**
```cpp

In helpers.hpp:
    namespace MotorControl {     // Opens definition of MotorControl namespace
        int motorSpeed = 100;     // Declares a variable inside the namespace
        void move() {     // Declares a function inside the namespace
            // Code would be here to make motor move
        }
        class Motor {     // Declares a class inside the namespace
            public:
                void brake() {
                    // Code would be here to make motor brake
                }
        };
    }     // Closes MotorControl namespace


In main.cpp:

    MotorControl::move();     // Calls move() inside MotorControl
    int speed = MotorControl::motorSpeed;     // Accesses motorSpeed inside MotorControl
    MotorControl::Motor intake;     // Creates a Motor object from the namespace
    intake.brake();     // Calls brake on the intake object
```