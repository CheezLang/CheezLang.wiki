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
TODO
