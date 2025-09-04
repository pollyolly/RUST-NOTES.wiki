Welcome to the RUST-NOTES wiki!
### Ownership
- Ownership is one at a time
- We can use .clone() to get the same instance and value from x
```rust
fn main() {
    let x = String::from("hello");
    //let y = x;
    let y = x.clone();
    // print y
    println!("{}, ", y);
    // print x
    println!("{}, ", x);
}
```
```rust
fn main(){
   out_scope_variable();
   println!("This will not work {}", msg)
}
fn out_scope_variable(){ let msg = "outscope"; }
```
### Primitives
Number of types built in to the language.
```rust
&str or string    = "" //string
String            = "".to_string() or String::from("") or format!("{}", variable) //String
char              = '' //char
i8-i32-i64-i128   = - 43 or +43 //( i ) signed integer
u8-u32-u64-u128   = 0 to 34 //( u ) unsigned integer 
f32-f64           = 1.88 //float
bool              = true or false //boolean
usize             = 34      //( u ) unsigned integer size is based on architecture (32 or 64 bit). 
                            //Portable integer data type.
isize             = +34 or -34 //( i ) signed integer size is based on architecture (32 or 64 bit). 
                               //Portable integer data type.
```
For Decimal https://docs.rs/rust_decimal/latest/rust_decimal/
```rust
let x = dec!(2.33);
```
Array
```rust
let x:[i32; 3] = [1,2,3]; //[T; N] Type (i32) and Number (3) of array
```
### Using a Crate (Library or Module)
Include a rust file

```rust
#[path = "./test_dir/test1.rs"] mod test1; //rust file inside test_dir
//mod test1;
mod test3; //test3.rs module
fn main(){
    print_function();
}
fn print_function(){
    test1::function_testone(); //Public function: pub fn function_testone(){}
    test3::test_function_three(); 
}
```
Include a crate 
```rust
std::usize::BITS;

crate -> "std"
module -> "usize"
specific item -> "constant BITS". 
```

### Conditional 
Match (Switch Case)
```rust
fn main(){
   let letter = "p";
   match letter {
       "p"=>println!("Letter: {}", p),
       _=>println!("No Letter")
   }
}
```
### Reference(&) / De-Reference(*)
```rust
//Reference, Dereference, Mutable Reference and Mutable
fn main() {
  let mut a = String::from("Hello"); //a is mutable so we are allowed to modify it
  let b = &mut a;  //b has Mutable Reference value that we are allowed to modify
  *b = "Testing".to_string(); /* b is a Mutable Reference so we need 
                                 to Dereference to access the Location and update the Value */
  /* We cannot print both at the same time because 
    a is immutable borrow and b is mutable borrow below */
  println!("a = {}", a); //The Original Value of a is also modified.
  //Output: a = Testing  
  //println!("b = {}", b);
  //Output: b = Testing
} 
```
```rust
fn main() {
  let mut string = String::from("Testing"); 
  change_string(&mut string);
  
  println!("{}",string); //Output: Not testing
}
fn change_string(str: &mut String){ 
   *str = "Not testing".to_string();
}
```
Reference(&) 
- Borrowing (pointer or reference or link) the value without transferring the ownership in the memory.
- point/link to the Address or Location of the value in the Memory.
```rust
let k = 10;
let p = &k; //&k, Immutable Reference allow reading without modifying data.

let mut x = 5;
let y = &mut x; //&mut x, Mutable Reference allow reading and modifying data.
```
```rust
  let a = String::from("demo");     //a, is the owner of String "demo"
  get_string(&a);                   //a, String "demo" is borrowed in get_string(&a) using ( & ).
  fn get_string(str: &String) -> usize { 
    str.len() //We can only read the value and cannot modify it.
  }
```
Dereference(*) 
- use to find the actual value at the Memory Address or Location.
```rust
  let mut a = 5;
  get_integer(&mut a);
  println!("{}", a);
  //Output: 3
  fn get_integer(num: &mut i32) { 
    *num = 3 //*num, Dereference to access the Location or Address of value in the memory
             //Then update it to be equal to 3
  }
```
```rust
fn main() {
    let a = 5;
    //let b = Box::new(a);
    let b = &a;           //We can use Box::new(a), the difference is we are pointing to the Data which is 5 
                          //not the Value of a
    if a == *b {          /* We cannot use Reference to b ( &b), because Reference to a ( &a ) 
                             is an Address to the actual value. Meaning is ( b = &a ) and ( a = 5 ). */
        println!("Equal");
    } else {
        println!("Not equal");
    }
}
```
Mutable Reference (&mut)
- We can Reference (in memory) the value from Another Function or Variable and Modify or Update it.
```rust
fn main() {
    let x = &mut 5;   //&mut 5, is a Mutable Reference type
    do_work(x);       //we can reference it in a function 
    println!("{}", x);
    //Output: 10
}
fn do_work(n: &mut i32) { //We can Reference it in a function
    *n += 5;              //and Dereference to access and Modify the value in the memory Address or Location.
}
```
```rust
fn main() {
    let x = &mut 5;
    *x += 6;       //We can Modify the Mutable Reference of 5 ( &mut 5) by Dereferencing (*x).
    do_work(x);
    println!("{}", x);
    //Output: 16
}
fn do_work(n: &mut u32) {
    *n += 5;
}
```
```rust
fn main() {
    let mut sample = 6;
    let demo = &mut sample; //Mutable Reference can be assign to another variable
    *demo += 4;             /* Dereference the Mutable Reference to access 
                               the actual value in the Memory Address or Location. */
    println!("{:?}", demo);
    //Output: 10
}
```
Mutable (mut)
- We can Access the value Within the Function and Change or Update it
```rust
//Not Working
fn main() {
    let mut x = 5;        //5 is Mutable
    do_work(x);           //We cannot pass it outside of the Current function main()
    println!("{}", x); //Output: 5
}
fn do_work(n:mut u32) { //We cannot access it into another function
    n += 5;             //We cannot Modify the actual value in the memory
}
```
```rust
fn main() {
    let mut x = 5;    //5 is Mutable
    x += 6;           //We can only update Mutable value within the function
                      //We do not need Dereference because it is the actual value
    do_work(x);
    println!("{}", x); //Output: 11
}
fn do_work(n:mut u32) { 
    n += 5; //Cannot access the Mutable value of x here
}
```
```rust
fn main() {
    let mut sample = 6;      //6 is Mutable value
    let mut demo = sample;   //We can assign the actual value to a mutable variable
    demo += 4;               //We can update it within the function
    println!("{:?}", demo);
}
//Output: 10
```
### Derive Traits
- Derive traits are re-usable codes
```rust  
#[derive(Copy, Clone, Debug, Default, Eq, PartialEq, Hash, Ord, PartialOrd)]
struct Computer { ... }
```
```rust
std::mem::drop;

#[derive(Clone, Debug)]
struct Laptop(Box<i32>);

fn main(){
    let a = Laptop ( Box::new(5) );
    let moved_a = a;
    let cloned_a = moved_a.clone();    //We can use .clone() because of derive Clone trait.     
    drop(moved_a);                     //We drop() moved_a the original value.
    //println!("{}", moved_a);         //moved_a, It is dropped and cannot be used this will produce an error.
    println!("{}", cloned_a);          //cloned_a, We can print the cloned value even moved_a was dropped.
}
```
### Struct

- struct, this is like Types in Typescript
```rust
  struct Test {
      name: String,
      age: i32,
  }
```
### Implemenentation (impl)
- impl - is like a Class in Typescript
```rust
/**** 
struct Adventurer {
   name: &'static str, //We can also use Lifetime 'static
   damage: i32
}
impl Adventurer{ }
****/
struct Adventurer<'a> {
   name: &'a str, //We use 'a as Lifetime
   damage: i32
}
impl Adventurer<'_> {
   fn take_damage(&mut self){
       println!("Name: {} Damage: {}",self.name, self.damage);
   }
}
fn main(){
    let mut adv = Adventurer { name: "John Doe", damage: 45 };
    adv.take_damage(); 
   //Output: Name: John Doe Damage: 45
}
```
```rust
struct City {
    name: String,
    date_founded: i32
}
impl City {
    fn test(self){  //It is required to have (self) parameter to be called like this -> info.test();
        println!("Test function");
    }
}
fn main() {
    let city = vec!["Quezon".to_string(), "Caloocan".to_string()];
    let info = City {
        name: city[0].clone(),
        date_founded: 1987
    };
    println!("Name: {} Founded: {}",info.name, info.date_founded);
    info.test(); //To be call the function here
}
```
Chaining
```rust
struct Counter {
   count: i32
}
impl Counter {
    fn new() -> Self {
        Counter { count: 0 }
    }
   fn increment(&mut self) -> &mut Self { //makesure return capital Self
       self.count += 1;
       self       //We return self
   }
   fn decrement(&mut self) -> &mut Self { 
        self.count -=1;
        self
   }
   fn get(&self) -> i32 {
       self.count //We return i32
   }
}
fn main(){
    let mut count = Counter::new(); //Call function
    count.increment().increment().decrement();
    println!("Count: {}", count.get()); 
    //Output: Count: 1
}
```
Passing Objects
### Traits (Inheritance and Interface)
Traits - is like Inheritance and Interface
```rust
fn main() {
    let computer = Computer {};
    let laptop = Laptop {};
    laptop.trackpad();
    computer.keyboard();
    computer.cpufan();
}
// structs
struct Computer {}
struct Laptop {}
// trait
trait Desktop {
    fn keyboard(&self);
}
trait Portable {
    fn trackpad(&self);
}
// implement traits for Computer
impl Desktop for Computer {
    fn keyboard(&self) {
        println!("Computer keyboard");
    }
}
impl Portable for Laptop {
    fn trackpad(&self) {
        println!("Laptop trackpad");
    }
}
// implement trait for Computer
impl Desktop for Computer {
    fn cpufan(&self) {
        println!("Computer cpufan");
    }
}
```
Polymorphism with Traits
```rust
struct Sedan;
impl LandCapable for Sedan {
    /* fn drive(&self) {
      println!("Sedan Driving");
    }*/
}

struct SUV;
impl LandCapable for SUV {
/*    fn drive(&self) {
        println!("SUV driving");
    }*/
}

trait LandCapable {
    //This will print if drive() not exists in impl Sedan
   fn drive(&self) {
        println!("Default drive");
   }
}

trait WaterCapable {
    //This will print if float() not exists in impl SUV
   fn float(&self) {
        println!("Default float");
   }
}
                //This is called Super Traits
trait Amphibious: WaterCapable + LandCapable {}
struct Hovercraft;
impl Amphibious for Hovercraft {}
impl LandCapable for Hovercraft {}
impl WaterCapable for Hovercraft {}

fn driving_sedan(vehicle: &Sedan){
    vehicle.drive();
}
                        //We can also use "&impl LandCapable"
fn driving_suv(vehicle: &dyn LandCapable) {
   vehicle.drive();
}

fn traverse_frozen_lake(vehicle: &impl Amphibious){
    vehicle.drive();
    vehicle.float();
}

fn main(){
    let hc = Hovercraft;
    traverse_frozen_lake(&hc);
    let sedan = Sedan;
    let suv = SUV;
    //sedan.drive();
    driving_sedan(&sedan);
    driving_suv(&suv);
}
```
### Enum (Enumerations) 
- enum is collection of value in one type.
- Allow to define type that can be one in possible values called Variants.
```rust
enum Message {
    Quit,
    Move {x: i32, y:i32},
    Write(String)
}
fn process_message(msg: Message) {
    match msg {
        Message::Quit => {
            println!("Quit message received");
        }
        Message::Move { x, y } => {
            println!("Move message: x = {}, y = {}", x, y);
        }
        Message::Write(text) => {
            println!("Write message: {}", text);
        }
    }
}
fn main() {
    let message1 = Message::Move { x: 10, y: 20 };
    let message2 = Message::Write(String::from("Hello, world!"));
    process_message(message1); //Output: Move message: x = 10, y = 20
    process_message(message2); //Output: Write message: Hello, world!
}
```
### Lifetime
- Lifetime is how long the variable lives. 
- It is mainly use for references, to ensure they are valid to the duration of their use.
- Commonly used in function and struct
```rust
//Do Not Work
//fn returns_reference(msg: &'static str) -> &'static str { //Returning a borrowed value will not work
fn returns_reference<'a>(msg: &'a str) -> &'a str {         //Returning a borrowed value will not work
    let my_string = String::from("I am a string");
    &my_string //Borrowed from local variable ( let my_string = ""). 
               //&my_string only lives inside this function.
               //We cannot return a reference/borrowed to a local variable.
}
//Working
fn return_string() -> String {
     let my_string = String::from("I am a string");
     my_string
}
fn main() {
   println!("{}",return_string());//Output: I am a string
   println!("{}",returns_reference("Testing")); //Will not work
}
```
### Array, Vector and HashMap
Array
```rust
fn main() {
    let numbersOne: [i32; 5] = [1, 2, 3, 4, 5]; //let numbersOne: [Data Type; Array Size] = [];
    println!("{:?}", numbersOne); //Output: [1, 2, 3, 4, 5]
    let mut numbersTwo: [i32; 5] = [1, 2, 3, 4, 5];
    numbersTwo[2] = 8;  //Updating the Value in index 2
    println!("{:?}", numbersTwo); //Output: [1, 2, 8, 4, 5]
}
```
Vector
```rust
fn main() {
  let mut fruits = vec!["one", "two", "three"];
  fruits[0] = "four";
  println!("Get index 0: {}", fruits[0]); //Get index 0: four
  fruits.push("five");
  println!("Add five: {:?}", fruits); //Add five: ["four", "two", "three", "five"]
  fruits.pop();
  println!("Remove last: {:?}", fruits); //Remove last: ["four", "two", "three"]
  fruits.insert(1, "five");
  println!("Update index 1: {:?}", fruits); //Update index 1: ["four", "five", "two", "three"]
  fruits.remove(3);
  println!("Remove index 3: {:?}", fruits); //Remove index 3: ["four", "five", "two"]
  let length = fruits.len();
  println!("Length: {}", length); //Length: 3
  for fr in &fruits {
      println!("{}",fr); //four 
                         //five 
                         //two
  }
}
```
HashMap
```rust
use std::collections::HashMap;

fn main() {
  let mut numbers = HashMap::new();
  let num: &str = "3";
 
  numbers.insert("One", "1");
  numbers.insert("Two", "Two Val");
  numbers.insert("Three", num);
  numbers.insert("Four", "4");
  println!("{:?}", numbers);  //Output: {"Four": "4", "One": "1", "Three": "3", "Two": "Two Val"}
  if let Some(numbers) = numbers.get("Three") {
    println!("The Number: {}", numbers);  //Output: The Number: 3
  } else {
    println!("Number not exist.");
  }
}
```
### Result and Options
- Result<T, E> represents success with the value Ok(Value) and failure with an error Type Err(E).
- We use .unwrap() to extract value from Option (Some() and None) and Result (Ok() or Err()).
```rust
use std::error::Error;

fn main(){
    let bar_val = bar();
    println!("Count: {}", bar_val.unwrap()); //We use unwrap to extract the value
    //Output: Count: 1111111115
}
fn foo() -> Result<i32, Box<dyn Error>> {
    Ok(1111111111) //Ok() is a Variant from enum Result
                   //Result have two variant Ok() and Err()            
}
//fn bar() -> Result<i32, Error> { //Error: doesn't have a size known at compile-time
fn bar() -> Result<i32, Box<dyn Error>> { //We use Box<T> to store data in the heap rather than stack
    let a = foo()?;
    Ok(a + 4) //Ok() is a Variants from enum Result
}
```
Result<T, E> is equivalent to Result<Ok(Value), Err(Type)>
```rust
fn addition(val1: i32, val2: i32) -> Result<i32, String>{
    let result: i32 = val1 + val2;
    if result != 0 {
        Ok(result) //return i32 value
    } else {
        Err("No result".to_string()) //return String value
    }
}
fn main() {
    let print_val = addition(34, 65);
    println!("Result: {}",print_val.unwrap()); //.unwrap() to get the value inside Ok()
    //Output: Result: 99
}
```
If no value we can use an empty () in the Result 
```rust
fn test_function() -> Result<(), String> {
    if true {
        Err("Error".to_string())
    } else {
        Ok(())
    }
}
fn main(){
    let test = test_function();
    println!("{}",test.unwrap_err()); //.unwrap_err() to get value inside Err()
    //Output: Error
}
```
Option<T> - generic enum that presents optional value. Presence of value Some(Value) and absence None - No value.
```rust
fn main(){
    let bar_val = bar();
    println!("Count: {}", bar_val.unwrap()); //We use unwrap to extract the value
    //Output: Count: 1111111115
}
fn foo() -> Option<i32> {
    Some(1111111111) //Some is a Variant from Option Enum thats why we use Option
}
fn bar() -> Option<i32> {
    let a = foo()?;
    Some(a + 4) //Some is a Variant from Option Enum thats why we use Option
}
```
### Tuple
```rust
fn main(){
    let tuple_val = (true, 34);
    let (bool_param, inte_param) = get_tuple(tuple_val); //get tuple and destruct
    println!("{:?}",bool_param);
}
fn get_tuple(p: (bool, i32)) -> (bool, i32){
    let (bol, inte) = p; //destruct tuple
    (bol, inte) //Return tuple
}
```
### Advanced Function and Closure
Advanced Function (Like callback in javascript)
```rust
fn main(){
    let answer:i32 = do_twice(add_one, 5); //call the ( fn add_one ) and set the 5 argument
                                           //This work like a Callback in javascript
    println!("Answer: {}", answer);
}
fn add_one(x: i32) -> i32{
    x + 1
}
//Using function parameter to define function
/* fn do_twice(f: fn(i32) -> i32, arg: i32) -> i32 {
     f(arg) + f(arg) //Call fn add_one() two times
 } */
//Using Generic to define function
fn do_twice<T>(f: T, arg: i32) ->i32 where T: Fn(i32) -> i32{
    f(arg) + f(arg) //Call fn add_one() two times
}
```
Closure (Like anonymous function in javascript)
- capture variables in the surrounding scope. 
- Closure access variables and use variables outside of its body without needing to pass it as arguments. 
- Closure in rust defined using pair of bars "| |".
```rust
fn main() {
   let add_one = |x| x + 1;     //In javascript (x) => x + 1;
   println!("{}", add_one(5));  // Output: 6
}
```
```rust
fn main(){
   let x: i32 = 34;
   let add_one = || x + 1; //In javascript () => x + 1;
   println!("{}", add_one());  // Output: 35
}
```
```rust
fn main() {
 let data = "Testing";
 let closure = move || println!("Data: {}", data); //The ( move ) keyword capture the data variable by value
 closure(); //Output: Data: Testing
}
```
```rust
fn main() {
    //fn create_fn() -> impl FnMut() {
    fn create_fn() -> impl Fn() {
        let text = "Fn".to_owned();
        move || println!("This is a: {text}") //The ( move ) keyword capture the text variable by value
    }
    //let mut fn_plain = create_fn();
    let fn_plain = create_fn();
    fn_plain();
}
```
```rust
//Usually Closure use in thread
let data = vec![1, 2, 3];

std::thread::spawn(move || {
    println!("captured {data:?} by value") //The ( move ) keyword capture the data variable by value
}).join().unwrap();
```
### Module (mod)
- mod use to include rust codes in a rust.rs file.
```rust
//my_module.rs
mod my_module { //We can name the module to my_module
    pub const MAX_SCORE: i32 = 90;
    #[derive(Debug)] //Allow us to use "{:?}" debugging on Enum
    pub enum MyEnum {
        VariantA{x: i32, y: i32},
        VariantB(String)
    }
    pub struct MyStruct { //Publicly accessible struct
        pub field: i32
    }
    pub trait MyTrait {  //Publicly accessible trait
        fn my_function(&self);
    }
    impl MyTrait for MyStruct {
        fn my_function(&self) {
            println!("My struct function: {}", self.field);
        }
    }
    pub fn MyFunction(){
      println!("This is my function.");
    }
}
//main.rs
mod my_module; //Include the my_module.rs
use my_module::{MyStruct, MyTrait, MyEnum}; //Access the struct, trait and enum

fn main() {
    let my_struct = MyStruct { field: 10 };
    let resa = MyEnum::VariantA {x:4, y:5};
    my_struct.my_method();   //Output: MyStruct's method: 10
    println!("{:?}", resa);  //Output: VariantA { x: 4, y: 5 }
    my_module::MyFunction(); //Calling here the function. //Output: This is my function.
    println!("Max score: {}", my_module::MAX_SCORE); //Output: Max score: 90
}
//Run the rust and Create a crate name
//$rustc main.rs --crate-name run_module
//./run_module
```                       
### Error Handling
- match - handle different cases of success and and error.
```rust
fn main() {
   let result: Result<i32, String> = Ok(34);
   match result {
      Ok(result)=>println!("Number found:{} ", result),
      Err(_)=> println!("Number not found")
    }
}
```
- if let - provide concise way to handle specific variant or an enum.
```rust
fn main() {
   let test: Option<i32> = Some(32);
   if let Some(result) = test {
      println!("{}", result);  //Output: 32
   } else {
       //We cannot access the result variable here.
       //println!("Not working: {}", result);// Not working
       println!("Doesn't match!");
   }
}
```
- ( _ ) underscore will ignore unused variable.
```rust
fn main() {
   let y: u32 = 34;
   let x: u32 = 35;
   api_calls(y, x);
}
fn api_calls(p:u32, _s:u32) { //We use underscore to ignore unused variable s
   println!("{}", p);
}
```
- ? propagate error up to call stack. This is like debugging "{:?}" in println!("{:?}", result);
```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let result = some_operation()?;
    println!("Result: {}", result); //Using "{:?}" will have same result
    Ok(())
}
fn some_operation() -> Result<i32, Box<dyn std::error::Error>> {
    let value = some_other_operation()?;
    Ok(value + 1)
}
fn some_other_operation() -> Result<i32, Box<dyn std::error::Error>> {
    // Simulate an operation that might fail
    Err(Box::new(std::io::Error::new(
        std::io::ErrorKind::Other,
        "Something went wrong",
    )))
}
```
- .unwrap()
```rust
let some_value: Option<i32> = Some(5);
let unwrapped_value = some_value.unwrap(); // Returns 5

let none_value: Option<i32> = None;
// let unwrapped_none = none_value.unwrap(); // This would panic

let result_ok: Result<i32, &str> = Ok(10);
let unwrapped_ok = result_ok.unwrap(); // Returns 10

let result_err: Result<i32, &str> = Err("Something went wrong");
// let unwrapped_err = result_err.unwrap(); // This would panic
```
- .unwrap_or() - provide default value if Option or Result result is None or Err.
```rust
fn main() {
    // Option Example
    let some_number: Option<i32> = Some(5);
    let x = some_number.unwrap_or(10); // x is 5
    println!("x is: {}", x);

    let none_number: Option<i32> = None;
    let y = none_number.unwrap_or(10); // y is 10
    println!("y is: {}", y);

    // Result Example
    let res_ok: Result<i32, &str> = Ok(15);
    let a = res_ok.unwrap_or(20); // a is 15
    println!("a is: {}", a);

    let res_err: Result<i32, &str> = Err("Error occurred");
    let b = res_err.unwrap_or(20); // b is 20
    println!("b is: {}", b);
}
```
- .unwrap_or_else() - provide default value if Option or Result result is None or Err.
```rust
fn main(){
   let value1: Option<i32> = Some(89);
   let result_value1 = value1.unwrap_or_else(|| 56); //Print 56 if value_one is None
   println!("{}", result_value1); //Output: 89

   let value2: Option<i32> = None;
   let result_value2 = value2.unwrap_or_else(|| {
       println!("Value is None, returning 0"); //Print if value2 is None 
       0 //Return when value2 is None
   });
   println!("{}", result_value2); //Output: 0

   let value3: Result<i32, &str> = Ok(10);
   let result_value3 = value3.unwrap_or_else(|err| {
        println!("Error: {}", err); //Print if value is Err
        0 //Return 0 if value3 is Err
    });
    println!("Output: {}", result_value3); // Output: 10

    let value4: Result<i32, &str> = Err("An error occurred");
    let result_value4 = value4.unwrap_or_else(|err| {
        println!("Error: {}", err);//Print "An error occured" if value is Err 
        0  //Return 0 if value is Err
    });
    println!("Value: {}", result_value4); // Output: 0
}
```
- .panic!() - use in test and unrecoverable error. panic!() macro is used to signal unrecoverable errors. When panic! is called, the program unwinds the stack, cleans up resources, and exits.
```rust
fn main(){
  //let result = "56".parse::<i32>();
  let result = "asdfasdf".parse::<i32>();
  let _number = result.expect("Failed to parse number"); 
  //Output: Failed to parse number
  panic!("Signal for error"); 
  //Output: Signal for error
}
```
- Result<Ok(), Err()>
- Option(Some() or None)

- [rust-try-catch-and-map-err](https://medium.com/@TechSavvyScribe/rust-try-catch-and-map-err-simplifying-error-handling-82c704a83c2d)
try - use to propagate error and can be used to any expression that return a Result.
```rust
use std::fs::File;
use std::io::Read;

fn read_file() -> Result<String, std::io::Error> {
    let mut file = File::open("sample.txt")?;
    let mut mycontents = String::new();
    file.read_to_string(&mut mycontents)?;
    Ok(mycontents)
}
```
catch! - allow to handle and recover from error.
```rust
fn do_division(x: i32, y: i32) -> Result<i32, String> {
    catch! {
        let result = x / y;
        if y == 0 {
            Err("Can't divide by zero".into())
        } else {
            Ok(result)
        }
    }
}
```
map_err - Transform error types into different types. It is use to provide custom error.
```rust
use std::fs::File;
use std::io::Read;

fn read_file() -> Result<String, String> {
    let mut file = File::open("sample.txt").map_err(|err| format!("Error opening file: {}", err))?;
    let mut contents = String::new();
    file.read_to_string(&mut contents).map_err(|err| format!("Error reading file: {}", err))?;
    Ok(contents)
}
```
### [Generics (<T, U>)](https://doc.rust-lang.org/rust-by-example/generics.html)

Vector
```rust
let num = vec![10, 45, 5, 8];
num.contains(&5);  //check if vec contains 5
num.remove(3);     //remove index 3
num.get(2);        //get value of index 2
num.push(7);       //add value 7
num[3];            //get value index 3
```
Implement
```rust
struct GenVal<T> {
    gen_val: T,
}
impl <T> GenVal <T> {
 fn value(&self) -> &T {
        &self.gen_val
    }
}
let y = GenVal { gen_val: 3ikl2 };
y.value();
```
```rust
struct Val {
    val: f64,
}
impl Val {
    fn value(&self) -> &f64 {
        &self.val
    }
}
let x = Val { val: 3.0 };
x.value();
```
```rust
fn foo<T>(arg: T) { ... }
struct SingleGen<T>(T)
let _char: SingleGen<char> = SingleGen('a');
```
### Memory Management
```
Stack - Faster than Heap. 
      - Box::new() stored in stack
Heap  - Slower than Stack. 
      - Where the value of the Box::new(Value_Here_Stored_in_Heap) stored
```
Box::new(value_stored_on_heap);
- We can use Box if we experience an error about Unknown Size
- We can transfer ownership of large data without copying for performance improvement.
```rust
//We get Unknown Size so we use Box<>
fn main() -> Result<(), Box<dyn std::error::Error>> { }

//Accessing the value of Box
fn main() {
    let my_number = 5;
    let my_box = Box::new(my_number); // Box stores 5 on the heap
    let number_from_box = *my_box;   // Dereference to get the value

    println!("Original number: {}", my_number);
    println!("Number from box: {}", number_from_box);
}

//Transfer data without copying
// Example: Passing ownership of a boxed vector
fn process_data(data: Box<[i32]>) {
    // Process the data (without copying)
    for value in data.iter() {
        println!("{}", value);
    }
}
fn main() {
    let large_data: Vec<i32> = (0..1000000).collect();
    let boxed_data: Box<[i32]> = large_data.into_boxed_slice();
    process_data(boxed_data); // Ownership is transferred
}
```
Rc::new()
- Shared ownership
- Rust by default does not allow multiple ownership. Rc help you to bypass this restriction.
```rust
use std::rc::Rc;
fn main() {
    let data = Rc::new(String::from("Hello")); // Create an Rc with a string
    let data_clone1 = Rc::clone(&data); // Clone 1 the Rc
    let data_clone2 = Rc::clone(&data); // Clone 2 the Rc
    let data_clone3 = Rc::clone(&data); // Clone 3 the Rc
    println!("Original: {}, Cloned 1: {} Clone 2: {} Clone 3: {}", 
    data, 
    data_clone1, 
    data_clone2,
    data_clone3); // Both pointers point to the same string
    // When data and data_clone go out of scope, the string is deallocated
}
```
Arch::new()
- Enable shared ownership of data between multiple threads. Ensuring data is safely access and dropped when no longer needed.
- It achieve by wrapping a value on the heap and managing a reference count atomically.
```rust
use std::thread;
use std::sync::Arc;

fn main(){
let data = Arc::new(5); //Creates an Arc containing the integer 5
let data_clone = Arc::clone(&data); //Creates a new Arc pointing to the same data
let handle = thread::spawn(move || {
    println!("Thread: {:?}", *data_clone); //Access the data within the thread
});
handle.join().unwrap();
//Output: Thread: 5
}
```
- Arc with a Mutex to safely increment a shared counter from multiple threads.
- Each thread acquires the lock on the Mutex before accessing and modifying the counter, ensuring that only one thread can modify the value at a time
```rust
use std::sync::{Arc, Mutex};
use std::thread;
fn main() {
    let data = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..5 {
        let data_clone = Arc::clone(&data);
        let handle = thread::spawn(move || {
            let mut num = data_clone.lock().unwrap();
            *num += 1;
            println!("Thread: {}", *num);
        });
        handles.push(handle);
    }
    for handle in handles {
        handle.join().unwrap();
    }
    println!("Final value: {}", *data.lock().unwrap());
}
```
Mutex::new()
- Short for Mutual Exclusion
- protect shared data from concurrent access
- ensure only one thread can access particular resource 
- prevent race condition and data corruption
```rust
  use std::sync::Mutex;
    struct MyData {
        value: i32,
    }
    fn process_data(mutex: &Mutex<MyData>) {
        if let Ok(guard) = mutex.lock() { //
            if guard.value > 10 {
                println!("Guard Value: {}", guard.value);
                println!("Value is greater than 10");
            }
            // `guard` is dropped here at the end of the `if` block
            // .lock() is automatically released when out of scope
            // We can also use drop(guard) to release the lock(). We need this when we need to release the guard before out of scope.
            //drop(guard);
        }
    }
    fn main() {
        let mutex = Mutex::new(MyData { value: 15 });
        process_data(&mutex);
    }
```
```rust
use std::sync::{Arc, Mutex};
use std::thread;
fn main() {
    let counter = Arc::new(Mutex::new(0)); // Shared counter
    let mut handles = vec![];
    for _ in 0..10 {
        let counter_clone = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter_clone.lock().unwrap(); //.lock() this aquire Mutex. 
                                                         //.lock() Block current thread until the lock is available.
                                                         //.lock() return MutexGuard w/c provide access to protected data.
            *num += 1;
        });
        handles.push(handle);
    }
    for handle in handles {
        handle.join().unwrap();
    }
    println!("Result: {}", *counter.lock().unwrap()); //Result: 10
}
```
### Converting Primitive Types
- as use to convert primitive types and pointer 
```rust
#![allow(unused)]
fn main() { 
    let testOneString = String::from("Testing");
    //let testOneString = "Testing" as String; //Not Working required to use String::from()
    let testTwoString = "Testing".to_string();
    assert_eq!(testOneString, testTwoString);
    let thing1: u8 = 89.0 as u8;
    assert_eq!('B' as u32, 66);
    assert_eq!(thing1 as char, 'Y');
    let thing2: f32 = thing1 as f32 + 10.5;
    assert_eq!(true as u8 + thing2 as u8, 100);
}
```
### Send and Sync

[day10-read-rust-atomics-and-locks-trait-send-and-sync-ec8691a41bee](https://chengr4.medium.com/day10-read-rust-atomics-and-locks-trait-send-and-sync-ec8691a41bee)

### Notes
```
* Vector are changeable value while Array are fixed values
* By default Rust is immutable
* Data type for double quote string “” is &str (string)
* Data type for “”.to_string() is String while single quote is for char ‘ ’
* Use underscore for ( _ ) unused variable. i.e. let _a = “”;
* Use .clone() or .to_owned() to take ownership of value
* To call function inside module or crate use ::
    * crate::module::functions etc.  
* To call chaining use dot .
* Lifetime means how long the value will live. This is used for References ( & ).
* Using ( ‘ ) for Lifetime i.e. ( &‘a str ) or ( &‘static str ) and <‘a>
* println!(“:?”) is print debug in rust.
* ( ! ) use to identify the macro in rust. i.e. println!(“”) or json!()
* We do not need ( ; ) when we return the value in a function.
* ( ? ) is an analog of try! macro use for 
* Result<Ok(Value Type), Err(String Type)>  have variants Ok() and Err()
* Option<Value Type> have variants Some() and None
* We use .unwrap() to extract the value from Result variant Ok() and Option variant Some()
* .unwrap_err() extract value from Result variant Err()
    * fn test()-> Option<i32> { Some(43) } fn main( println!(“{}”,test().unwrap()); )
* Reference or Borrowing ( & ) use to read the value of the variable.
* Dereference ( * ) access the actual value in the memory of the variable. We can use this to update the Reference value.
* Mutable Reference ( &mut ), allow to read the value and modify the value.
* Mutable ( mut ), allow to modify the value.
* Calling a function in impl City {} like: let test = City {}; test.testFunction(); need a parameter self in fn testFunction(self) {}

```
[Programiz Rust](https://www.programiz.com/rust/getting-started)

[Rust By Example](https://doc.rust-lang.org/rust-by-example/)

[Rust Quick Example](https://www.koderhq.com/tutorial/rust/function/)

[Easy Rust](https://dhghomon.github.io/easy_rust/)

[Rust Blog Tutorial](https://www.djamware.com/post-sub-category/674bc15a5127914b1112d911/Rust)