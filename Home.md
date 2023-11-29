Welcome to the RUST-NOTES wiki!

* Ownership
* Match (match)
* Types (i.e. i32, u32)
* Reference/Borrowing(&) / De-Reference(*)
* Scope ({..})
* Movement of function calls
* Movement of values
* Traits (Copy, Cloning, Debug etc.)
* Implements (impl)
```vim
- impl, this is like Class.
  i.e:
  impl Test {
     fn Sample(){...}
     fn Another(){...}
  }
```
* Struct
```vim
- struct, this is like Types in Typescript
  i.e:
  struct Test {
      name: String,
      age: i32,
  }
```
* Enum variants (Some(type), None)
```vim
- enum, collection of values in one type. 
  i.e:      
   enum Test { 
        Exam(x: i32, y:i32) 
   } 
   Test::Exam(x, y);
```
* Module (mod)
```vim
- mod, include rust file test.rs 
  i.e:
  mod test;
- call a function inside test.rs
  i.e:
  use test::{Sample, Another};
```                        
* [Generics (<T, U>)](https://doc.rust-lang.org/rust-by-example/generics.html)
```vim
fn foo<T>(arg: T) { ... }
struct SingleGen<T>(T)
let _char: SingleGen<char> = SingleGen('a');
```
* [Error Handling (.unwrap(), ?, _ etc)](https://doc.rust-lang.org/rust-by-example/error/option_unwrap.html)
```
- underscore(_), will ignore unused variable.
  i.e: 
  fn api_calls(p:u32, _s:u32) {...}
- unwrap(), will 
```


[Rust By Example](https://doc.rust-lang.org/rust-by-example/)