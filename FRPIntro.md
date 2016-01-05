# FRP Introduction

Programming to handle *timing* is a complicated and stressful task for programmers.
This is because the programs handling *timing* are hard to be written as simple input-process-output pattern.
If a program is written as simple input-process-output pattern, it can be easily tested by giving input of test-case and checking processed output.
But the programs handling *timing* implemented by *call-backs* or *pollings* have IO codes scattered in whole program, so that it is hard to test such programs by giving certain input.
Untestable programs are hotbeds of bugs and hard to be maintain. This is why programming to handle *timing* is a hard task.

*Functional Programming (FP)* is one way to write programs as input-process-output pattern.
But it is hard to handle *timing* with only FP abstraction.
So *Functional Reactive Programming (FRP)* is originally invented by Conal Elliott in 1997 to handle *timing* easily with FP abstraction.

## FRP Concepts

FRP's essential invention is the fact that to handle *timing* can be regarded as to handle *time-varying value*.
Followings are examples of to handle *timing*.

* handling event of mouse click
* handling sensor's value continuously

Thus, these are regarded as:

* handling time-varying value such that:
    * True (when mouse is clicked at that moment)
    * Flase (when mouse is not clicked at that moment)
* handling time-varying value such that sensor's value at that moment

### Composing time-varying value

It is possible to generate new time-varying value by composing other time-varying values.
For example, you can make a time-varying value such that:
    * sensor's value at that moment (when mouse is clicked at that moment)
    * constant value 0 (when mouse is not clicked at that moment)

### Referring past value of time-varying value

It is possible to refer past value of time-varying value.
For example, you can make a time-varying value such that number of times mouse is clicked so far.

### Associating time-varying value to IO

To work program with time-varying values, primitive (non-composed) time-varying values must be associated to IO code to get value of that time.

For example, the above True/False time-varying value of mouse click must be associated to *Input* code of handling event of mouse click.

And assume that you want to display the above time-varying value such that number of times mouse is clicked,
this must be associated to *Output* code to print integer on display.

## FRP Benefits

The above FRP concepts may sound roundabout and there is no need to use layer of time-varying value between program's IO code and other logic code.

But by putting the layer, program's logic code can be separated complicated IO code and written as input-process-output code which can be tested.
