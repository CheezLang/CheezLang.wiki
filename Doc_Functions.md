# Functions

Functions can be created using the __fn__ keyword.

Functions can not be overloaded, but function overloading is planned for a future version.

```rust
fn foo() {
    // function takes no parameters
    // and returns nothing
    // ...
}

fn add(a: int, b: int) -> int {
    // function takes two parameters of type int
    // and returns a value of type int
    return a + b
}
```

### Calling a function
To call a function, use its name followed by parentheses.

If the function takes parameters they go inside the parentheses.

If the function returns something it can be used as where an expression is required.

```rust
#load("std/io/io.che")

fn Main() {
    foo()
    let sum = add(1, 2)

    println("hello")
}
```

## Parametric Polymorphism
If you want to write a function which can operate on different types you can can use parametric polymorphism.

```rust
fn add(a: $T, b: T) -> T {
    return a + b
}
```

This function can now be used to add any values which support the __+__ operator.

When calling this function the compiler infers a concrete type for __$T__ and then creates a new version of this function where __T__ is the inferred type.

The compiler can use parameters and the return type to infer polymorphic types, but it only uses the ones which are annotated with a dollar sign __$__.

In this case it will only use the first parameter to infer the type of __T__.

```rust
fn Main() {
    let f = add(0.1, 1.2)
    // 0.1 is used to infer T
    // the default value for float literals is f32
    // so T will be f32 and thus f will be f32
}
```

The dollar sign can be added to multiple parameter types of the same name, and you can have different polymorphic types

```rust
fn convert_and_add(a: $A, b: $B) -> A {
    return a + (A)b
}

fn number(x: T) -> $T {
    return x
}

fn Main() {
    let a: int = number(1)
    let b: short = number(2)
    let c = convert_and_add(a, b)

    // let error = number(5)

    // this will give you a compiler error
    // The compiler will try to infer the value of T
    // but it can only use the return type of number()
    // since the parameter type T has no dollar sign $.
    // Since no type is specified for 'error'
    // it is not possible to infer a type for T
}
```

### Examples from the standard library
```rust
// std/io/io.che
fn print(v: $T) {
    if @isbool(T) {
        if v {
            print_string("true")
        } else {
            print_string("false")
        }
    } else if (@typeseq(string, T)) {
        print_string(v)
    } else if @isint(T) {
        print_int(v)
    } else if @typeseq(T, f64) {
        print_float(v)
    } else if @typeseq(T, f32) {
        print_float(v)
    } else if @isstring(T) {
        print_string(v)
    } else if @typeseq(String, T) {
        print_stringl(&v)
    } else if @typeseq(String&, T) {
        print_stringl(v)
    } else if @isenum(T) {
        print_int((int)v)
    } else if @typeseq(T, char) {
        print_char(v)
    } else if @typeseq(T, $X[]) {
        print_slice(v)
    } else {
        @error(@concat("print() can't be called with type ", @typename(T)))
    }
}

fn printSlice(slice: $T[]) {
    print("[")
    while let i = 0; i < slice.length; i += 1 {
        if i > 0 {
            print(", ")
        }
        print(slice[i])
    }
    print("]")
}

// ...
```
```rust
// main.che
fn Main() {
    let intSlice: int[] = [1, 2, 3]
    print_slice(intSlice)
    println("")

    let boolSlice: bool[] = [true, false, true]
    print_slice(boolSlice)
    println("")
}
```