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

### Channels
Rust channels have two parts: a Sender<T> and a Receiver<T>
```rust
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();

    tx.send(10).unwrap();
    tx.send(20).unwrap();

    println!("Received: {:?}", rx.recv());
    println!("Received: {:?}", rx.recv());

    let tx2 = tx.clone();
    tx2.send(30).unwrap();
    println!("Received: {:?}", rx.recv());
}
Output:
Received: Ok(10)
Received: Ok(20)
Received: Ok(30)
```
* mpsc stands for Multi-Producer, Single-Consumer. Sender and SyncSender implement Clone (so you can make multiple producers) but Receiver does not.
* send() and recv() return Result. If they return Err, it means the counterpart Sender or Receiver is dropped and the channel is closed.

#### Unbounded Channel
You get an unbounded and asynchronous channel with mpsc::channel():
```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let thread_id = thread::current().id();
        for i in 1..5 {
            tx.send(format!("Message {i}")).unwrap();
            println!("{thread_id:?}: sent Message {i}");
        }
        println!("{thread_id:?}: done");
    });
    thread::sleep(Duration::from_millis(100));

    for msg in rx.iter() {
        println!("Main: got {msg}");
    }
}
Output:
ThreadId(2): sent Message 1
ThreadId(2): sent Message 2
ThreadId(2): sent Message 3
ThreadId(2): sent Message 4
ThreadId(2): done
Main: got Message 1
Main: got Message 2
Main: got Message 3
Main: got Message 4
```
#### Bounded Channels
With bounded (synchronous) channels, send can block the current thread:
```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::sync_channel(3);

    thread::spawn(move || {
        let thread_id = thread::current().id();
        for i in 1..5 {
            tx.send(format!("Message {i}")).unwrap();     //send can block current thread
            println!("{thread_id:?}: Sent Message {i}");
        }
        println!("{thread_id:?}: done");
    });
    thread::sleep(Duration::from_millis(100));

    for msg in rx.iter() {
        println!("Main: Received {msg}");
    }
}
Output:
ThreadId(2): Sent Message 1
ThreadId(2): Sent Message 2
ThreadId(2): Sent Message 3
Main: Received Message 1
Main: Received Message 2
Main: Received Message 3
ThreadId(2): Sent Message 4
ThreadId(2): done
Main: Received Message 4
```
* send will abort with error returning Result trait

### Send and Sync
Rust know how to forbid access in thread using: 
Send: a type T is Send if it is safe to move a T across a thread boundary.

Sync: a type T is Sync if it is safe to move a &T across a thread boundary.
```
Send and Sync are unsafe traits.
```
Send + Sync
```
* i8, f32, bool, char, &str, …
* (T1, T2), [T; N], &[T], struct { x: T }, …
* String, Option<T>, Vec<T>, Box<T>, …
* Arc<T>: Explicitly thread-safe via atomic reference count.
* Mutex<T>: Explicitly thread-safe via internal locking.
* AtomicBool, AtomicU8, …: Uses special atomic instructions.
```
Send + !Sync
```
* mpsc::Sender<T>
* mpsc::Receiver<T>
* Cell<T>
* RefCell<T>
```
!Send + Sync 
```
* MutexGuard<T: Sync>: Uses OS level primitives which must be deallocated on the thread which created them.
```
!Send + !Sync
```
* Rc<T>: each Rc<T> has a reference to an RcBox<T>, which contains a non-atomic reference count.
* *const T, *mut T: Rust assumes raw pointers may have special concurrency considerations.
```
### Shared State
#### Arc
Arc<T> allows shared read-only access via Arc::clone:
```rust
use std::thread;
use std::sync::Arc;

fn main() {
    let v = Arc::new(vec![10, 20, 30]);
    let mut handles = Vec::new();
    for _ in 1..5 {
        let v = Arc::clone(&v);
        handles.push(thread::spawn(move || {
            let thread_id = thread::current().id();
            println!("{thread_id:?}: {v:?}");
        }));
    }
    handles.into_iter().for_each(|h| h.join().unwrap());
    println!("v: {v:?}");
}
```
* Arc stands for “Atomic Reference Counted”, a thread safe version of Rc.
* Arc<T> implements Clone whether or not T does. It implements Send and Sync if and only if T implements them both.
* Arc::clone() has the cost of atomic operations that get executed, but after that the use of the T is free.

#### Mutex
Mutex<T> ensures mutual exclusion and allows mutable access to T behind a read-only interface:
```rust
use std::sync::Mutex;

fn main() {
    let v = Mutex::new(vec![10, 20, 30]);
    println!("v: {:?}", v.lock().unwrap());

    {
        let mut guard = v.lock().unwrap();
        guard.push(40);
    }

    println!("v: {:?}", v.lock().unwrap());
}
```
#### Example Arch and Mutex
```rust
//Error 
use std::thread;
// use std::sync::{Arc, Mutex};
fn main() {
    let v = vec![10, 20, 30];
    let handle = thread::spawn(|| {
        v.push(10);
    });
    v.push(1000);             

    handle.join().unwrap();
    println!("v: {v:?}");
}
```
```rust
//Solution
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let v = Arc::new(Mutex::new(vec![10, 20, 30])); //Wrapping a Mutex in an Arc is a common pattern
                                                    // to share mutable state between threads.

    let v2 = Arc::clone(&v);
    let handle = thread::spawn(move || {            //v: Arc<_> needs to be cloned as v2 before it can be moved 
                                                    //into another thread. Note move was added to the lambda signature.
        let mut v2 = v2.lock().unwrap();
        v2.push(10);
    });

    {
        let mut v = v.lock().unwrap();
        v.push(1000);
    }

    handle.join().unwrap();

    println!("v: {v:?}");
}
```