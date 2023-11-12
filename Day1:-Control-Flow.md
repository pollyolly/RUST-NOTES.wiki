### Control Flow
#### Blocks
```rust
fn main() {
    let x = {                    //x code block 
        let y = 10;
        println!("y: {y}");
        let z = {                //z code block
            let w = {            //w code block inside z code block
                3 + 4           //without (;) last expression will be automatically considered a return
            };
            println!("w: {w}");
            y * w
        };
        println!("z: {z}");
        z - y
    };
    println!("x: {x}");
}
Output:
y: 10
w: 7
z: 70
x: 60
```
```rust
fn double(x: i32) -> i32 {     //expecting i32 integer
    x + x                      //last expression without (;) automatically a return
}

fn main() {
    println!("double: {}", double(7));
}
Output:
double: 14
```
#### If expression
```rust
fn main() {
    let mut x = 9;
    if x % 2 == 0 {
        x = x / 2;              //will return to x
    } else {
        x = 3 * x + 1           //no semicolon (;) the last expression return to (x=)
    }
    println!("x: {}", x)
}
Output:
x: 28
```
```rust
fn main() {
    let mut x = 10;
    x = if x % 2 == 0 {    //expression using if condition (x = if x % 2 == 0) x will accept 
        x / 2              //the value of last expressions (x / 2)
    } else {
        3 * x + 1          //this will also return to x 
    };
    println!("x: {}", x);
}
Output: 
x: 5
fn main() {
    let mut x = 10;
    let y: i32 = if x % 2 == 0 {    //expression using if condition (y = if x % 2 == 0) x will accept 
        x / 2                       //the value of last expressions (x / 2)
    } else {
        3 * x + 1                   //this will also return to y 
    };
    println!("y: {}", y);
}
```
#### For Loops
```rust
fn main() {
    let v = vec![10, 20, 30];       //Other implementation: let mut v =

    for x in v {                    //Other implementation: for x in v.iter_mut()
        println!("x: {x}");
    }
    for i in (0..10).step_by(2) {  //.step_by(2) iteration that skip other element (i.e by 2)
                                   //(0..10) iteration from 0 to 10
        println!("i: {i}");
    }
}
```
#### While Loop
```rust
//Works similar to other languages
fn main() {
    let mut x = 10;
    let mut y: i32 = 0;
    while y != 5 {
        x = if x % 2 == 0 {    //after if expression will return result to x
            x / 2              //no semicolon (;) automatically return to x
        } else {
            3 * x + 1          //no semicolorn (;) automatically return to x 
        };
        println!("y: {y}");
        y+=1;                  //increment by 1 //we cannot use y++
    }
    println!("Result x: {x}");
}
Output:
y: 0
y: 1
y: 2
y: 3
y: 4
Result x: 2
```
#### Break and Continue
```rust
//break    -exit the loop early
//continue -continue to next iteration
fn main() {
    let v = vec![10, 20, 30];
    let mut iter = v.into_iter();
    'outer: while let Some(x) = iter.next() {  //while loop will break here 
        println!("x: {x}");
        let mut i = 0;
        while i < x {
            println!("x: {x}, i: {i}");
            i += 1;
            if i == 3 {
                break 'outer;                  //Can only be used in `while`, `for`, `loop` or `{` after a label
                                               //break with label. i.e (break 'mylabel)
            }
        }
    }
}
Output:
x: 10
x: 10, i: 0
x: 10, i: 1
x: 10, i: 2
```
#### Loop Keyword
```rust
fn main() {
    let mut x = 10;
     //'outer: loop {
     loop {                   //loop keyword. provide value less infinite loop
        x = if x % 2 == 0 {
            x / 2
        } else {
            3 * x + 1
        };
        if x == 1 {
            //break 'outer;
            break;            //break the loop
        }
    }
    println!("x: {x}");
}
```
### Variables
```rust
fn main() {
    let x: i32 = 10;      //type safety by static typing (x: i32)
                          //variables are immutable by default (without mut)
    println!("x: {x}");
    // x = 20;
    // println!("x: {x}");
}
Output:
x: 10
```
#### Type Interference
```rust
fn takes_u32(x: u32) {
    println!("u32: {x}");
}
fn takes_i8(y: i8) {
    println!("i8: {y}");
}
fn main() {
    let x = 10;
    let y = 20;
    takes_u32(x);
    takes_i8(y);
    // takes_u32(y);
}
Output:
u32: 10
u32: 20
```
```rust
//Storing in a container without explicitly container type
fn main() {
    let mut v = Vec::new();
    v.push((10, false));
    v.push((20, true));
    println!("v: {v:?}");
    let vv = v.iter().collect::<std::collections::HashSet<_>>(); //storing in a collection
                                                                 //using underscore(_) as placeholder
                                                                 //collect rely on FormIterator(v.iter()) which HashSet<_> implement
    println!("vv: {vv:?}");
}
```
#### Static and Constant Variable
Constant and static for global variables that cannot be move and reallocate during execution of program.

constant
```rust
const DIGEST_SIZE: usize = 3;
const ZERO: Option<u8> = Some(42);                             //Some() null safety, if its Null return None

fn compute_digest(text: &str) -> [u8; DIGEST_SIZE] {
    let mut digest = [ZERO.unwrap_or(0); DIGEST_SIZE];        //unwrap_or(0) fallback value is 0, before unwrap_or is called   
    for (idx, &b) in text.as_bytes().iter().enumerate() {     //Convert string .as_bytes() array of 
                                                              //bytes i.e Hello [72, 101, 108, 108, 111] 
                                                              //.enumerate() generate an iteration numbers/ids
        digest[idx % DIGEST_SIZE] = digest[idx % DIGEST_SIZE].wrapping_add(b);
    }
    digest
}

fn main() {
    let digest = compute_digest("Hello");
    println!("digest: {digest:?}");
}
```
static
```rust
static BANNER: &str = "Welcome to RustOS 3.14";

fn main() {
    println!("{BANNER}");
}
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/const-static.png" height="150" />

#### Scopes and Shadowing
```rust
fn main() {
    let a = 10;
    println!("before: {a}");
    {
        let a = "hello";
        println!("inner scope: {a}");

        let a = true;
        println!("shadowed in inner scope: {a}");
    }
    println!("after: {a}");
}
Output:
before: 10
inner scope: hello
shadowed in inner scope: true
after: 10
```
### Enums
Enumeration allow to collect set of values under one type
```rust
fn generate_random_number() -> i32 {
    4 
}
#[derive(Debug)]
enum CoinFlip {
    Heads,
    Tails,
}
fn flip_coin() -> CoinFlip {
    let random_number = generate_random_number();
    if random_number % 2 == 0 {
        return CoinFlip::Heads;
    } else {
        return CoinFlip::Tails;
    }
}
fn main() {
    println!("You got: {:?}", flip_coin());
}
Output:
You got: Heads
```
#### Variant Payloads
```rust
enum WebEvent {
    PageLoad,                 // Variant without payload
    KeyPress(char),           // Tuple struct variant
    Click { x: i64, y: i64 }, // Full struct variant
}

#[rustfmt::skip]
fn inspect(event: WebEvent) {
    match event {                            //match inspect hidden discriminants in enum WebEvent {}
                                             //retrieve discriminants using std::mem::discriminant()
        WebEvent::PageLoad       => println!("page loaded"),
        WebEvent::KeyPress(c)    => println!("pressed '{c}'"),
        WebEvent::Click { x, y } => println!("clicked at x={x}, y={y}"),
    }
}

fn main() {
    let load = WebEvent::PageLoad;
    let press = WebEvent::KeyPress('x');
    let click = WebEvent::Click { x: 20, y: 80 };

    inspect(load);
    inspect(press);
    inspect(click);
}
//Note:
//WebEvent::Click { ... } is different from 
//pub struct Actions { ... } used in WebEvent::Click(Actions)
//inline cannot implement traits
```
#### Enum Sizes
Internally rust using hidden discriminants to track variants
```rust
#[repr(u32)]
enum Bar {
    A,  // 0      //0 (discriminant) varian A
    B = 10000,    //10000 (discriminant) variants B
    D,  // 10001  //10001 (discriminant) variants D
}

fn main() {
    println!("A: {}", Bar::A as u32);
    println!("B: {}", Bar::B as u32);
    println!("D: {}", Bar::D as u32);
}
```
### Novel Control Flow
```
- if let expressions
- while let expressions
- match expressions
```
#### if let Expression
execute code if matches the pattern
```rust 
fn main() {
    let arg = std::env::args().next();
    if let Some(value) = arg {
        println!("Program name: {value}");
    } else {
        println!("Missing name?");
    }
}
```
#### let-else Expression
allow to do de-structuring, if fails execute block to abort control flow (panic/return/break/continue)
```rust
fn main() {
    println!("{:?}", second_word_to_upper("foo bar"));
}
fn second_word_to_upper(s: &str) -> Option<String> { //expect Option<String> type
    let mut it = s.split(' ');
    let (Some(_), Some(item)) = (it.next(), it.next()) else {
        return None;                  //return Option<String> type
    };
    Some(item.to_uppercase())         //Option<String> type
}
Output:
Some("BAR")
```
#### while-let Expression
```rust
fn main() {
    let v = vec![10, 20, 30, 5];
    let mut iter = v.into_iter();      //return an iteration

    while let Some(x) = iter.next() {  //iter.next() this iteration call .next() function and return Option<i32> 
                                       //for Some(x) type until its done and return None
                                       //This can be replace using loop {...}
        println!("x: {x}");
    }
}
Output:
x: 10
x: 20
x: 30
x: 5
```
#### match Expression
use to match a value against one or more patterns. Its like a series of if-let expression.
```rust
fn main() {
    match std::env::args().next().as_deref() {      //std::env::args().next() return Option<String>
                                                    //use .as_deref() converting Option<String> to Option<&str>
                                                    //we can now use match{...} against &str inside Option
        Some("cat") => println!("Will do cat things"),    //Some(&str) this is the Option<&str>
        Some("ls")  => println!("Will ls some files"),
        Some("mv")  => println!("Let's move some files"),
        Some("rm")  => println!("Uh, dangerous!"),
        None        => println!("Hmm, no program name?"),
        _           => println!("Unknown program name!"),   //last expression return type is ()
    }
}
Output:
Unknown program name!
```
### Pattern Matching
match keyword match against one or more pattern from top to bottom and first match win.
```
|      as an or
..     can expand as much as it needs to be
1..=5  represents an inclusive range
_      is a wild card (match any type)
```
```rust
fn main() {
    let input = 'x';
    match input {
        'q'                   => println!("Quitting"),
        'a' | 's' | 'w' | 'd' => println!("Moving around"),
        '0'..='9'             => println!("Number input"),
        _                     => println!("Something else"),
    }
}
Output:
Something else
```
#### Sample Usage of Enum
Expression Evaluation (recursive evaluator for arithmetic expression)
```rust
/// An operation to perform on two subexpressions.
#[derive(Debug)]
enum Operation {
    Add,
    Sub,
    Mul,
    Div,
}

/// An expression, in tree form.
#[derive(Debug)]
enum Expression {
    /// An operation on two subexpressions.
    Op {
        op: Operation,
        left: Box<Expression>,
        right: Box<Expression>,
    },

    /// A literal value
    Value(i64),
}

/// The result of evaluating an expression.
#[derive(Debug, PartialEq, Eq)]
enum Res {
    /// Evaluation was successful, with the given result.
    Ok(i64),
    /// Evaluation failed, with the given error message.
    Err(String),
}
// Allow `Ok` and `Err` as shorthands for `Res::Ok` and `Res::Err`.
use Res::{Err, Ok};

fn eval(e: Expression) -> Res {
    todo!()
}

#[test]
fn test_value() {
    assert_eq!(eval(Expression::Value(19)), Ok(19));
}

#[test]
fn test_sum() {
    assert_eq!(                                        //using eval()
        eval(Expression::Op {                          //Expression { Op {...} }
            op: Operation::Add,                        //Operation { Add }
            left: Box::new(Expression::Value(10)),     //Box<Expression>
            right: Box::new(Expression::Value(20)),    //Expression { Value(i64) }
        }),
        Ok(30)
    );
}

#[test]
fn test_recursion() {
    let term1 = Expression::Op {                       //Expression { Op {...} }
        op: Operation::Mul,                            //Operation { Mul }
        left: Box::new(Expression::Value(10)),         //Box<Expression>
        right: Box::new(Expression::Value(9)),         //Expression { Value(i64) }
    };
    let term2 = Expression::Op {
        op: Operation::Mul,
        left: Box::new(Expression::Op {
            op: Operation::Sub,
            left: Box::new(Expression::Value(3)),
            right: Box::new(Expression::Value(4)),
        }),
        right: Box::new(Expression::Value(5)),
    };
    assert_eq!(
        eval(Expression::Op {
            op: Operation::Add,          //enum Operation { Add }
            left: Box::new(term1),       //Box<Expression> expecting Expression {} enum type
            right: Box::new(term2),      //Box<Expression> expecting Expression {} enum type
        }),
        Ok(85)
    );
}

#[test]
fn test_error() {
    assert_eq!(
        eval(Expression::Op {
            op: Operation::Div,
            left: Box::new(Expression::Value(99)),
            right: Box::new(Expression::Value(0)),
        }),
        Err(String::from("division by zero"))
    );
}
```