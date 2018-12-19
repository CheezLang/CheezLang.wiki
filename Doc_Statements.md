# Statements

## Variable declaration
A variable can be declared using the `let` keyword. Variables can shadow previously declared variables, even with a different type.
```rust
let a = 1           // variable of type i32, inferred by the compiler
let b: i16 = 2      // variable of type i16
let c: bool         // variable of type bool

let a = (i16)a + b  // new variable a of type 16, shadows the previous a
```

## If statement
An if statement can be used to run some code only when certain conditions are met.

If statements in Cheez don't use parentheses around the condition. The condition has to be of type `bool`. The body has to be a block statement, even if there is only one statement in the body (This may change soon).

An if statement can optionally be followed by an else statement.

```rust
if true {
    // ...
}

let a = 5
if a < 10 {
    // ...
} else {
    // ...
}

let b = true
if (b and a == 5) or (!b and a != 5) {
    // ...
}
else
{
    // the parentheses dont have to be on the same line, same goes for the else
}
```

## While loop
While loops are the only kind of loop in Cheez and simalar to __for__ loops in other languages.

The condition is similar to if statements.

A while loop can optionally declare a variable at the before the condition.

A while loop can optionally provide a statement after the condition and before the block which will be executed at the end of every loop iteration.

```rust
let i = 0
while i < 3 {
    Printf("{}`n", [i])
    i += 1
}

PrintString("`n")

while i < 6; i += 1 {
    Printf("{}`n", [i])
}

PrintString("`n")

while let i = 6; i < 9; i += 1 {
    Printf("{}`n", [i])
}

PrintString("`n")

while let i = 9; i < 10 {
    Printf("{}`n", [i])
    i = 10
}

/*
Prints:

0
1
2

3
4
5

6
7
8

9

*/
```

## Match statement
The match statement is like a switch statement in languages like C#. 

At the moment it can only be used with __enums__, __integers__ and __chars__.

There is no default case yet.


```rust
let t = Test.Foo

match t {
    Test.Foo -> {
        PrintString("Foo`n")
    }
    Test.Bar -> {
        PrintString("Bar`n")
    }
}

let num = 2
match num {
    1 -> PrintString("1`n")
    2 -> PrintString("2`n")
    3 -> PrintString("3`n")
}

let ch = 'c'
match ch {
    'a' -> PrintString("a`n")
    'b' -> PrintString("b`n")
    'c' -> PrintString("c`n")
}

/*
This will print

Foo
2
c

*/
```