Welcome to the VexV5-PROS-Lemlib-Template wiki!

<!--
Okay so right now we need the following things:
1. Reformat downloading code in terminal
2. Reformat the 4 instruction pages under basic
3. Reformat the 6 pages under advanced (instruction, syntax, and data types)
4. Add to PID explanation
5. Add installation instructions for each system type
-->

# Table of Contents
- Installation instructions
    - [Installation steps for Windows](Windows-installation-instructions)
        - [Installing VSCode](Windows-installation-instructions#installing-vscode)
        - [Installing git](Windows-installation-instructions#installing-git)
        - [Installing template for your own repo](Windows-installation-instructions#installing-the-template-for-your-own-repo)
            - [Method 1: Installing the zip folder](Windows-installation-instructions#method-1-installing-the-zip-folder-and-making-your-own-repo)
            - [Method 2: Cloning the repo and changing origin](Windows-installation-instructions#method-2-cloning-the-repo-and-changing-the-origin-to-your-repo)
        - [Installing required and desired extensions](Windows-installation-instructions#installing-requireddesired-extensions)
            - [Required extensions](Windows-installation-instructions#required)
            - [Desired extensions](Windows-installation-instructions#desired)
        - [Installing pros CLI and Toolchain](Windows-installation-instructions#installing-the-required-pros-cli--toolchain)
- Things to know
    - [Libraries you'll use](Libraries-you'll-use)
        - [Motor brake modes library](Libraries-you'll-use#motor-brake-modes-library)
        - [Pros controller button library](Libraries-you'll-use#pros-controller-button-library)
        - [Button press types library](Libraries-you'll-use#button-press-types-library)
        - [Tracking wheels library](Libraries-you'll-use#tracking-wheels-library)
    - [Functions you'll use](Functions-you'll-use)
        - [motor.move function](Functions-you'll-use#motormove-function)
        - [motorGroup.move function](Functions-you'll-use#motorgroupmove-function)
        - [motor.set_brake_mode function](Functions-you'll-use#motorset_brake_mode-function)
        - [motorGroup.set_brake_mode function](Functions-you'll-use#motorgroupset_brake_mode-function)
        - [motor.brake function](Functions-you'll-use#motorbrake-function)
        - [motorGroup.brake function](Functions-you'll-use#motorgroupbrake-function)
        - [buttonStatus function](Functions-you'll-use#buttonstatus-function)
        - [chassis.setPose function](Functions-you'll-use#chassissetpose-function)
        - [chassis.moveToPoint function](Functions-you'll-use#chassismovetopoint-function)
        - [chassis.moveToPose function](Functions-you'll-use#chassismovetopose-function)
        - [chassis.turnToHeading function](Functions-you'll-use#chassisturntoheading-function)
        - [pros::delay function](Functions-you'll-use#prosdelay-function)
- Downloading code
    - [Terminal download instructions](Downloading-code-in-terminal)
- Template instructions
    - Basic documentaion
        - Basic template instructions
    - Advanced documentation
        - Programming fundamentals
            - [Basic syntax](Syntax)
            - [Data type explanations](Data-types)
                - [Booleans](Data-types#booleans)
                - [Integers](Data-types#integers)
                - [Doubles](Data-types#doubles)
                - [Characters](Data-types#chararacters)
                - [Strings](Data-types#strings)
                - [References](Data-types#references)
                - [Pointers](Data-types#pointers)
                - [Constants](Data-types#constants)
                - [Optionals](Data-types#optionals)
            - [Data structure explanations](Data-structures)
                - [Arrays](Data-structures#arrays)
                - [Vectors](Data-structures#vectors)
                - [Structs](Data-structures#structs)
                - [Classes](Data-structures#classes)
                - [Enums](Data-structures#enums)
            - [Operators and accessors explanations](Operators-and-accessors)
                - [Assignment operator](Operators-and-accessors#assignment-operator-)
                - [Equality operator](Operators-and-accessors#equality-operator-)
                - [Addition operator](Operators-and-accessors#addition-operator-)
                - [Increment operator](Operators-and-accessors#increment-operator-)
                - [Subtraction operator](Operators-and-accessors#subtraction-operator--)
                - [Decrement operator](Operators-and-accessors#decrement-operator---)
                - [Multiplication operator](Operators-and-accessors#multiplication-operator-)
                - [Division operator](Operators-and-accessors#division-operator-)
                - [Not operator](Operators-and-accessors#not-operator-)
                - [And operator](Operators-and-accessors#and-operator-)
                - [Or operator](Operators-and-accessors#or-operator-)
                - [Address of operator](Operators-and-accessors#address-of-operator-)
                - [Dereference operator](Operators-and-accessors#dereference-operator-)
                - [Member access operator](Operators-and-accessors#member-access-operator-)
                - [Member access through pointer operator](Operators-and-accessors#member-access-through-pointer-operator--)
                - [Scope resolution operator](Operators-and-accessors#scope-resolution-operator-)
                - [Indexing operator](Operators-and-accessors#indexing-operator-)
            - [Functions explanations](Functions)