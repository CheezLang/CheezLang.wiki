# Basic Types

These are the basic types:
- number types
  - `i8`, `i16`, `i32`, `i64`
  - `u8`, `u16`, `u32`, `u64`
  - `f32`, `f64`
- other
  - `bool` - 1 byte boolean
  - `char` - 1 byte character
  - `void`
  - `any`  - an 8 byte primitive type

`int` is an alias for `i64`

`uint` is an alias for `u64`

`float` and `double` are aliases for `f32` and `f64`

`c_string` is an alias for `*char` (char pointer)

`string` is an alias for `char[]` (slice of chars, see Slices)

## Pointers
Cheez has pointers.

To create a pointer type put `*` before a type.

To get the address of a variable put `&` in front of the variable name.

To dereference a pointer use `<<`
```rust
fn Main() {
    let a: int = 5          // int
    let a_ptr: *int = &a    // pointer to int
    let b = <<a_ptr         // b == 5
}
```

## Arrays and Slices
In Cheez there are two types of arrays.

### Arrays
The first is an array with a fixed size, allocated on the stack:

```rust
#load("std:io/io")

fn Main() {
    let a: [5]int                   // array with 5 elements
    println(@typename(@typeof(a)))  // [5]i64
    println(a.length)               // 5
    println(a[0])                   // undefined, can be anything

    let b = [true, false, true]     // bool array with 3 elements
    println(@typename(@typeof(b)))  // [3]bool
    println(b.length)               // 3
    println(b[0])                   // true
}
```

### Slices
Slices consist of a pointer and a length. The pointer can point to any kind of memory (e.g. stack or heap). 

When you want a slice, don't specify a length in the square brackets:

```rust
#load("std:io/io")

fn Main() {
    let slice: []char = ['a', 'b', 'c']
    println(@typename(@typeof(slice))) // []char
    println(slice.length)       // 3
    println(slice[0])           // a

    slice.length = 2
    println(slice.length)       // 2
    println(slice[1])           // b
}
```
