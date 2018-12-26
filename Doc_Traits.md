# Traits

Traits allow you to specify an interface which can be implemented for types.

When implementing trait functions for a type the `ref` modifier is not necessary. In trait functions the value gets always passed as a trait object which is basically a pointer to the value. Thus you have to explicitly dereference `self` in some cases.

```rust
#load("std/io/io.che")

trait ToString {
    fn to_string() -> string;
}

impl ToString for bool {
    fn to_string() -> string {
        if <<self {
            return "true"
        } else {
            return "false"
        }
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
    fn allocate(count: ulong, elementSize: ulong, alignment: ulong) -> any&;
    fn reallocate(mem: any&, count: ulong, elementSize: ulong, alignment: ulong) -> any&;
    fn free(mem: any&);
}
```

```rust
// std/mem/std_head_allocator.che
#load("allocator.che")
#load("memory.che")

struct StdHeapAllocator {
    _unused: int
}

impl Allocator for StdHeapAllocator {
    fn allocate(count: ulong, elementSize: ulong, alignment: ulong) -> any& {
        return malloc((int)(count * elementSize))
    }

    fn reallocate(mem: any&, count: ulong, elementSize: ulong, alignment: ulong) -> any& {
        return realloc(mem, (int)(count * elementSize))
    }

    fn free(mem: any&) {
        free(mem)
    }
}
```

### Printable
```rust
// std/io/io.che
trait Printable {
    fn print(str: String&, format: string);
}

impl Printable for f64 {
    fn print(str: String&, format: string) {
        let buff: char[32]
        let buff: string = buff
        buff.length = c_sprintf(buff.data, "%f", <<self)
        str.append_string(buff)
    }
}

impl Printable for bool {
    fn print(str: String&, format: string) {
        if <<self {
            str.append_string("true")
        } else {
            str.append_string("false")
        }
    }
}

// ...
```
