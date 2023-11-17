### Stack vs Heap
```
Stack: Continuous area of memory for local variables.

* Values have fixed sizes known at compile time.
* Extremely fast: just move a stack pointer.
* Easy to manage: follows function calls.
* Great memory locality.

Heap: Storage of values outside of function calls.

* Values have dynamic sizes determined at runtime.
* Slightly slower than the stack: some book-keeping needed.
* No guarantee of memory locality.
```
#### Stack and Heap Example
Creating a String puts fixed-sized metadata on the stack and dynamically sized data, the actual string, on the heap:
```rust
fn main() {
    let s1 = String::from("Hello");
}
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/stack-heap.png" height="150" />

Inspecting Memory layout using Rust .unsafe() function

```rust
fn main() {
    let mut s1 = String::from("Hello");
    s1.push(' ');
    s1.push_str("world");
    unsafe {
        let (ptr, capacity, len): (usize, usize, usize) = std::mem::transmute(s1);
        println!("ptr = {ptr:#x}, len = {len}, capacity = {capacity}");
    }
}
Output:
ptr = 0x55d7e041c9d0, len = 11, capacity = 20
```
### Ownership
```rust
struct Point(i32, i32);

fn main() {
    {                           //{...} inside of scope 
        let p = Point(3, 4);    //Variable (p) own the type and value inside of scope
        println!("x: {}", p.0); //Output: 3
    }
    println!("y: {}", p.1);     //p.1 is out of scope
                                //will have an Error out of scope
}
```
#### Move Semantic
an assignment transfer ownership between variables.
```rust
fn main() {
    let s1: String = String::from("Hello!"); //s1 own the String value
    let s2: String = s1;                     //s1 transfer ownership to s2. (s1 do not own the value now)
    //let s2: String = s1.clone();           //explicit variable (s1) using .clone() to duplicate it
    println!("s2: {s2}");
    // println!("s1: {s1}");                 //will get error because s1 value was borrowed and moved to s2
                                             //we can fix this using .clone() 
}
Output:
s2: Hello!
s1: Hello!
```
#### Move Strings in Rust
```
* The heap data from s1 is reused for s2.
* When s1 goes out of scope, nothing happens (it has been moved from).
```
```rust
fn main() {
    let s1: String = String::from("Rust");
    let s2: String = s1;
}
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/string-movement.png" height="350"/>

#### Moves in Function calls
```rust
fn say_hello(name: String) {         //this parameter (name: String) will take the ownership
    println!("Hello {name}")
}
fn main() {
    let name = String::from("Alice");
    say_hello(name);                  //After first call of say_hello() function, 
                                      //main() function ownership of variable (name) was transferred 
                                      //also, the heap allocated memory for variable (name) will be freed/release after
                                      //the say_hello() function execution.

    // say_hello(name);               //second say_hello() function call will not work
}

```
```rust
//using reference string (&str)
fn say_hello(name: &str) {             //accept reference string (&str)
    println!("Hello {name}")
}
fn main() {
    let name = String::from("Alice");
    say_hello(&name);                  //we can use reference string (&str) to retain ownership in main()
                                       //to keep the name value in the memory
    say_hello(&name);
}
Output:
Hello Alice
Hello Alice
```
```rust
//using .clone()
fn say_hello(name: String) {
    println!("Hello {name}")
}
fn main() {
    let name = String::from("Alice");
    say_hello(name.clone());          //we can also use .clone() to replicate the name
                                      //this will only work in the first call of the say_hello()
    say_hello(name);
    //say_hello(name.clone());        //.clone() will not work in 2nd say_hello() function
}
Output:
Hello Alice
Hello Alice
```
#### Copying and Cloning
```rust
fn main() {
    let x = 42;          //There are types (i.e i32) that implement Copy traits
    let y = x;           //x and y both have ownership of the data
    println!("x: {x}");
    println!("y: {y}");

    /* 
     let s: String = "test";
     let t: String = s;      //This will not work, String dont implment Copy trait
   */
}
Output:
x: 42
y: 42
```
```rust
#[derive(Copy, Clone, Debug)].  //derive generate code at compile time
struct Point(i32, i32);         //String type will not work. String is not a Copy trait
                                //i32 works it has Copy trait
                                
fn main() {
    let p1 = Point(3, 4);
    let p2 = p1;               //We can use .clone() and reference(&). 
                               //i.e reference (&p1) Clone/Replicate (p1.clone())
                               //We can remove derive Copy if we use .clone() and reference(&)
                               //Copying will not work on types implementing Drop traits
    println!("p1: {p1:?}");
    println!("p2: {p2:?}");
}
Output:
p1: Point(3, 4)
p2: Point(3, 4)
```
#### Types that implement Copy
immutable always implement Copy, mutable reference not implement Copy, raw pointers implement Copy
```rust
fn is_copy<T: Copy>() {}
fn main() {
    is_copy::<bool>();
    is_copy::<char>();
    is_copy::<i8>();
    is_copy::<i16>();
    is_copy::<i32>();
    is_copy::<i64>();
    is_copy::<u8>();
    is_copy::<u16>();
    is_copy::<u32>();
    is_copy::<u64>();
    is_copy::<isize>();
    is_copy::<usize>();
    is_copy::<f32>();
    is_copy::<f64>();
    is_copy::<fn()>();
    // is_copy::<String>();                //error, does not implement Copy trait
    is_copy::<&String>();
    is_copy::<*const String>();
    is_copy::<*mut String>();
    // is_copy::<&mut i32>();              //error, mutable reference 
    is_copy::<[i32; 1]>();
    is_copy::<(i32, i32)>();
    // is_copy::<[Vec<i32>; 1]>();         //error, depends on contained Types if implement Copy trait
    // is_copy::<(Vec<i32>, Vec<i32>)>();  //error
    is_copy::<&str>();
    is_copy::<&[i32]>();
    // is_copy::<str>();                   //error
    // is_copy::<[i32]>();                 //error
}
//https://doc.rust-lang.org/std/marker/trait.Copy.html
```
#### Borrowing
```rust
#[derive(Debug)]
struct Point(i32, i32);

fn add(p1: &Point, p2: &Point) -> Point {     //add function borrow (&Point) and return new Point
    let p = Point(p1.0 + p2.0, p1.1 + p2.1);
    println!("&p.0: {:p}", &p.0);
    p
}
pub fn main() {
    let p1 = Point(3, 4);
    let p2 = Point(10, 20);
    let p3 = add(&p1, &p2);                    //caller retain ownership of inputs
    println!("&p3.0: {:p}", &p3.0);
    println!("{p1:?} + {p2:?} = {p3:?}");
}
```
##### Shared and Unique Borrows
```rust
fn main() {
    let mut a: i32 = 10;
    let b: &i32 = &a;               //&a borrowed here as immutable (b)
    {
        let c: &mut i32 = &mut a;   //&mut a, also borrowed here as mutable
        *c = 20;
    }
    println!("a: {a}");
    // println!("b: {b}");          //We were unable to print (b) 
                                    //(a) was borrowed at the sametime as immutable and mutable
}
```
#### Lifetime
Barrowed value has a lifetime
```
* The lifetime can be implicit: add(p1: &Point, p2: &Point) -> Point.
* Lifetimes can also be explicit: &'a Point, &'document str.
* Read &'a Point as “a borrowed Point which is valid for at least the lifetime a”.

https://doc.rust-lang.org/nomicon/lifetime-elision.html
```
#### Lifetime in Function call
```rust
#[derive(Debug)]
struct Point(i32, i32);

fn left_most<'a>(p1: &'a Point, p2: &'a Point) -> &'a Point {  //('a) is generic parameter
                                                               //Lifetimes start with (') and ('a) is a typical default name.
                                                               //Read (&'a) Point as “a borrowed Point which is 
                                                               //valid for at least the lifetime a”.
    if p1.0 < p2.0 { p1 } else { p2 }
}

fn main() {
    let p1: Point = Point(10, 10);
    let p2: Point = Point(20, 20);
    let p3: &Point = left_most(&p1, &p2);
    println!("p3: {p3:?}");
}
Output:
p3: Point(10, 10)
```
#### Lifetime in Data structure
```rust
#[derive(Debug)]
struct Highlight<'doc>(&'doc str);                                           //must be annotate with Lifetime ('doc)

fn erase(text: String) {
    println!("Bye {text}!");
}
fn main() {
    let text = String::from("The quick brown fox jumps over the lazy dog.");
    let fox = Highlight(&text[4..19]);                                       //data type stored borrowed data (&text[4..19])
    let dog = Highlight(&text[35..43]);
    // erase(text);                      //This will get error, text is already borrowed above
    println!("{fox:?}");
    println!("{dog:?}");
}
Output:
Highlight("quick brown fox")
Highlight("lazy dog")
```
#### Structs
```rust
struct Person {
    name: String,
    age: u8,
}

fn main() {
    let mut peter = Person {
        name: String::from("Peter"),
        age: 27,
    };
    println!("{} is {} years old", peter.name, peter.age);
    
    peter.age = 28;
    println!("{} is {} years old", peter.name, peter.age);
    
    let jackie = Person {
        name: String::from("Jackie"),
        ..peter                                                //(..) means properties that are not yet defined
    };
    println!("{} is {} years old", jackie.name, jackie.age);
}
Output:
Peter is 27 years old
Peter is 28 years old
Jackie is 28 years old
```
##### Field Shorthand Syntax
```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: u8,
}
impl Person {
    fn new(name: String, age: u8) -> Person {
        Person { name, age }
    }
}
fn main() {
    let peter = Person::new(String::from("Peter"), 27);
    println!("{peter:?}");
}
Output:
Person { name: "Peter", age: 27 }
```
```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: u8,
}
impl Default for Person {              //Using Default trait for the struct.
    fn default() -> Person {
        Person {
            name: "Bot".to_string(),
            age: 0,
        }
    }
}
fn main() {
    let tmp = Person {
        ..Person::default().         //Expecting Person{} in default() //(..) properties not yet defined
    };
    let peter = Person {
        name: "Peter".to_string(),
        age: 21
    };
    //Bot
    println!("Name: {}", tmp.name);
    println!("Age: {}", tmp.age);
    //Peter
    println!("Name: {}", peter.name);
    println!("Age: {}", peter.age);
}
Output:
Name: Bot
Age: 0
Name: Peter
Age: 21
```
#### Methods
```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: u8,
}
impl Person {                  //Rust allow associate new functions(say_hello()) using impl
    fn say_hello(&self) {      //self, alias for the type impl block is in, Person {...}.
        println!("Hello, my name is {}", self.name);
    }
}
fn main() {
    let peter = Person {
        name: String::from("Peter"),
        age: 27,
    };
    peter.say_hello();
}
```
##### Method Receiver
```
* &self, indicate method borrowed object immutably.
* &self, borrow from shared and immutable reference. Can be used again.
* &mut self, borrow object from caller using unique mutable reference. Can be used again.
* self, take ownership of object. Methods/function become the owner. 
  Object will be de-allocated after function() return. Unless ownership transmitted.
* mut self, same as above but method can mutate the object.
```
```rust
#[derive(Debug)]
struct Race {
    name: String,
    laps: Vec<i32>,
}

impl Race {
    fn new(name: &str) -> Race {  // No receiver, a static method
        Race { name: String::from(name), laps: Vec::new() }
    }

    fn add_lap(&mut self, lap: i32) {  // Exclusive borrowed read-write access to self
        self.laps.push(lap);
    }

    fn print_laps(&self) {  // Shared and read-only borrowed access to self
        println!("Recorded {} laps for {}:", self.laps.len(), self.name);
        for (idx, lap) in self.laps.iter().enumerate() {
            println!("Lap {idx}: {lap} sec");
        }
    }

    fn finish(self) {  // Exclusive ownership of self
        let total = self.laps.iter().sum::<i32>();
        println!("Race {} is finished, total lap time: {}", self.name, total);
    }
}

fn main() {
    let mut race = Race::new("Monaco Grand Prix");
    race.add_lap(70);
    race.add_lap(68);
    race.print_laps();
    race.add_lap(71);
    race.print_laps();
    race.finish();
    // race.add_lap(42);
}
Output:
Recorded 2 laps for Monaco Grand Prix:
Lap 0: 70 sec
Lap 1: 68 sec
Recorded 3 laps for Monaco Grand Prix:
Lap 0: 70 sec
Lap 1: 68 sec
Lap 2: 71 sec
Race Monaco Grand Prix is finished, total lap time: 209
```