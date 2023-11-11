### Sample Program
```rust
fn main(){
    println!("Hello !");
}
```
### Basic Syntax
```
Mutable   - can be access and change after stored in memory
          - "mut" qualifier
Immutable - cannot be change after stored in memory but can be access
          - by default rust variables are Immutable  (w/o mut)
```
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
        print!(" -> {x}"); // print! -> will give compilation error if format is not correct
    }
    println!();
}
```
### Scalar Types
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/scalar-types.png" height="250"/>

```rust
fn main() {
    println!(r#"<a href="link.html">link</a>"#); //an $str using Raw string disable escapes (r"\n" == "\\n") 
                                                 //and to add double quotes (r#""#)
    println!("<a href=\"link.html\">link</a>");  //with escapes
}
Output:
<a href="link.html">link</a>
<a href="link.html">link</a>
```
```rust
fn main() {
    println!("{:?}", b"abchijk");                 //byte string allow to create &[u8] directly 
    println!("{:?}", &[2, 3, 2__3, 3_5]);         //all underscore are removed 
}
Output:
[97, 98, 99, 104, 105, 106, 107]
[2, 3, 23, 35]
```
### Compound Types
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/compound-types.png" height="100" />

#### Array Assignment
```rust
fn main() {
    let mut a: [i8; 7] = [42; 7];      //[i8; 7] ->type and number of occurrence 
                                       //[42; 7] ->value and number of occurrence
    a[3] = 0;
    println!("Pretty Print: {a:#?}"); //# -> pretty print output
    println!("Normal: {a:?}");        //: -> output in debug mode
    println!("Normal: {:?}",a);
    //println!("Normal: {}",a);       //{} -> display formatting will not work
}
Output:
Pretty Print: [
    42,
    42,
    42,
    0,
    42,
    42,
    42,
]
Normal: [42, 42, 42, 0, 42, 42, 42]
Normal: [42, 42, 42, 0, 42, 42, 42]
```
#### Tuple Assignment and access
```rust
fn main() {
    let t: (i8, bool) = (7, true);    //type (i8, bool) //value (7, true)
    println!("t.0: {}", t.0);
    println!("t.1: {}", t.1);
}
Output:
t.0: 7
t.1: true
```
### References
```rust
fn main() {
    let mut x: i32 = 10;          //Mutable variable (x) and its type (mut i32)
    let ref_x: &mut i32 = &mut x; //Reference(&) to mutable variable x (&mut x)
                                  //Type (&mut i32) = reference mutable variable x (&mut x)
    *ref_x = 20;                  //De-reference (*) ref_x variable type (&mut i32), now we have the reference mutable x (&mut x) 
                                  //De-reference follow the reference variable and type pointing to 
    println!("x: {x}");
}
Output:
x: 20

fn main() {
    let x = 5;
    let y = &x;                   //Set y reference (&) to x //Borrowing x 

    assert_eq!(5, x);             //5 is i32 type and x have i32 value of 5
    assert_eq!(5, *y);            //De-reference (*) immutable variable (y) to follow the reference(&) variable(x) (&x)
                                  //Comparing (assert_eq!()) an integer i32 type to a de-reference variable (y) that
                                  //referencing(&) immutable variable (x)
                                  //Use (*) de-reference to get the reference type and value of variable (x)
}
```
#### Dangling References
```rust
fn main() {
    let ref_x: &i32;
    {                         
        let x: i32 = 10;      //Dangling Reference inside { ... } of main(){ ... } function
        ref_x = &x;           //x does not live longer //removed after execution of main()              
    }                        
    println!("ref_x: {ref_x}");
}
fn main() {
    let ref_x: &i32;
    let x: i32 = 10;           //Fix Dangling Reference
    {                         
        ref_x = &x;              
    }                        
    println!("ref_x: {ref_x}");
}
```
### Slices
```rust
fn main() {
    let mut a: [i32; 6] = [10, 20, 30, 40, 50, 60];
    println!("a: {a:?}");
    let b: &[i32] = &a[2..4]; //start to position 2
    println!("b: {b:?}");
    let c: &[i32] = &a[..4];  //given start to 0
    println!("c: {c:?}");
    let d: &[i32] = &a[0..4]; //start to 0
    println!("d: {d:?}");
}
Output:
a: [10, 20, 30, 40, 50, 60]
b: [30, 40]
c: [10, 20, 30, 40]
d: [10, 20, 30, 40]
```
### String
#### String Concatenate
```
&str   - mutable
String - immutable
```
```rust
fn main() {
    let owned_string: String = "World ".to_owned();
    let borrowed_string: &str = "War 3";
    
    //let new_owned_string = owned_string + borrowed_string; //owned String at the right of mutable &str
    //let new_owned_string = borrowed_string + owned_string; //Will produce error &str cannot be concatenate with owned String
    let new_owned_string = format!("{borrowed_string}{owned_string}"); //but we can use format!()   

    println!("{new_owned_string}");
}
```
format!()
```rust
fn main() {
    let borrowed_string: &str = "hello ";
    let another_borrowed_string: &str = "world";
    
    let together = format!("{borrowed_string}{another_borrowed_string}");
    println!("{}", together);
}
```
```rust
fn main() {
    let owned_string: String = "hello ".to_owned();
    let another_owned_string: String = "world".to_owned();
    
    let together = format!("{owned_string}{another_owned_string}");
    println!("{}", together);
}

fn main() {
    let owned_string: String = "hello ";                             //We cannot concatenate String and String
    let another_owned_string: String = "world";
    let together = format!("{owned_string}{another_owned_string}"); //This will produce an error
    println!("{}", together);
}
```
```rust
fn main() {
    let owned_string: String = "hello ".to_owned();
    let borrowed_string: &str = "world";
    
    let together = owned_string.clone() + borrowed_string;
    println!("{together}");
}
```
concat()
```rust
fn main() {
    println!("{}", concat!("a", "b"))
}
```
join()
```rust
fn main() {
    let a = "Hello";
    let b = "world";
    let result = [a, b].join("\n");

    print!("{}", result);
}
```
#### String vs str
```rust
fn main() {
    let s1: &str = "World";
    println!("s1: {s1}");

    let mut s2: String = String::from("Hello ");
    println!("s2: {s2}");
    s2.push_str(s1);
    println!("s2: {s2}");
    
    let s3: &str = &s2[6..];
    println!("s3: {s3}");
}
Output:
s1: World
s2: Hello 
s2: Hello World
s3: World
```
### Functions
```rust
fn main() {
    print_fizzbuzz_to(10);
}

fn is_divisible(n: u32, divisor: u32) -> bool { //n: u32 ->parameters followed by a type
                                                //bool -> expecting a boolean result
    if divisor == 0 {
        return false;
    }
    n % divisor == 0                           //if no semicolon (;) this is equivalent to return
                                               //last expression is the return boolean
}

fn fizzbuzz(n: u32) -> String {                 //expecting String result
    let fizz = if is_divisible(n, 3) { "fizz" } else { "" };
    let buzz = if is_divisible(n, 5) { "buzz" } else { "" };
    if fizz.is_empty() && buzz.is_empty() {
        return format!("{n}");
    }
    format!("{fizz}{buzz}")                    //without semicolon(;) return format!() String
}

fn print_fizzbuzz_to(n: u32) {
    for i in 1..=n {                          //=n -> this will the highest iteration value from 1 to =n (10)
                                              //1..10
        println!("{}", fizzbuzz(i));
    }
}
Output:
1
2
fizz
4
buzz
fizz
7
8
fizz
buzz
```
#### Rustdoc
```rust
fn main() {
/// Determine whether the first argument is divisible by the second argument.
///
/// If the second argument is zero, the result is false.
///
/// # Example
/// ```
/// assert!(is_divisible_by(42, 2));
/// ```
fn is_divisible_by(num1: u32, num2: u32) -> bool {
    if num1 == 0 {
        return false;  // Corner case, early return
    }
    num1 % num2 == 0     // The last expression in a block is the return value
}
let num1: u32 = 41;
let num2: u32 = 2;
let result: bool = is_divisible_by(num1, num2);
println!("It is divisible by {num2} ? {:?}", result);
}
```
#### Methods
```rust
struct Rectangle {
    width: u32,
    height: u32,
}
impl Rectangle {

    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn inc_width(&mut self, delta: u32) {
        self.width += delta;
    }
    //Added new() and square()
    fn new(width: u32, height: u32) -> Rectangle { //Use as Static method
                                                   //Rust do not have custom Constructor
                                                   //Rust use static method to initialize struct
        Rectangle { width, height }                //This is the struct Rectangle
                                                   //This is the actual Constructor return
                                                   
    }
    fn square(width: u32) -> u32{                 //Use as Static method
        width
    }
}
fn main() {
    // let mut rect = Rectangle { width: 10, height: 5 }; //the actual Constructor
    let mut rect = Rectangle::new(10, 5);                 //Static method new as Constructor
    println!("old area: {}", rect.area());
    rect.inc_width(5);
    println!("new area: {}", rect.area());
    println!("Square {}", Rectangle::square(6));          //Access static method
}
```
### Function Overloading
Overloading is not supported
```rust
fn pick_one<T>(a: T, b: T) -> T {       //however, function parameters can be generics
    if std::process::id() % 2 == 0 { a } else { b }
}

fn main() {
    println!("coin toss: {}", pick_one("heads", "tails"));
    println!("cash prize: {}", pick_one(500, 1000));
}
Output:
coin toss: tails
cash prize: 1000
```