# Setup
Clone the source code and build an executable with `go build`. Then use `./lang programFile` (replacing the exe name and program name with whatever you're using).

# Language Features
## Variables
Integers:
```
// Assign a constant
num = 2

// Evaluate an expression and assign
x = num 3 * 2 +
```
Strings:
```
// Assign a constant
stringVar = "Put a string here"
```
## Input/Output
Printing values is similar to variable assignment:
```
print "This is a string"
// Outputs This is a string
print 2 3 +
// Outputs 5
y = 18
print y 2 /
// Outputs 9
```
An integer can be read from the command line:
```
input z
// Terminal shows "z="
// User types a number and presses enter
print z 2 *
// z acts like any other integer
```
The current scope can be printed entirely for debugging or checking lots of variables at once. This also shows the current line number (zero-indexed, doesn't count whitespace) as well as whether the scope is from a function or not (and therefore the global scope).
```
testForDump = 99
dump
// Outputs Scope @pc=1: {ints:map[testForDump:99] strings:map[]} func?false
```
## Conditionals
If statements:
```
if 1 1 + 2 ==
    print "Maths works"
endif

if 3 3 * 10 ==
    print "Inconcievable!"
else
    print "Phew"
endif
// Outputs:
// Maths works
// Phew
```
## Looping
While loops work like most languages; this example counts down from 5:
```
i = 5
while i 0 >
    print "Counting..."
    print i
    i = i 1 -
endwhile
print "Done!"
print i
```
## Functions
Functions can take integer arguments and return integers or nothing.
```
void foo ( )
    print "Doing stuff"
endfunc

int double ( int n )
    result = n 2 *
    return result
endfunc

foo ( )
answer = double ( 5 )
print answer
// Outputs:
// Doing stuff
// 10
```