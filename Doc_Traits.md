# Traits

Traits allow you to specify an interface which can be implemented for types.

Trait functions must take `ref Self` as their first parameter.

```rust
#load("std:io/io")

trait ToString {
    fn to_string(ref Self) -> string;
}

impl ToString for bool {
    fn to_string(ref Self) -> string {
        return if self {"true"} else {"false"}
    }
}

fn Main() {
    println(true::to_string())
    println(false::to_string())
}
```

## Trait Objects
TODO

## Examples from the standard library
### Allocator
```rust
// std/mem/allocator.che
trait Allocator {
    fn allocate(ref Self, count: uint, elementSize: uint, alignment: uint) -> *any;
    fn reallocate(ref Self, mem: *any, count: uint, elementSize: uint, alignment: uint) -> *any;
    fn free(ref Self, mem: *any);
}
```

```rust
// std/mem/std_head_allocator.che
#load("std:mem/allocator.che")
#load("std:mem/memory.che")

struct StdHeapAllocator {
    _unused: int
}

impl Allocator for StdHeapAllocator {
    fn allocate(ref Self, count: uint, elementSize: uint, alignment: uint) -> *any {
        return malloc(ref Self, (i32)(count * elementSize))
    }

    fn reallocate(mem: *any, count: uint, elementSize: uint, alignment: uint) -> *any {
        return realloc(ref Self, mem, (i32)(count * elementSize))
    }

    fn free(ref Self, mem: *any) {
        free(mem)
    }
}
```
