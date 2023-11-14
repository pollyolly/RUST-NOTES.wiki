```
* Option and Result types, use for optional values and error handling.
* String, default string use for owned data.
* Vec, a standard extensible vector.
* HashMap, hash map type with configurable hashing algorithm.
* Box, an owned pointer for heap-allocated data.
* Rc, a shared reference-counted for heap-allocated data.
```
### Option and Result
```rust
fn main() {
    let numbers = vec![10, 20, 30];
    let first: Option<&i8> = numbers.first();
    println!("first: {first:?}");

    let arr: Result<[i8; 3], Vec<i8>> = numbers.try_into();   //Result, is the standard to implement error handling
                                                              //.try_into() convert Vec into fix array size
                                                              //Result::Ok if right-size Result::Err if not
    println!("arr: {arr:?}");
}
Output:
first: Some(10)
arr: Ok([10, 20, 30])
```
### String
String, standard heap-allocated growable UTF8 string builder
```rust
fn main() {
    let mut s1 = String::new();                                          //return new empty string
    s1.push_str("Hello");
    println!("s1: len = {}, capacity = {}", s1.len(), s1.capacity());    //.capacity()

    let mut s2 = String::with_capacity(s1.len() + 1);                    //String::with_capacity(), use this if you know how much data to 
                                                                         //push in a String
    s2.push_str(&s1);
    s2.push('!');
    println!("s2: len = {}, capacity = {}", s2.len(), s2.capacity());    //.len() return size of string in bytes (not lenght of chars)

    let s3 = String::from("🇨🇭");
    println!("s3: len = {}, number of chars = {}", s3.len(),
             s3.chars().count());                                        //String::chars(), return iterator actual characters
                                                                  /* Indexing a String:
                                                                     - To character s3.chars().nth(i).unwrap() where (i) is in-bound, 
                                                                        out-of-bounds
                                                                     - To as substring s3[0..4], where that slice is on character 
                                                                       boundaries or not.
                                                                   */
}
Output:
s1: len = 5, capacity = 8
s2: len = 6, capacity = 6
s3: len = 8, number of chars = 2
```
### Vec
Vec, resizable heap-allocated buffer
```rust
fn main() {
    let mut v1 = Vec::new();                                           //Vec, type allocation along with String and Hashmap
    v1.push(42);
    println!("v1: len = {}, capacity = {}", v1.len(), v1.capacity());

    let mut v2 = Vec::with_capacity(v1.len() + 1);
    v2.extend(v1.iter());
    v2.push(9999);
    println!("v2: len = {}, capacity = {}", v2.len(), v2.capacity());

    // Canonical macro to initialize a vector with elements.
    let mut v3 = vec![0, 0, 1, 2, 3, 4];

    // Retain only the even elements.
    v3.retain(|x| x % 2 == 0);
    println!("{v3:?}");

    // Remove consecutive duplicates.
    v3.dedup();
    println!("{v3:?}");
}
```
### HashMap
Standard hash map with protection against HashDoS attacks:
```rust
use std::collections::HashMap;

fn main() {
    let mut page_counts = HashMap::new();
    page_counts.insert("Adventures of Huckleberry Finn".to_string(), 207);
    page_counts.insert("Grimms' Fairy Tales".to_string(), 751);
    page_counts.insert("Pride and Prejudice".to_string(), 303);

    if !page_counts.contains_key("Les Misérables") {
        println!("We know about {} books, but not Les Misérables.",
                 page_counts.len());
    }

    for book in ["Pride and Prejudice", "Alice's Adventure in Wonderland"] {
        match page_counts.get(book) {
            Some(count) => println!("{book}: {count} pages"),
            None => println!("{book} is unknown.")
        }
    }

    // Use the .entry() method to insert a value if nothing is found.
    for book in ["Pride and Prejudice", "Alice's Adventure in Wonderland"] {
        let page_count: &mut i32 = page_counts.entry(book.to_string()).or_insert(0);
        *page_count += 1;
    }

    println!("{page_counts:#?}");
}
```
```rust
 //If the book inside of HashMap if not return an alternative value
 let pc1 = page_counts
      .get("Harry Potter and the Sorcerer's Stone")
      .unwrap_or(&336);
 //Insert alternative value in HashMap if book not found
  let pc2 = page_counts
      .entry("The Hunger Games".to_string())
      .or_insert(374);
```
### Box
Box, is an owned pointer to data on the heap.
```rust
fn main() {
    let five = Box::new(5);      //Box implements Deref<Target = T>
                                 //If you want to transfer ownership of large amount of data
                                 //to avoid copying large data on Stack,
                                 //instead store data on the heap in a Box (only the pointer is moved)
    println!("five: {}", *five);
    //println!("five: {}", five); //We can remove (*), thanks to implements Deref
    
}
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/box-new.png" height="150" />

#### Box Recursive Data Structure
```rust
#[derive(Debug)]
enum List<T> {
    Cons(T, Box<List<T>>),
    Nil,
}
fn main() {
    let list: List<i32> = List::Cons(1, Box::new(   //Problem: if List embeded in a List (List would be infinite size)
    List::Cons(2, Box::new(List::Nil))));           //Solution: use Box, it points the next element of the List in the heap
                                                                Box only has same size as a regular pointer
    println!("{list:?}");
Output:
Cons(1, Cons(2, Nil))
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/box-recursive.png" height="150"/>

#### Niche Optimization
Box, cannot be empty, so the pointer always valid and non-null. This allow compiler to optimize memory layout.
```rust
#[derive(Debug)]
enum List<T> {
    Cons(T, Box<List<T>>),
    Nil,
}
fn main() {
    let list: List<i32> = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
    println!("{list:?}");
}
Output:
Cons(1, Cons(2, Nil))
```
<img src="https://github.com/pollyolly/RUST-NOTES/blob/main/images/niche-optimization.png" height="150"/>

### RC
```rust
use std::rc::Rc;

fn main() {
    let mut a = Rc::new(10);
    let mut b = Rc::clone(&a);

    println!("a: {a}");
    println!("b: {b}");
}
Output:
a: 10
b: 10
```
```
* Rc, counts ensure contained value is valid.
* Rc::clone, is cheap, create pointer in same location.
* make_mut, clone inner value and return mutable reference.
* Rc::strong_count, check reference count.
* Rc::downgrade, gives weak reference-counted.
```
### Cell and RefCell
Cell and RefCell implements what Rust calls interior mutability: mutation of values in an immutable context.
```rust
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug, Default)]
struct Node {
    value: i64,
    children: Vec<Rc<RefCell<Node>>>,
}

impl Node {
    fn new(value: i64) -> Rc<RefCell<Node>> {
        Rc::new(RefCell::new(Node { value, ..Node::default() }))
    }

    fn sum(&self) -> i64 {
        self.value + self.children.iter().map(|c| c.borrow().sum()).sum::<i64>()
    }
}

fn main() {
    let root = Node::new(1);
    root.borrow_mut().children.push(Node::new(5));
    let subtree = Node::new(10);
    subtree.borrow_mut().children.push(Node::new(11));
    subtree.borrow_mut().children.push(Node::new(12));
    root.borrow_mut().children.push(subtree);

    println!("graph: {root:#?}");
    println!("graph sum: {}", root.borrow().sum());
}
```
### Modules
impl, create namespace functions to a type. similarly, mod makes namespace for types and functions.
```rust
//Modules define organization, scope, and are the focus of this section.
mod foo {
    pub fn do_something() {
        println!("In the foo module");
    }
}
mod bar {
    pub fn do_something() {
        println!("In the bar module");
    }
}
fn main() {
    foo::do_something();
    bar::do_something();
}
```
#### Visibility
```rust
mod outer {
    fn private() {                    //private function 
        println!("outer::private");
    }
    pub fn public() {                 //public function with (pub)
        println!("outer::public");
    }
    mod inner {
        fn private() {
            println!("outer::inner::private");
        }

        pub fn public() {
            println!("outer::inner::public");
            super::private();
        }
    }
}
fn main() {
    outer::public();
}
Output:
outer::public
```
#### Paths
```
Paths are resolved as follows:

1. As a relative path:

* foo or self::foo refers to foo in the current module,
* super::foo refers to foo in the parent module.
2. As an absolute path:

* crate::foo refers to foo in the root of the current crate,
* bar::foo refers to foo in the bar crate.
A module can bring symbols from another module into scope with use. You will typically see something like this at the top of each module:
```
```rust
use std::collections::HashSet;
use std::mem::transmute;
```
#### Filesystem Hierarchy
```rust
mod garden; //omitting module will tell rust to look to another file.
```
```
This tells rust that the garden module content is found at src/garden.rs. 
Similarly, a garden::vegetables module can be found at src/garden/vegetables.rs.
```
```
The crate root is in:

* src/lib.rs (for a library crate)
* src/main.rs (for a binary crate)
```
```rust
//Deeper nesting can use folders, even main module is a file.
src/
├── main.rs
├── top_module.rs
└── top_module/
    └── sub_module.rs
```
```rust
//The place rust will look for modules can be changed with a compiler directive:
#[path = "some/path.rs"]
mod some_module;
//This is useful, for example, if you would like to place tests for a module in a file named some_module_test.rs
```