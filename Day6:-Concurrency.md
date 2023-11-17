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
