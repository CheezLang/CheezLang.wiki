# Compiler Functions

There are a couple of built in functions that get evaluated at compile time:

## @concat
Concatenate string literals and constant strings at compile time to create a new string literal.
```rust
#load("std:io/io")

fn Main() {
    println(@concat("hello ", "world", "!"))
    println(@concat("Typename of int is ", @typename(int)))
}
```

## @error
Raises a compiler error with the specified message.
```rust
fn Main() {
    @error("this will not compile")
}
```

## @file
File name of the file this appears in.
```rust
#load("std:io/io")

// in test.che
fn Main() {
    println(@file())
    // prints "test.che"
}
```

## @line
Line of this expression.
```rust
#load("std:io/io")

// line 3
fn Main() {
    println(@line()) // line 5
    // prints "5"
}
```

## @alignof
Returns the alignment of a type or the type of the specified variable.
```rust
#load("std:io/io")

fn Main() {
    let a: i32 = 5
    println(@alignof(a))    // 4
    println(@alignof(i32))  // 4
    println(@alignof(true)) // 1
    println(@alignof(bool)) // 1
}
```

## @sizeof
Returns the size in bytes of a type or the type of the specified variable.
```rust
#load("std:io/io")

fn Main() {
    let a: i32 = 5
    println(@sizeof(a))    // 4
    println(@sizeof(i32))  // 4
    println(@sizeof(true)) // 1
    println(@sizeof(bool)) // 1
}
```

## @typeof
Returns the type of an expression.
```rust
fn Main() {
    let a: byte = 1
    let b: @typeof(a) = 2
}
```

## @typeseq
Returns true if two types are equal.
```rust
#load("std:io/io")

fn Main() {
    println(@typeseq(int, i32))     // true
    println(@typeseq(int, u32))     // false
    println(@typeseq(string, bool)) // false

    let s = new_string()
    println(@typeseq(@typeof(s), String))       // true
    println(@typeseq(StringBase(char), String)) // true
}
```

## @typename
Returns a human readable name of a type or the type of the specified variable.
```rust
#load("std:io/io")

fn Main() {
    let a: i32 = 5
    println(@typename(a))    // i32
    println(@typename(i32))  // i32
    println(@typename(true)) // bool
    println(@typename(bool)) // bool
}
```

## @is*
Checks wither the specified type or variables' type is *.

```rust
#load("std:io/io")

enum Foo {
    foo1
    foo2
}

struct Vec2 {
    x: float
    y: float
}

fn Main() {
    println(@isfunction(Main))  // true
    println(@isfunction(0))     // false

    println(@isenum(Foo.foo1))  // true
    println(@isenum(0))         // false

    println(@isstruct(Vec2))    // true
    println(@isstruct(0))       // false
    
    println(@isstring("str"))   // true
    println(@isstring(0))       // false
    
    println(@ispointer(null))   // true
    println(@ispointer(0))      // false
    
    println(@isfloat(1.0))      // true
    println(@isfloat(0))        // false
    
    println(@isbool(true))      // true
    println(@isbool(0))         // false
    
    println(@isint(0))          // true
    println(@isint(""))         // false
}
```
