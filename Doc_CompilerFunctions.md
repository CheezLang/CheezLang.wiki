# Compiler Functions

There are a couple of built in functions that get evaluated at compile time:

## @concat
Concatenate string literals and constant strings at compile time to create a new string literal.
```rust
#load("std/io/io.che")

fn Main() {
    Println(@concat("hello ", "world", "!"))
    Println(@concat("Typename of int is ", @typename(int)))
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
#load("std/io/io.che")

// in test.che
fn Main() {
    Println(@file())
    // prints "test.che"
}
```

## @line
Line of this expression.
```rust
#load("std/io/io.che")

// line 3
fn Main() {
    Println(@line()) // line 5
    // prints "5"
}
```

## @alignof
Returns the alignment of a type or the type of the specified variable.
```rust
#load("std/io/io.che")

fn Main() {
    let a: i32 = 5
    Println(@alignof(a))    // 4
    Println(@alignof(i32))  // 4
    Println(@alignof(true)) // 1
    Println(@alignof(bool)) // 1
}
```

## @sizeof
Returns the size in bytes of a type or the type of the specified variable.
```rust
#load("std/io/io.che")

fn Main() {
    let a: i32 = 5
    Println(@sizeof(a))    // 4
    Println(@sizeof(i32))  // 4
    Println(@sizeof(true)) // 1
    Println(@sizeof(bool)) // 1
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
#load("std/io/io.che")

fn Main() {
    Println(@typeseq(int, i32))     // true
    Println(@typeseq(int, u32))     // false
    Println(@typeseq(string, bool)) // false

    let s = NewString()
    Println(@typeseq(@typeof(s), String))       // true
    Println(@typeseq(StringBase(char), String)) // true
}
```

## @typename
Returns a human readable name of a type or the type of the specified variable.
```rust
#load("std/io/io.che")

fn Main() {
    let a: i32 = 5
    Println(@typename(a))    // i32
    Println(@typename(i32))  // i32
    Println(@typename(true)) // bool
    Println(@typename(bool)) // bool
}
```

## @is*
Checks wither the specified type or variables' type is *.

```rust
#load("std/io/io.che")

enum Foo {
    foo1
    foo2
}

struct Vec2 {
    x: float
    y: float
}

fn Main() {
    Println(@isfunction(Main))  // true
    Println(@isfunction(0))     // false

    Println(@isenum(Foo.foo1))  // true
    Println(@isenum(0))         // false

    Println(@isstruct(Vec2))    // true
    Println(@isstruct(0))       // false
    
    Println(@isstring("str"))   // true
    Println(@isstring(0))       // false
    
    Println(@ispointer(null))   // true
    Println(@ispointer(0))      // false
    
    Println(@isfloat(1.0))      // true
    Println(@isfloat(0))        // false
    
    Println(@isbool(true))      // true
    Println(@isbool(0))         // false
    
    Println(@isint(0))          // true
    Println(@isint(""))         // false
}
```
