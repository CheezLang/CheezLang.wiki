# Traits

Traits allow you to specify an interface which can be implemented for types.

When implementing trait functions for a type the `ref` modifier is not necessary. In trait functions the value gets always passed as a trait object which is basically a pointer to the value. Thus you have to explicitly dereference `self` in some cases.

```rust
#load("std/io/io.che")

trait ToString {
    fn ToString() -> string;
}

impl ToString for bool {
    fn ToString() -> string {
        if <<self {
            return "true"
        } else {
            return "false"
        }
    }
}

fn Main() {
    Println(true.ToString())
    Println(false.ToString())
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
    fn Print(str: String&, format: char[]);
}

impl Printable for f64 {
    fn Print(str: String&, format: char[]) {
        let buff: char[32]
        let buff: char[] = buff
        buff.length = sprintf((char&)buff, "%f", <<self)
        str.AppendChars(buff)
    }
}

impl Printable for bool {
    fn Print(str: String&, format: char[]) {
        if <<self {
            str.AppendString("true")
        } else {
            str.AppendString("false")
        }
    }
}

// ...
```
