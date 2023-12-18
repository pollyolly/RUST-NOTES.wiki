Handle Error
```vim
.unwrap()
```
Return the Same Data and Type
```vim
let c1:&str = "sample".to_string();  //&str
let s1 = c1.clone();                 //&str
```
Return Owned Data and Type
```vim
let s1: &str = "sample".to_string();  //&str
let c1 = s1.to_owned();         //String
```