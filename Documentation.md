This is the documentation

- [Comments](https://github.com/Nimaoth/CheezLang/wiki/Doc_Comments)
- [Basic Types](https://github.com/Nimaoth/CheezLang/wiki/Doc_BasicTypes)
- [Statements](https://github.com/Nimaoth/CheezLang/wiki/Doc_Statements)
- [Functions](https://github.com/Nimaoth/CheezLang/wiki/Doc_Functions)
- [Structs](https://github.com/Nimaoth/CheezLang/wiki/Doc_Structs)
- [Traits](https://github.com/Nimaoth/CheezLang/wiki/Doc_Traits)
- [Compiler Functions](https://github.com/Nimaoth/CheezLang/wiki/Doc_CompilerFunctions)
- [Compiler Directives](https://github.com/Nimaoth/CheezLang/wiki/Doc_CompilerDirectives)

## Comments
There are two kinds of comments in Cheez: 
### Line Comments
```rust
// This is a comment
```
### Block Comments
```rust
/*
    This is a block comment
    /* They can be nested */
*/
```

## Variable declaration
A variable can be declared using the `let` keyword. Variables can shadow previously declared variables, even with a different type.
```rust
let a = 1           // variable of type i32, inferred by the compiler
let b: i16 = 2      // variable of type i16
let c: bool         // variable of type bool

let a = (i16)a + b  // new variable a of type 16, shadows the previous a
```

## Types
These are the basic types:
- number types
  - `i8`, `i16`, `i32`, `i64`
  - `u8`, `u16`, `u32`, `u64`
  - `f32`, `t64`
- other
  - `string` - a C-style string
  - `bool` - 1 byte boolean
  - `char` - 1 byte character
  - `void`
  - `any`  - a up to 4 byte primitive type

`byte`, `short`, `int`, `long` are aliases for  `i8`, `i16`, `i32`, `i64`

`uyte`, `ushort`, `uint`, `ulong` are aliases for  `u8`, `u16`, `u32`, `u64`

`float` and `double` are aliases for `f32` and `f64`

### String literals
String literals are surrounded by double quotes `"` and use backtick ` as escape character.
```rust
let str: string = "This is a string."
```

### Number literals
```rust
-1
0
1

-1.2
0.0
2.6
```

### Bool literals
```rust
true
false
```

### Char literals
```rust
'x'
'3'
```