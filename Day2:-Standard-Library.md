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