## Procedural Macros
Cargo.toml
```vim
//Setup proc-macro in Cargo.toml 

[lib]
proc-macro = true
```
lib.rs
```vim
use proc_macro::TokenStream;

/** Function Macro **/

#[proc_macro]
pub fn subtract(_input: TokenStream) -> TokenStream {
    "fn diff() -> u32 { 42 - 8 }".parse().unwrap()
}

/** Derive Macro **/

#[proc_macro_derive(Addition)]
pub fn add(_input: TokenStream) -> TokenStream {
    "fn sum() -> u32 { 30 + 5 }".parse().unwrap()
}

/** Attribute Macro **/

#[proc_macro_attribute]
pub fn say_number(attr: TokenStream, item: TokenStream) -> TokenStream {
    println!("attr: \"{}\"", attr.to_string());
    println!("item: \"{}\"", item.to_string());
    item
}
```
main.rs
```vim
use rust_macros::subtract;  //package-name::function (src/lib.rs)
use rust_macros::Addition;
use rust_macros::say_number;

#[derive(Addition)]                 //Derive Macro
struct Struct;

subtract!();   // ! , macro symbol  //Function Macro

#[say_number(Four)]
fn invoke_attr(){}

fn main(){
    println!("{}", diff());
    println!("{}", sum());
}
```
## Declarative Macros
```vim
macro_rules! times_five {
    ($e:expr) => { 5 * $e }
}

fn main(){
    println!("{}", times_five!(5));
}
```
### MetaVariables
```
expr  - expression
```
## References
[Macros](https://veykril.github.io/tlborm/proc-macros/methodical.html)