### Generic Data Types
generics to abstract over the concrete field type
```rust
#[derive(Debug)]
struct MultipleType<T, K> { //support two different types
    x: T,
    y: K,
}
#[derive(Debug)]
struct SingleType<T> {     //single data type
    x: T,
    y: T,
}
fn main() {
    let integer = SingleType { x: 5, y: 10 };            //integer types
    let float = SingleType { x: 1.0, y: 4.0 };           //float types
    let integer_float = MultipleType { x: 7, y: 10.5 };  //integer and float type
    println!("{integer:?} and {float:?} and {integer_float:?}");
}
Output:
SingleType { x: 5, y: 10 } and SingleType { x: 1.0, y: 4.0 } and MultipleType { x: 7, y: 10.5 }
```
### Generic Methods
```rust
#[derive(Debug)]
struct Point<T>(T, T);

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.0  // + 10
    }
    // fn set_x(&mut self, x: T)
}
fn main() {
    let p = Point(5, 10);
    println!("p.x = {}", p.x());
}
Output:
p.x = 5
```
