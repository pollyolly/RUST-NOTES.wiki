### Stack vs Heap
```
Stack: Continuous area of memory for local variables.

* Values have fixed sizes known at compile time.
* Extremely fast: just move a stack pointer.
* Easy to manage: follows function calls.
* Great memory locality.

Heap: Storage of values outside of function calls.

* Values have dynamic sizes determined at runtime.
* Slightly slower than the stack: some book-keeping needed.
* No guarantee of memory locality.
```
#### Stack and Heap Example
Creating a String puts fixed-sized metadata on the stack and dynamically sized data, the actual string, on the heap:
```rust
fn main() {
    let s1 = String::from("Hello");
}
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/stack-heap.png" height="150" />

Inspecting Memory layout using Rust unsafe() function

```rust
fn main() {
    let mut s1 = String::from("Hello");
    s1.push(' ');
    s1.push_str("world");
    // DON'T DO THIS AT HOME! For educational purposes only.
    // String provides no guarantees about its layout, so this could lead to
    // undefined behavior.
    unsafe {
        let (ptr, capacity, len): (usize, usize, usize) = std::mem::transmute(s1);
        println!("ptr = {ptr:#x}, len = {len}, capacity = {capacity}");
    }
}
Output:
ptr = 0x55d7e041c9d0, len = 11, capacity = 20
```
### Ownership
```rust
struct Point(i32, i32);

fn main() {
    {                           //{...} inside of scope 
        let p = Point(3, 4);    //Variable own the value inside of scope
        println!("x: {}", p.0);
    }
    println!("y: {}", p.1);     //p.1 is out of scope
}
```
#### Move Semantic
an assignment transfer ownership between variables.
```rust
fn main() {
    let s1: String = String::from("Hello!"); //s1 own the String value
    let s2: String = s1;                     //s1 transfer ownership to s2. (s1 do not own the value now)
    //let s2: String = s1.clone();           //explicit variable (s1) using .clone() to duplicate it
    println!("s2: {s2}");
    // println!("s1: {s1}");                 //will get error because s1 value was borrowed and moved to s2
                                             //we can fix this using .clone() 
}
Output:
s2: Hello!
s1: Hello!
```
#### Move Strings in Rust
```
* The heap data from s1 is reused for s2.
* When s1 goes out of scope, nothing happens (it has been moved from).
```
```rust
fn main() {
    let s1: String = String::from("Rust");
    let s2: String = s1;
}
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/string-movement.png" height="350"/>