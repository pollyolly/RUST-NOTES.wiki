#### Blocks
```rust
fn main() {
    let x = {
        let y = 10;
        println!("y: {y}");
        let z = {
            let w = {
                3 + 4
            };
            println!("w: {w}");
            y * w
        };
        println!("z: {z}");
        z - y
    };
    println!("x: {x}");
}
```
```rust
fn double(x: i32) -> i32 {
    x + x
}

fn main() {
    println!("double: {}", double(7));
}
```
