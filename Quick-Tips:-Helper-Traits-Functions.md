Handle Error
```vim
.unwrap()
```
Return Clone Data and Type
```vim
let c1:&str = "sample";  //&str
let s1 = c1.clone();     //&str

let c2: String = "sample".to_string();  //String
let s2 = c2.clone();                    //String
```
Return Owned Data and Type
```vim
let s1: &str = "sample";  //&str
let c1 = s1.to_owned();   //String
```