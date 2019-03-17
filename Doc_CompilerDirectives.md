# Compiler directives

Compiler directives start with a __#__

## #load
`#load` tells the compiler to load a file.
It is not like `#include` in C. The file gets parsed separately and each file will only be loaded once.

```rust
// locks for file file io/io.che. 'std' resolves to a path
#load("std:io/io")

// looks for a file called other.che in the same directory as this file
#load("other.che") 

// now you can use functions and types defined in that files
```

## #lib
`#lib` tells the compiler to include an additional library file when linking.
If the path starts with `./` the compiler searches for that file relative to the declaring file.

```rust
// glew.che
#lib("./glew32s.lib") // relative to glew.che
#lib("OpenGL32.Lib")  // part of windows
```

##  #stdcall
Can be put before a function body to change the calling convention to __stdcall__
```rust
fn glewInit() -> GLenum #stdcall;
```

##  #varargs
Can be put on a function that has no body.
```rust
fn printf(format: *char) #varargs;
```

## #operator
Can be put on a function be allow you to call this function using the specified operator.

```rust
#load("std:io/io")

fn bool_xor(a: bool, b: bool) -> bool #operator("+") {
    return (a and !b) or (!a and b)
}

fn Main() {
    println(true + true)    // false
    println(true + false)   // true
    println(false + true)   // true
    println(false + false)  // false
}
```