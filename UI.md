Having never done any Java UI projects, it is tricky to understand how it all works. Here I will try and write down what I understand is going on, which I hope will help me work it out further and make the program actually do the same thing that the included, completed .jar file does.

What the program looks like:
* There are four panels, the main display, the card reader, the printer, and the book scanner.
* The card reader, printer, and book scanner all stay the same but they can be enabled or disabled (all UI elements greyed out).
* The main display has several different states: swipe card, scanning, restricted, and confirm loan, depending on what stage of the borrowing process we are up to. These states derive from ABorrowPanel.

How it works:
* Each panel has a listener member variable, which can execute methods when UI elements are interacted with.
* Somehow these listeners have to pass info back to the main display so that it can change state as appropriate (how????)
* Main.java is actually a listener itself, it's the listener for the main display panel