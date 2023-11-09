#### Sample Program
```rust
fn main(){
    println!("Hello !");
}
```
#### Basic Syntax
```rust
fn main() {              // Program entry point
    //let x: i32 = 6;    //Immutable 
    let mut x: i32 = 6;  // Mutable variable (mut -> x variable can be use multiple times) 
    print!("{x}");       // Macro for printing, like printf
    while x != 1 {       // No parenthesis around expression
        if x % 2 == 0 {  
            x = x / 2;
        } else {
            x = 3 * x + 1;
        }
        print!(" -> {x}"); // print! -> will give compilation error if format is not correct)
    }
    println!();
}
```
#### Scalar Types
```

```