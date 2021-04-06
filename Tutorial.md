# Tutorial
Grok is a relatively simple language. The commands are based off of the Vim editor; though they are not one-to-one matches, the goal is that those who know Vim can easily pick up on the commands in Grok.

## Movement
A Grok program is laid out in the wordbox, which extends infinitely in all directions. The instruction pointer, or IP, moves through the wordbox, executing any instructions it encounters. The IP starts at coordinates (0,0), in the top-left of the program, and starts off moving to the right. The IP's direction can be changed, and if it goes off the edge of the wordbox, it wraps around to the other side.

The movement commands are `h j k l`. These correspond to `left, down, up,` and `right,` respectively. When the IP executes one of these commands, it will start moving in that direction, continuing until its direction is changed again.

## The Document and the Register
Grok is stack-based, so most commands do something to the stack, either writing to it or reading from it. The stack is usually referred to as the Document. Grok also has several commands for manipulating the register, which can be used to store a single value for later use or to store a value that you want constant access to.

As a general rule, the capitalized form of a command indicates register manipulation. For example, `x` discards the top value on the Document, whereas `X` discards the value in the register.

