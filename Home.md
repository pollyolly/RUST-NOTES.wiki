Welcome to the RUST-NOTES wiki!

* Ownership
* Match (match)
* Types (i.e. i32, u32)
* Reference(&) / De-Reference(*)
* Scope ({..})
* Movement of function calls
* Movement of values
* Traits (Copy, Cloning, Debug etc.)
* Struct
```
- struct, this is like Types in Typescript
```
* Enum variants (Some(type), None)
```
- enum, collection of values in one type. 
      i.e enum Test { Exam(x: i32, y:i32) } Exam(x, y)
```
* Module (mod)
```
- mod, include rust file test.rs 
      ie. mod test;
```                        
* [Generics (<T, U>)](https://doc.rust-lang.org/rust-by-example/generics.html)
```
fn foo<T>(arg: T) { ... }
struct SingleGen<T>(T)
let _char: SingleGen<char> = SingleGen('a');
```
* Error Handling (.unwrap(), .await? etc)



[Rust By Example](https://doc.rust-lang.org/rust-by-example/)