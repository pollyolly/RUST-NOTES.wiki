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
### Tasks
Rust has a task system, which is a form of lightweight threading.
```rust
/*
Cargo.toml 
[dependencies]
tokio = { version = "1", features = ["full"] }
*/
use tokio::io::{self, AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:6142").await?;
    println!("listening on port 6142");

    loop {
        let (mut socket, addr) = listener.accept().await?;

        println!("connection from {addr:?}");

        tokio::spawn(async move {
            if let Err(e) = socket.write_all(b"Who are you?\n").await {
                println!("socket error: {e:?}");
                return;
            }
            let mut buf = vec![0; 1024];
            let reply = match socket.read(&mut buf).await {
                Ok(n) => {
                    let name = std::str::from_utf8(&buf[..n]).unwrap().trim();
                    format!("Thanks for dialing in, {name}!\n")
                }
                Err(e) => {
                    println!("socket error: {e:?}");
                    return;
                }
            };
            if let Err(e) = socket.write_all(reply.as_bytes()).await {
                println!("socket error: {e:?}");
            }
        });
    }
}
```
### Async Channel
```rust
use tokio::sync::mpsc::{self, Receiver};

async fn ping_handler(mut input: Receiver<()>) {
    let mut count: usize = 0;

    while let Some(_) = input.recv().await {
        count += 1;
        println!("Received {count} pings so far.");
    }

    println!("ping_handler complete");
}

#[tokio::main]
async fn main() {
    //let (sender, receiver) = mpsc::channel(3);   
    let (sender, receiver) = mpsc::channel(32);
    let ping_handler_task = tokio::spawn(ping_handler(receiver));
    for i in 0..10 {
        sender.send(()).await.expect("Failed to send ping.");
        println!("Sent {} pings so far.", i + 1);
    }

    drop(sender);             //std::mem::drop //Removing will cause the error below: 
                                               //Playground Communication: Cannot read properties of undefined (reading 'trim')
    ping_handler_task.await.expect("Something went wrong in ping handler task.");
}
```