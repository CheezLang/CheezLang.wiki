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

When calling functions defined on a struct, the value it is called on gets passed to the function as an implicit first parameter named `self`.

If the function has the `ref` modifier the value gets passed by reference, otherwise it gets passed by value.

If your struct gets bigger you may want to use `ref` for all functions to prevent the overhead of copying the entire struct on each function invocation.

```rust
struct Vec2 {
    x: float
    y: float
}

impl Vec2 {
    fn add(other: Vec2) -> Vec2 {
        return new Vec2 {
            self.x + other.x,
            self.y + other.y
        }
    }
    
    ref fn add_to_this(other: Vec2) {
        self.x += other.x
        self.y += other.y
    }
}

fn Main() {
    let v1 = new Vec2{1, 2}
    let v2 = new Vec2{3, 4}

    let v3 = v1.add(v2)

    v3.add(new Vec2{5, 6})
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
    data: CharType&
    length: int
    capacity: int
    allocator: Allocator
}

let String = StringBase(char)
let Utf32String = StringBase(int)

impl StringBase($CharType) {
    ref fn GetLength() -> int {
        return length
    }

    ref fn CharAt(i: $T) -> CharType {
        return data[i]
    }

    // ...
}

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

impl Array($ElementType) {
    ref fn Init() {
        allocator = new StdHeapAllocator{}
        length = 0
        capacity = 10
        data = allocator.allocate((ulong)capacity, @sizeof(ElementType), @alignof(ElementType))
    }

    // ...
}
// ...
```