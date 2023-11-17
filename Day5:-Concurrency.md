### Threads
works same on other languages
```rust
use std::thread;
use std::time::Duration;

fn main() {
    thread::spawn(|| {
        for i in 1..10 {
            println!("Count in thread: {i}!");
            thread::sleep(Duration::from_millis(5));
        }
    });

    for i in 1..5 {
        println!("Main thread: {i}");
        thread::sleep(Duration::from_millis(5));
    }
}
//Notice that the thread is stopped before it reaches 10 — the main thread is not waiting.
Output:
Main thread: 1
Count in thread: 1!
Main thread: 2
Count in thread: 2!
Main thread: 3
Count in thread: 3!
Main thread: 4
Count in thread: 4!
```
* Panic payload can be unpacked using downcast_ref
* Use let handle = thread::spawn(...) and later handle.join() to wait for the thread to finish.
* Use the Result return value from handle.join() to get access to the panic payload. 

#### Scoped Thread
normal thread cannot borrow from their environment
```rust
use std::thread;

fn foo() {
    let s = String::from("Hello");
    thread::spawn(|| {
        println!("Length: {}", s.len());
    });
}

fn main() {
    foo();
}
```
how we can use scoped thread for this:
```rust
use std::thread;

fn main() {
    let s = String::from("Hello");

    thread::scope(|scope| {
        scope.spawn(|| {
            println!("Length: {}", s.len());
        });
    });
}
```
* when the thread::scope function completes, all the threads are guaranteed to be joined, so they can return borrowed data