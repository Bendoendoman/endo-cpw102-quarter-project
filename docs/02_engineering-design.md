# Engineering Design Document


## Overview

[Provide a system-level explanation of:

- major components of your application and how they interact.
- data flow at a high level

A friend should be able to read this section and, at a glance, understand how the application works. ]

UI elements that are interactable and friendly to look at. Should prompt the user to move on to the next step. Should be able to handle user input and display the correct output depending on the user input.
Should have buttons to:
Create a new person
View a pre-existing person and/or edit them
if you edit a person the edits should be made to the separate text file
Should be exitable easily and quickly.

## System Diagrams

[This document must include one or more of the following:

- block diagram of your proposed functions and modules, including external libraries
- flowchart of logic for critical flows
- mockups of any program-driven user interfaces, if applicable]

## Technical Details
(I included an image of my block diagram in the repo)

### Inputs

[What information will you take from the user? How will you take it (terminal, UI, file, ext)? What data types will you need to store user-entered information? ]
Name
Birthday
Gift Ideas

#### Handling bad inputs

[How will your app handle bad user inputs?] 
It will have a simple interface and text input, there will be no room for error. I will run a try catch on the text input though, and if it somehow gets an unhandled input i will prompt the user to retry and rerun the input code again

### Logic

[At a high level, describe the logic you will need to apply. What Python tools will you use to capture that logic? For loops, while loops, exceptions?] 
I will use a class file to constantly run ui widgets that act as a user interface. I will employ if then statements for connecting widgets to functions in the code. 
### Functions

[How will you break your flow of logic up into functions? Write some psuedo code for your `main()` function to show how your app will coordinate its duties.]

``` python
def main():
    """
    function calls go below here
    """
    create_ui = ui_class_file

    pass

main()
```

### Libraries

[How can you leverage external libraries to:

- take advantage of functionality already written and tested by others?
- improve the performance, user experience, or features in your application?

All apps should leverage libraries. ]
I will use QWidgets and probably Tkinter

### Output

[What exactly will you output to the user? Options could be:

- printing a report to the terminal at the end of a program
- repeatedly giving users updates on an iterative process
- creating a file based on user-entered data

If applicable, show an example output below:]

```
I will output a ui element that displays the people who you already have created. You can click on any of them to view and edit them, or you can create a new file for a new person.

```