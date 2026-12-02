# The pros commands you'll use
When doing things with pros, you should rarely use more than `pros mu`, but here are a few other useful commands that may have been briefly covered.

## pros make
The `pros make` command is a simple command which tells pros to compile your project without actually attempting to download it, as mentioned in an earlier tip, this can be useful to see if you have any real errors while writing code.

## pros upload
The `pros upload` command is a simple command which tells pros to download your compiled project, requiring you to run `pros make` to download anything new with the `pros upload` command. Though, as mentioned in a tip, writing `--slot n` (where n is an integer: 1<=n<=8) after your command will download it to the specified slot rather than the default.

[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file