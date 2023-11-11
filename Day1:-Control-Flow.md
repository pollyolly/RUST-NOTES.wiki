### Control Flow
#### Blocks
```rust
fn main() {
    let x = {                    //x code block 
        let y = 10;
        println!("y: {y}");
        let z = {                //z code block
            let w = {            //w code block inside z code block
                3 + 4           //without (;) last expression will be automatically considered a return
            };
            println!("w: {w}");
            y * w
        };
        println!("z: {z}");
        z - y
    };
    println!("x: {x}");
}
Output:
y: 10
w: 7
z: 70
x: 60
```
```rust
fn double(x: i32) -> i32 {     //expecting i32 integer
    x + x                      //last expression without (;) automatically a return
}

fn main() {
    println!("double: {}", double(7));
}
```
