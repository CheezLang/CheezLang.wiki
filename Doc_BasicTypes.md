# Basic Types

These are the basic types:
- number types
  - `i8`, `i16`, `i32`, `i64`
  - `u8`, `u16`, `u32`, `u64`
  - `f32`, `f64`
- other
  - `c_string` - a C-style string
  - `bool` - 1 byte boolean
  - `char` - 1 byte character
  - `void`
  - `any`  - a up to 4 byte primitive type

`string` is an alias for `char[]` (char slice, pointer to data + length)

`byte`, `short`, `int`, `long` are aliases for  `i8`, `i16`, `i32`, `i64`

`ubyte`, `ushort`, `uint`, `ulong` are aliases for  `u8`, `u16`, `u32`, `u64`

`float` and `double` are aliases for `f32` and `f64`

## Pointer
Cheez has pointers.

To create a pointer type just put `&` after a type.

To get the address of a variable put `&` in front of the variable name.

To dereference a pointer use `<<`
```rust
fn Main() {
    let a: int = 5          // int
    let a_ptr: int& = &a    // pointer to int
    let b = <<a_ptr         // b == 5
}
```

## Arrays and Slices
In Cheez there are two types of arrays.

### Arrays
The first is an array with a fixed size, allocated on the stack:

```rust
fn Main() {
    let a: int[5]           // array with 5 elements
    Println(@typename(a))   // i32[5]
    Println(a.length)       // 5
    Println(a[0])           // undefined, can be anything

    let b = [true, false, true] // bool array with 3 elements
    Println(@typename(b))       // bool[3]
    Println(b.length)           // 3
    Println(b[0])               // true
}
```

### Slices
Slices consist of a pointer and a length. The pointer can point to any kind of memory (e.g. stack or heap). 

When you want a slice, don't specify a length in the square brackets:

```rust
fn Main() {
    let slice: char[] = ['a', 'b', 'c']
    Println(@typename(slice))   // char[]
    Println(slice.length)       // 3
    Println(slice[0])           // a

    slice.length = 2
    Println(slice.length)       // 2
    Println(slice[1])           // b
}
```
