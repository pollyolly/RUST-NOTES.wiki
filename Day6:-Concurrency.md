### Async
#### Async/Await
async block works normal async code.
```rust
use futures::executor::block_on;

async fn count_to(count: i32) {
    for i in 1..=count {
        println!("Count is: {i}!");
    }
}
async fn async_main(count: i32) {
    count_to(count).await;
}
fn main() {
    block_on(async_main(10));
}
```
#### Future
Future is a trait and it can be polled and return Poll.
```rust
use std::pin::Pin;
use std::task::Context;

pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```
* async function retunr impl Future
* Context allows a Future schedule and polled again when event occurs.
* Pin ensure Future isn't moved in memory. This is required to allow reference remain valid after .await.

#### Runtimes
Tokio
* A multi-threaded runtime for executing asynchronous code.
* An asynchronous version of the standard library.
* A large ecosystem of libraries.
```rust
use tokio::time;

async fn count_to(count: i32) {
    for i in 1..=count {
        println!("Count in task: {i}!");
        time::sleep(time::Duration::from_millis(5)).await;
    }
}

#[tokio::main]                   //tokio::main macro we can now make main async.
async fn main() { 
    tokio::spawn(count_to(10));  //spawn function creates a new, concurrent “task”.
    //count_to(10).await;        //spawn takes a Future, you don’t call .await on count_to.
    for i in 1..5 {
        println!("Main task: {i}");
        time::sleep(time::Duration::from_millis(5)).await;
    }
}
/* Note: Why does count_to not (usually) get to 10? This is an example of async cancellation. 
         tokio::spawn returns a handle which can be awaited to wait until it finishes. */
```
