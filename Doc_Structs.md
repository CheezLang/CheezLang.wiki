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
fn Main() {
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
}
```

## Impl

You can implement functions for structs using an __impl__ block.
In an impl block `Self` refers to the target type of the block.
If a function takes `Self` or `ref Self` as its first parameter it must be called using the unified function call syntax.
If no name is provided for the `Self` parameter it will be available as `self`.

Otherwise it must be called using the types name.

```rust
struct Vec2 {
    x: float
    y: float
}

impl Vec2 {
    fn add(Self, other: Self) -> Self {
        return new Vec2 {
            self.x + other.x,
            self.y + other.y
        }
    }
    
    fn add_to_this(ref Self, other: Self) {
        self.x += other.x
        self.y += other.y
    }

    fn create(x: float = 0, y: float = 0) -> Self {
        return new {x, y}
    }
}

fn Main() {
    let v1 = Vec2::create(1, 2)
    let v2 = Vec2::create(3, 4)

    let v3 = v1.add(v2)

    v3.add(Vec2::create(5, 6))
}
```

## Type parameters
Structs can accept parameters, currently only types

```rust
#load("std:io/io")

struct List(ItemType: type) {
    item: ItemType
    next: *List(ItemType)
}

fn Main() {
    let third = new List(string) { "third", null }
    let sec = new List(string) { "second", &third }
    let head = new List(string) { "first", &sec }

    while let current = &head; current != null; current = current.next {
        println(current.item)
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
    data: *CharType
    length: int
    capacity: int
    allocator: Allocator
}

let String = StringBase(char)
let Utf32String = StringBase(int)

impl StringBase($CharType) {
    fn GetLength(ref Self) -> int {
        return length
    }

    fn CharAt(ref Self, i: $T) -> CharType {
        return data[i]
    }

    // ...
}

// ...
```