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
// #[derive(Debug)]
// struct Point<T>(T, T);    //Only support single data type
// impl<T> Point<T> {
//     fn x(&self) -> &T {
//         &self.0
//     }
// }
#[derive(Debug)]
struct Point<T, K>(T, K);   //Multiple Data type supported

impl<T, K> Point<T, K> {
    fn x(&self) -> &T {
        &self.0  // + 10
    }
    fn y(&self) -> &K {
        &self.1
    }
    // fn set_x(&mut self, x: T)
}
fn main() {
    let k = Point(6, 10);      //same data type (integer and integer)
    let p = Point(5, 10.7);    //different data type (integer and float)
    println!("p.x = {} k.x = {}", p.x(), k.x());
    println!("p.y = {}", p.y());
}
Output:
p.x = 5 k.x = 6
p.y = 10.7
```
### Monomorphization
Generic code turned into non-generic code based on the call sites.
```rust
fn main() {
    let integer = Some(5);
    let float = Some(5.0);
}
```
behave as if you wrote
```rust
enum Option_i32 {
    Some(i32),
    None,
}
enum Option_f64 {
    Some(f64),
    None,
}
fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```
This is a zero-cost abstraction: you get exactly the same result 
as if you had hand-coded the data structures without the abstraction.

### Traits
Rust let you Abstract over Types using Traits. They are similar to interface.
```rust
struct Dog { name: String, age: i8 }                                          //Dog struct {...}
struct Cat { lives: i8 } // No name needed, cats won't respond anyway.

trait Pet {                                                                   //Trait Pet {...}
    fn talk(&self) -> String;
}
impl Pet for Dog {                                                            //Implement Trait Pet {...} for struct Dog {...}
    fn talk(&self) -> String { format!("Woof, my name is {}!", self.name) }   //Function to  
}
impl Pet for Cat {
    fn talk(&self) -> String { String::from("Miau!") }
}
fn greet<P: Pet>(pet: &P) {                                                   //Generic method/function to call impl Pet for Dog {...}
                                                                              //fn greet<P: Pet>, 
                                                                              
    println!("Oh you're a cutie! What's your name? {}", pet.talk());          //
}
fn main() {
    let captain_floof = Cat { lives: 9 };
    let fido = Dog { name: String::from("Fido"), age: 5 };

    greet(&captain_floof);
    greet(&fido);
}
Output:
Oh you're a cutie! What's your name? Miau!
Oh you're a cutie! What's your name? Woof, my name is Fido!
```
#### Trait Objects
```rust
struct Dog { name: String, age: i8 }
struct Cat { lives: i8 } // No name needed, cats won't respond anyway.

trait Pet {
    fn talk(&self) -> String;
}
impl Pet for Dog {
    fn talk(&self) -> String { format!("Woof, my name is {}!", self.name) }
}
impl Pet for Cat {
    fn talk(&self) -> String { String::from("Miau!") }
}
fn main() {
    let pets: Vec<Box<dyn Pet>> = vec![.                 //dyn Pet tell the compiler about a dynamically sized type that implements Pet.
        Box::new(Cat { lives: 9 }),
        Box::new(Dog { name: String::from("Fido"), age: 5 }),
    ];
    for pet in pets {
        println!("Hello, who are you? {}", pet.talk());
    }
}
Output:
Hello, who are you? Miau!
Hello, who are you? Woof, my name is Fido!
```
#### Deriving Traits
Rust derive generate code that implement specific trait.
```rust
#[derive(Debug, Clone, PartialEq, Eq, Default)]
struct Player {
    name: String,
    strength: u8,
    hit_points: u8,
}

fn main() {
    let p1 = Player::default();                                        //Default trait (default())
    let p2 = p1.clone();                                               //Clone trait (.clone())
    println!("Is {:?}\nequal to {:?}?\nThe answer is {}!", &p1, &p2,
             if p1 == p2 { "yes" } else { "no" });                     //PartialEq trait (==)
}
```
#### Default Methods
```rust
trait Equals {
    fn equals(&self, other: &Self) -> bool;
    fn not_equals(&self, other: &Self) -> bool {
        !self.equals(other)
    }
}
#[derive(Debug)]
struct Centimeter(i16);

impl Equals for Centimeter {
    fn equals(&self, other: &Centimeter) -> bool {
        self.0 == other.0
    }
}
fn main() {
    let a = Centimeter(10);
    let b = Centimeter(20);
    println!("{a:?} equals {b:?}: {}", a.equals(&b));
    println!("{a:?} not_equals {b:?}: {}", a.not_equals(&b));
}
Output:
Centimeter(10) equals Centimeter(20): false
Centimeter(10) not_equals Centimeter(20): true
```
* Move method not_equals to a new trait NotEquals.
* Make Equals a super trait for NotEquals.
```rust
trait NotEquals: Equals {
    fn not_equals(&self, other: &Self) -> bool {
        !self.equals(other)
    }
}
```
* Provide a blanket implementation of NotEquals for Equals.
```rust
trait NotEquals {
    fn not_equals(&self, other: &Self) -> bool;
}
impl<T> NotEquals for T where T: Equals {
    fn not_equals(&self, other: &Self) -> bool {
        !self.equals(other)
    }
}
```
* With the blanket implementation, you no longer need Equals as a super trait for NotEqual.

#### Trait Bound
When working with Generics you want the types to implement some Trait. To call this trait methods.

You can do this with T: Trait or impl Trait:
```rust
fn duplicate<T>(a: T) -> (T, T)
where T: Clone, {                                  //Using where clause
    (a.clone(), a.clone())
}
//fn duplicate<T: Clone>(a: T) -> (T, T) {             //<T: Clone>, you can now call .clone() inside the function/method
//    (a.clone(), a.clone())
//}
// Syntactic sugar for:
//   fn add_42_millions<T: Into<i32>>(x: T) -> i32 { //x: impl Into<32>, you can now call .into() inside the function/method
fn add_42_millions(x: impl Into<i32>) -> i32 {
    x.into() + 42_000_000
}
// struct NotClonable;
fn main() {
    let foo = String::from("foo");
    let pair = duplicate(foo);
    println!("{pair:?}");

    let many = add_42_millions(42_i8);
    println!("{many}");
    let many_more = add_42_millions(10_000_000);
    println!("{many_more}");
}
Output:
("foo", "foo")
42000042
52000000
```
#### impl Trait
Similar to trait bounds, an impl Trait syntax can be used in function arguments and return values:
```rust
use std::fmt::Display;

fn get_x(name: impl Display) -> impl Display {
    format!("Hello {name}")
}
fn main() {
    let x = get_x("foo");
    println!("{x}");
}
Output:
Hello foo
```
* impl Trait allows you to work with types which you cannot name.

### Important Traits

* [Iterator](https://doc.rust-lang.org/std/iter/trait.Iterator.html) and [IntoIterator](https://doc.rust-lang.org/std/iter/trait.IntoIterator.html) used in for loops,
* [From](https://doc.rust-lang.org/std/convert/trait.From.html) and [Into](https://doc.rust-lang.org/std/convert/trait.Into.html) used to convert values,
* [Read](https://doc.rust-lang.org/std/io/trait.Read.html) and [Write](https://doc.rust-lang.org/std/io/trait.Write.html) used for IO,
* [Add](https://doc.rust-lang.org/std/ops/trait.Add.html), [Mul](https://doc.rust-lang.org/std/ops/trait.Mul.html), … used for operator overloading, and
* [Drop](https://doc.rust-lang.org/std/ops/trait.Drop.html) used for defining destructors.
* [Default](https://doc.rust-lang.org/std/default/trait.Default.html) used to construct a default instance of a type.

#### Iterator
```rust
struct Fibonacci {
    curr: u32,
    next: u32,
}
impl Iterator for Fibonacci {.                  //Iterator, commonly implemented for (filter, reduce, map)
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        let new_next = self.curr + self.next;
        self.curr = self.next;
        self.next = new_next;
        Some(self.curr)
    }
}
fn main() {
    let fib = Fibonacci { curr: 0, next: 1 };
    for (i, n) in fib.enumerate().take(5) {    //IntoIterator trait makes loop work. //
                                               //it implement Vec<T> and reference &Vec<T> and &[T]
                                               //range also implement it, for i in some_vec { .. }
        println!("fib({i}): {n}");
    }
}
```
#### FormIterator
Built collection from Iterator.
```rust
fn main() {
    let primes = vec![2, 3, 5, 7];
    let prime_squares = primes
        .into_iter()
        .map(|prime| prime * prime)
        .collect::<Vec<_>>();
    println!("prime_squares: {prime_squares:?}");
}
```
#### From and Into
Types implement From and Into to facilitate conversions.
```rust
fn main() {
    let s = String::from("hello");
    let addr = std::net::Ipv4Addr::from([127, 0, 0, 1]);
    let one = i16::from(true);
    let bigger = i32::from(123i16);
    println!("{s}, {addr}, {one}, {bigger}");
}
```
Into, automatically implement when From is implemented.
```rust
fn main() {
    let s: String = "hello".into();
    let addr: std::net::Ipv4Addr = [127, 0, 0, 1].into();
    let one: i16 = true.into();
    let bigger: i32 = 123i16.into();
    println!("{s}, {addr}, {one}, {bigger}");
}
```
#### Read and Write
Read and BufRead, you can abstract over u8 sources.
```rust
use std::io::{BufRead, BufReader, Read, Result};

fn count_lines<R: Read>(reader: R) -> usize {
    let buf_reader = BufReader::new(reader);
    buf_reader.lines().count()
}

fn main() -> Result<()> {
    let slice: &[u8] = b"foo\nbar\nbaz\n";
    println!("lines in slice: {}", count_lines(slice));

    let file = std::fs::File::open(std::env::current_exe()?)?;
    println!("lines in file: {}", count_lines(file));
    Ok(())
}
Output:
lines in slice: 3
lines in file: 15337
```
Similarly, Write let you abstract u8 sinks.
```rust
use std::io::{Result, Write};

fn log<W: Write>(writer: &mut W, msg: &str) -> Result<()> {
    writer.write_all(msg.as_bytes())?;
    writer.write_all("\n".as_bytes())
}

fn main() -> Result<()> {
    let mut buffer = Vec::new();
    log(&mut buffer, "Hello")?;
    log(&mut buffer, "World")?;
    println!("Logged: {:?}", buffer);
    Ok(())
}
Output:
Logged: [72, 101, 108, 108, 111, 10, 87, 111, 114, 108, 100, 10]
```
#### Drop
Values which implement [Drop](https://doc.rust-lang.org/std/ops/trait.Drop.html) can specify code to run when they go out of scope:
```rust
struct Droppable {
    name: &'static str,
}
impl Drop for Droppable {
    fn drop(&mut self) {
        println!("Dropping {}", self.name);
    }
}
fn main() {
    let a = Droppable { name: "a" };            //executed
    {
        let b = Droppable { name: "b" };        //executed
        {
            let c = Droppable { name: "c" };    //executed
            let d = Droppable { name: "d" };    //executed
            println!("Exiting block B");
        }
        println!("Exiting block A");
    }
    drop(a);                                   //executed
    println!("Exiting main");
}
Output:
Exiting block B
Dropping d
Dropping c
Exiting block A
Dropping b
Dropping a
Exiting main
```
#### The Default Trait
[Default](https://doc.rust-lang.org/std/default/trait.Default.html) trait produces a default value for a type.
```rust
#[derive(Debug, Default)]
struct Derived {
    x: u32,
    y: String,
    z: Implemented,
}
#[derive(Debug)]
struct Implemented(String);

impl Default for Implemented {
    fn default() -> Self {
        Self("John Smith".into())
    }
}
fn main() {
    let default_struct = Derived::default();
    println!("{default_struct:#?}");

    let almost_default_struct = Derived {
        y: "Y is set!".into(),
        ..Derived::default()
    };
    println!("{almost_default_struct:#?}");

    let nothing: Option<Derived> = None;
    println!("{:#?}", nothing.unwrap_or_default());
}
Output:
Derived {
    x: 0,
    y: "",
    z: Implemented(
        "John Smith",
    ),
}
Derived {
    x: 0,
    y: "Y is set!",
    z: Implemented(
        "John Smith",
    ),
}
Derived {
    x: 0,
    y: "",
    z: Implemented(
        "John Smith",
    ),
}
```
#### Add, Mul...
```rust
#[derive(Debug, Copy, Clone)]
struct Point { x: i32, y: i32 }

impl std::ops::Add for Point {
    type Output = Self;

    fn add(self, other: Self) -> Self {
        Self {x: self.x + other.x, y: self.y + other.y}
    }
}

fn main() {
    let p1 = Point { x: 10, y: 20 };
    let p2 = Point { x: 100, y: 200 };
    println!("{:?} + {:?} = {:?}", p1, p2, p1 + p2);
}
Output:
Point { x: 10, y: 20 } + Point { x: 100, y: 200 } = Point { x: 110, y: 220 }
```
#### Closures
```rust
fn apply_with_log(func: impl FnOnce(i32) -> i32, input: i32) -> i32 {
    println!("Calling function on {input}");
    func(input)
}

fn main() {
    let add_3 = |x| x + 3;
    println!("add_3: {}", apply_with_log(add_3, 10));
    println!("add_3: {}", apply_with_log(add_3, 20));

    let mut v = Vec::new();
    let mut accumulate = |x: i32| {
        v.push(x);
        v.iter().sum::<i32>()
    };
    println!("accumulate: {}", apply_with_log(&mut accumulate, 4));
    println!("accumulate: {}", apply_with_log(&mut accumulate, 5));

    let multiply_sum = |x| x * v.into_iter().sum::<i32>();
    println!("multiply_sum: {}", apply_with_log(multiply_sum, 3));
}
```