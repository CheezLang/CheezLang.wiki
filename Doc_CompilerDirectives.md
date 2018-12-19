# Compiler directives

Compiler directives start with a __#__

## #load
`#load` tells the compiler to load a file.
It is not like `#include` in C. The file gets parsed separately and each file will only be loaded once.

```rust
#load("std/io/io.che")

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
