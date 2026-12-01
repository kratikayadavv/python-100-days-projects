**Day 19: Turtle Racing Game 🐢**

A small Python game built with the turtle module. Bet on a turtle, then watch six of them race across the screen.

**How to Play**
Run the program.
In the popup, type the color of the turtle you think will win.
Watch the race.
Check the terminal to see whether you won or lost.

Colors: red, orange, yellow, green, blue, purple

Type the color in lowercase, exactly as shown, or a correct guess won't count.

**How to Run**

You need Python 3 with Tkinter (included in most Windows installs).

**bash**
python turtle_game.py
**How It Works**
Six turtles are created and lined up on the left side of a 500 x 400 window.
The race starts once you enter a bet.
Each turtle moves forward by random distances.
The first turtle detected past the finish point (x > 230) wins.
**Concepts Practiced**
Creating multiple objects from the same class
Lists and for / while loops
User input with textinput()
Random numbers with the random module
