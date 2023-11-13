```
* Option and Result types, use for optional values and error handling.
* String, default string use for owned data.
* Vec, a standard extensible vector.
* HashMap, hash map type with configurable hashing algorithm.
* Box, an owned pointer for heap-allocated data.
* Rc, a shared reference-counted for heap-allocated data.
```
#### Option and Result
```rust
fn main() {
    let numbers = vec![10, 20, 30];
    let first: Option<&i8> = numbers.first();
    println!("first: {first:?}");

    let arr: Result<[i8; 3], Vec<i8>> = numbers.try_into();   //Result, is the standard to implement error handling
                                                              //.try_into() convert Vec into fix array size
                                                              //Result::Ok if right-size Result::Err if not
    println!("arr: {arr:?}");
}
Output:
first: Some(10)
arr: Ok([10, 20, 30])
```
#### String
String, standard heap-allocated growable UTF8 string builder
```rust
fn main() {
    let mut s1 = String::new();
    s1.push_str("Hello");
    println!("s1: len = {}, capacity = {}", s1.len(), s1.capacity());

    let mut s2 = String::with_capacity(s1.len() + 1);
    s2.push_str(&s1);
    s2.push('!');
    println!("s2: len = {}, capacity = {}", s2.len(), s2.capacity());

    let s3 = String::from("🇨🇭");
    println!("s3: len = {}, number of chars = {}", s3.len(),
             s3.chars().count());
}
Output:
s1: len = 5, capacity = 8
s2: len = 6, capacity = 6
s3: len = 8, number of chars = 2
```