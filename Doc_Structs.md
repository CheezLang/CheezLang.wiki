# Structs

Structs are created using the __struct__ keyword.
Struct members are public, private members will come eventually.

```rust
struct Vec3 {
    x: float
    y: float
    z: float
}
```

## Instantiation
To create an instance of a struct, use the __new__ keyword.

IMPORTANT: unlike languages like C++/Java/C# etc. Cheez does __not__ allocate variables created this way on the heap. They will be on the stack.

To allocate variables on the heap use malloc/free.

```rust
{
    // no explicit names
    let v = new Vec3 { 1, 2, 3 }

    // explicit names
    let v2 = new Vec3 { x = 1, y = 2, z = 3 }
}

// new lines instead of commas
{
    // no explicit names
    let v = new Vec3 {
        1
        2
        3
    }

    // explicit names
    let v2 = new Vec3 {
        x = 1
        y = 2
        z = 3
    }
}
```

## Type parameters
Structs can accept parameters, currently only types

```rust
#load("std/io/io.che")

struct List(ItemType: type) {
    item: ItemType
    next: List(ItemType)&
}

fn Main() {
    let third = new List(string) { "third", null }
    let sec = new List(string) { "second", &third }
    let head = new List(string) { "first", &sec }

    while let current = &head; current != null; current = current.next {
        Println(current.item)
    }
}

/*
Prints:

first
second
third

*/
```

## Examples from the standard library
```rust
// std/string.che
struct StringBase(CharType: type) {
    data: CharType&
    length: int
    capacity: int
    allocator: Allocator
}

let String = StringBase(char)
let Utf32String = StringBase(int)

// ...
```

```rust
// std/array.che

// dynamic array
struct Array(ElementType: type) {
    data: ElementType&
    length: uint
    capacity: uint
    allocator: Allocator
}

// ...
```

