# The git commands you'll use
You'll use a few git commands, these commands may seem somewhat confusing so they'll be covered in this section.

## Sending and getting code from github
This section will detail how to send code to github and how to pull it from github and work on it.

### git add .
The `git add .` command tells git that you want to add all of your changes to a list, this is used before submitting changes to a commit[^2].

### git commit -m
The `git commit -m` command tells git that you're committing your changes with an attached message, this is done after the [git add . command](#git-add-.). To write the message, use quotations after the `-m` and write your save message.\
**Examples:**
```
git commit -m "This is my first save"
git commit -m "Work in progress"
git commit -m "Fixed the lift bug"
```

### git push
The `git push` command tells git to send the new commit to github, this step comes after the [git commit command](#git-commit--m).

### git pull
The `git pull` command downloads changes from your remote repository and integrates them into your current branch. This is useful when another team member has uploaded changes that you need on your computer.

[^1]: Theta values are the direction which the robot faces, it can be both positive or negative. 0/360 directly forward, 180/-180 are directly backward, and so forth.
[^2]: Commits are git savestates of your code, they're meant to be pushed to github in order to allow you to work on multiple devices or have a saved copy of your code if needed.
[^3]: Booleans are a type of data which is either set to true or false.
[^4]: A statement that goes in .hpp files, it tells the compiler that an object exists and is defined within another file