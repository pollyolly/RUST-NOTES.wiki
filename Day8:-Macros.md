## Procedural Macros
Cargo.toml
```
//Setup proc-macro in Cargo.toml 

[lib]
proc-macro = true
```
### Function Like
```vim
#[proc_macro]
pub fn my_proc_macro(input: TokenStream) -> TokenStream {
    TokenStream::new()
}
```
### Attribute
```vim
#[proc_macro_attribute]
pub fn my_attribute(input: TokenStream, annotated_item: TokenStream) -> TokenStream {
    TokenStream::new()
}
```
### Derive
Usually used in Enums and Struct
```vim
#[proc_macro_derive(MyDerive)]
pub fn my_derive(annotated_item: TokenStream) -> TokenStream {
    TokenStream::new()
}
```
## Declarative Macros
```

```
### MetaVariables
```
block -
expr  -
ident -
```
## References
[Macros](https://veykril.github.io/tlborm/proc-macros/methodical.html)