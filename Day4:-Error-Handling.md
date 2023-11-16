### Error Handling
Error handling in Rust is done using explicit control flow:

* Functions that can have errors list this in their return type,
* There are no exceptions.

### Panics
Panics trigger errors and bugs
```rust
fn main() {
    let v = vec![10, 20, 30];
    println!("v[100]: {}", v[100]);
}
```
* Panics are for unrecoverable and unexpected errors.
  * Panics are symptoms of bugs in the program.
* Use non-panicking APIs (such as Vec::get) if crashing is not acceptable.