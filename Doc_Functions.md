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
#load("std:io/io")

fn Main() {
    foo()
    let sum = add(1, 2)

    println("hello")
}
```

## Named parameters and default values
Parameters can specify a default value. There can be no parameter without a default value after a parameter with a default value.
When calling a function one can use the names of the parameters to provide arguments in any order.
```rust
#load("std:io/io")

fn print_slice(slice: []$T, separator: string = ", ", start: string = "[", end: string = "]") {
    print(start)
    while let i = 0; i < slice.length; i += 1 {
        if i > 0 { print(separator) }
        print(slice[i])
    }
    println(end)
}

fn Main() {
    // equivalent to: print_slice([1, 2, 3], ", ", "[", "]")
    print_slice([1, 2, 3]) // [1, 2, 3]

    // equivalent to: print_slice([1, 2, 3], " ", "[", "]")
    print_slice([1, 2, 3], " ") // [1 2 3]

    // equivalent to: print_slice([1, 2, 3], " ", "[", "]")
    print_slice([1, 2, 3], start = "", end = "") // 1, 2, 3

    // equivalent to: print_slice([1, 2, 3], " ", "numbers: ", "")
    print_slice([1, 2, 3], " ", "numbers: ", "") // numbers: 1 2 3

    // equivalent to: print_slice([1, 2, 3], ":", "{", "}")
    print_slice(end = "}", slice = [1, 2, 3], separator = ":", start = "{") // {1:2:3}
}
```

## Named Return
The return type can be annotated with a name. This allows you to assign to the return value as if it were a variable.

```rust
// these to functions are do the same
fn inc1(a: int) -> x: int {
    x = a + 1
    // equivalent: return a + 1
}

fn inc2(a: int) -> int {
    return a + 1
}

fn swap1(t: (a: int, b: int)) -> (x: int, y: int) {
    x = t.b
    y = t.a
}

fn swap2(t: (a: int, b: int)) -> (int, int) {
    return (t.b, t.a)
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

The compiler can use parameters to infer polymorphic types, but it only uses the ones which are annotated with a dollar sign __$__.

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

## Constant Parameters
When putting __$__ infront of the name of a parameter it becomes constant. This means that inside the function it can be treatet as a compile time consant.
When calling a function with constant parameters arguments corresponding to constant parameters must be constant values.
Constant parameters can be types.
```rust
#load("std:io/io")

struct Foo(T: type) {

}

fn print_type_name($T: type) {
    println(@typename(T))
}

fn Main() {
    print_type_name(int)                // i64
    print_type_name(type []*int)        // []*i64
    print_type_name(type Foo(ref bool)) // Foo(ref bool)
}
```
