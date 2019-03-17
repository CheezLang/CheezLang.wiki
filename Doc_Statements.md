# Statements

## Blocks
Curly braces can be used to create a block expression.

Block expressions introduce a new scope and are used to group statements together.

All deferred statements in a block will be executed when that block exits, even on return/break/continue.

The last expression in a block becomes the value of the block.

```rust
#load("std:io/io")

fn Main() {
    let a = 5
    let b = 10
    {
        let a = 0
        printf("{}, {}`n", [a, b])
        // prints:
        // 0, 10

        {
            // nested block
            // ...
        }
    }
    printf("{}, {}`n", [a, b])
    // prints:
    // 5, 10
}
```

## Variable declaration
A variable can be declared using the `let` keyword.
```rust
fn Main() {
    let a = 1           // variable of type i64, inferred by the compiler
    let b: i16 = 2      // variable of type i16
    let c: bool         // variable of type bool

}
```

## If Expression
An if expression can be used to run some code only when certain conditions are met.

If expressions in Cheez don't use parentheses around the condition. The condition has to be of type `bool`. The body has to be a block expression, even if there is only one statement in the body (This may change soon).

An if expression can optionally be followed by an else case.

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

    let x = if b {
        5
    } else {
        10
    }
}
```

## While loop
While loops are the only kind of loop in Cheez and simalar to __for__ loops in other languages.

The condition is similar to if statements.

A while loop can optionally declare a variable at the before the condition.

A while loop can optionally provide a statement after the condition and before the block which will be executed at the end of every loop iteration.

```rust
#load("std:io/io")

fn Main() {
    let i = 0
    while i < 3 {
        printf("{}`n", [i])
        i += 1
    }

    println("")

    while i < 6; i += 1 {
        printf("{}`n", [i])
    }

    println("")

    while let i = 6; i < 9; i += 1 {
        printf("{}`n", [i])
    }

    println("")

    while let i = 9; i < 10 {
        printf("{}`n", [i])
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
Continue goes back to the beginning of the loop. If a statement is defined in the loop header, after the loop condition, it will be executed when continuing.

```rust
#load("std:io/io")

fn Main() {
    let a = 0
    while a < 10; a += 1 {
        if a % 2 == 0 {
            continue
        }
        printf("Odd number: {}`n", [a])
    }
}
```

### Break
Break breaks out of the loop.

```rust
#load("std:io/io")

fn Main() {
    // "end of loop iteration" will not be printed after breaking

    let a = 0
    while a < 10; println("end of loop iteration") {
        defer a += 1
        if a == 5 {
            println("breaking")
            break
        }
    }

    println("after loop")
}
```

## Match statement
The match statement is like a switch statement in languages like C#. 

At the moment it can only be used with __enums__, __integers__ and __chars__.

There is no default case yet.


```rust
#load("std:io/io")

enum Test {
    Foo
    Bar
}

fn Main() {
    let t = Test.Foo

    match t {
        Test.Foo -> {
            println("Foo")
        }
        Test.Bar -> {
            println("Bar")
        }
    }

    let num = 2
    match num {
        1 -> println("1")
        2 -> println("2")
        3 -> println("3")
    }

    let ch = 'c'
    match ch {
        'a' -> println("a")
        'b' -> println("b")
        'c' -> println("c")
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
#load("std:io/io")

fn add(a: int, b: int) -> int {
    return a + b
}

fn foo(b: bool) {
    if b {
        return
    }

    println("foo()")
}

fn Main() {
    let x = add(1, 2)
    printf("{}`n", [x])
    foo(true)   // wont print
    foo(false)  // prints "foo()"
}
```

## Defer
Defer can be used to defer the execution of a statement until the containing block exits.

Multiple defer statements will be executed in reverse order.

Defer statements will even be executed if the containing block is exited via a __return__, __break__ or __continue__.

```rust
#load("std:io/io")

fn Main() {
    defer println("1")
    defer println("2")

    {
        defer println("3")
        defer println("4")
    }
    defer println("5")
    defer println("6")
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
#load("std:io/io")

struct Foo {
    a: int
    b: int
    c: int
}

fn Main() {
    let f = new Foo { 1, 2, 3 }
    use f
    // now a, b, c refer to f.a, f.b, f.c

    printf("{}, {}, {}`n", [a, b, c])
    // prints: 1, 2, 3

    a += 3
    b *= 2
    c = 1

    printf("{}, {}, {}`n", [a, b, c])
    // prints 4, 4, 1
}
```
