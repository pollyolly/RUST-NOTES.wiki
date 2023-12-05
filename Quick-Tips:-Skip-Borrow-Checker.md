Use Owned Values
```vim
#[derive(Clone, Debug)]
struct Player {
   name: String, 
   cards: Vec<Card>,
}
fn main(){
   //let player1 = Player { ...  }
   let player1 = Rc::new(Player { ... });               //Rc::new(),use smart pointer for Shared Ownership
   //add_to_game(player1.clone());                      //.clone(), use Clone if necessary
   let result = add_to_game(player1.clone()).unwrap();  //.unwrap(), use to Avoid Error Handling
}
```
Avoid Idiomatic and Lifetimes (Other Hard part of Rust)
```vim
struct Player<'a>{
   name: &'static str,
   cards: &'a [Card],
}
```
