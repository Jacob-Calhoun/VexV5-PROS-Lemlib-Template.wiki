# Downloading code
To download code, first grab a download cord and plug it into your brain (or a paired controller) and your computer, ensure that the brain/controller are turned on for this. When downloading code, we can use the terminal, if you don't have a terminal open, go to "Terminal" and click "New terminal", now type `pros mu`, if you got no errors, your code is downloaded onto the brain! Now that the code is downloaded, it should default to slot 1, on the brain navigate to "programs" and click the program in the first slot, then click "run". Your brain should show you a long list of "None","N/A 1", "N/A 2", etc—this will eventually be your autonomous selector—click A on your controller to continue into driver control.
>[!IMPORTANT]
>Currently, there can be issues where clangd says things are wrong and highlights them red, it CAN be incorrect. If you are unsure about clangd's error message, type `pros build` into your terminal and see if you get an error. If not, your code is fine.

>[!TIP]
>To install code to other slots, write `pros mu --slot n` where n is an integer number 1 through 8.

**For those coming from the drivetrain section:** Use the joysticks. The left joystick should move the drivetrain forward/backward while the right joystick should turn the drivetrain left/right. If this is correct and works, move to the next section. If your drivetrain appears to be doing something wrong, check your ports and return to the drivetrain section.