# Statements

## Blocks
Curly braces can be used to create a block statement.

Block statements introduce a new scope and are used to group statements together.

All deferred statements in a block will be executed when that block exits, even on return/break/continue.

```rust
#load("std/io/io.che")

fn Main() {
    let a = 5
    let b = 10
    {
        let a = 0
        Printf("{}, {}`n", [a, b])
        // prints:
        // 0, 10

        {
            // nested block
            // ...
        }
    }
    Printf("{}, {}`n", [a, b])
    // prints:
    // 5, 10
}
```

## Variable declaration
A variable can be declared using the `let` keyword. Variables can shadow previously declared variables, even with a different type.
```rust
fn Main() {
    let a = 1           // variable of type i32, inferred by the compiler
    let b: i16 = 2      // variable of type i16
    let c: bool         // variable of type bool

    let a = (i16)a + b  // new variable a of type 16, shadows the previous a
}
```

## If statement
An if statement can be used to run some code only when certain conditions are met.

If statements in Cheez don't use parentheses around the condition. The condition has to be of type `bool`. The body has to be a block statement, even if there is only one statement in the body (This may change soon).

An if statement can optionally be followed by an else statement.

```rust
fn Main() {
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
}
```

## While loop
While loops are the only kind of loop in Cheez and simalar to __for__ loops in other languages.

The condition is similar to if statements.

A while loop can optionally declare a variable at the before the condition.

A while loop can optionally provide a statement after the condition and before the block which will be executed at the end of every loop iteration.

```rust
#load("std/io/io.che")

fn Main() {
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
}
```

## Continue and break
Cheez has __continue__ and __break__ statements which can be used in while loops.

### Continue
Continue goes back to the beginning of the loop. If a statement is defined in the loop header, after the loop condition, it will be executed when continuing (There is currently a bug so that doesn't work).

```rust
#load("std/io/io.che")

fn Main() {
    let a = 0
    while a < 10; a += 1 {
        if a % 2 == 0 {
            continue
        }
        Printf("Odd number: {}`n", [a])
    }
}
```

### Break
Break breaks out of the loop.

```rust
#load("std/io/io.che")

fn Main() {
    // "end of loop iteration" will not be printed after breaking

    let a = 0
    while a < 10; PrintString("end of loop iteration`n") {
        defer a += 1
        if a == 5 {
            PrintString("breaking`n")
            break
        }
    }

    PrintString("after loop`n")
}
```

## Match statement
The match statement is like a switch statement in languages like C#. 

At the moment it can only be used with __enums__, __integers__ and __chars__.

There is no default case yet.


```rust
#load("std/io/io.che")

enum Test {
    Foo
    Bar
}

fn Main() {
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
}
```

## Return
The return statement returns from the current function.

If the function has a return type a value can be specified which will be returned to the caller

```rust
#load("std/io/io.che")

fn add(a: int, b: int) -> int {
    return a + b
}

fn foo(b: bool) {
    if b {
        return
    }

    PrintString("foo()`n")
}

fn Main() {
    let x = add(1, 2)
    Printf("{}`n", [x])
    foo(true)   // wont print
    foo(false)  // prints "foo()"
}
```

## Defer
Defer can be used to defer the execution of a statement until the containing block exits.

Multiple defer statements will be executed in reverse order.

Defer statements will even be executed if the containing block is exited via a __return__, __break__ or __continue__.

```rust
#load("std/io/io.che")

fn Main() {
    defer PrintString("1`n")
    defer PrintString("2`n")

    {
        defer PrintString("3`n")
        defer PrintString("4`n")
    }
    defer PrintString("5`n")
    defer PrintString("6`n")
}

/*
Prints:

4
3
6
5
2
1

*/
```

## Use
The __use__ statement can be used to import struct members into the current scope

```rust
#load("std/io/io.che")

struct Foo {
    a: int
    b: int
    c: int
}

fn Main() {
    let f = new Foo { 1, 2, 3 }
    use f
    // now a, b, c refer to f.a, f.b, f.c

    Printf("{}, {}, {}`n", [a, b, c])
    // prints: 1, 2, 3

    a += 3
    b *= 2
    c = 1

    Printf("{}, {}, {}`n", [a, b, c])
    // prints 4, 4, 1
}
```
