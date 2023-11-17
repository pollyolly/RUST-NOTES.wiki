### Error Handling
Error handling in Rust is done using explicit control flow:

* Functions that can have errors list this in their return type,
* There are no exceptions.

### Panics
Panics trigger errors and bugs
```rust
fn main() {
    let v = vec![10, 20, 30];
    println!("v[100]: {}", v[100]);
}
```
* Panics are for unrecoverable and unexpected errors.
  * Panics are symptoms of bugs in the program.
* Use non-panicking APIs (such as Vec::get) if crashing is not acceptable.

### Catching the Stack Unwinding
By default, a panic will cause the stack to unwind. The unwinding can be caught:
```rust
use std::panic;

fn main() {
    let result = panic::catch_unwind(|| {
        "No problem here!"
    });
    println!("{result:?}");

    let result = panic::catch_unwind(|| {
        panic!("oh no!");
    });
    println!("{result:?}");
}
Output:
Ok("No problem here!")
Err(Any { .. })
```
* This can be useful in servers which should keep running even if a single request crashes.
* This does not work if panic = 'abort' is set in your Cargo.toml.

### Structured Error Handling
We already use Result enum. This is used pervasively when errors are expected as part of normal operation:
```rust
use std::fs;
use std::io::Read;

fn main() {
    let file = fs::File::open("diary.txt");
    match file {
        Ok(mut file) => {
            let mut contents = String::new();
            file.read_to_string(&mut contents);
            println!("Dear diary: {contents}");
        },
        Err(err) => {
            println!("The diary could not be opened: {err}");
        }
    }
}
```
* Like Option trait, succesful value is inside of Result. This encourage developer to extract it. 
* In cases error should not happen unwrap() and expect() can be called. This is a signal a developer intent too.
* Result trait, documentation is recommended.
### Propagating Error with ? 
The try-operator ? is used to return errors to the caller. It lets you turn the common
```rust
match some_expression {
    Ok(value) => value,
    Err(err) => return Err(err),
}
```
into the much simpler
```rust
some_expression?
```
We can use this to simplify our error handling code:
```rust
use std::{fs, io};
use std::io::Read;

fn read_username(path: &str) -> Result<String, io::Error> {
    let username_file_result = fs::File::open(path);

    //let mut username_file = username_file_result?;          //Add (?) use as a shortcut code below
    let mut username_file = match username_file_result {
        Ok(file) => file,
        Err(err) => return Err(err),
    };

    let mut username = String::new();
    match username_file.read_to_string(&mut username) {
        Ok(_) => Ok(username),
        Err(err) => Err(err),
    }
}
fn main() {
    //fs::write("config.dat", "alice").unwrap();
    let username = read_username("config.dat");
    println!("username or error: {username:?}");
}
```
* function returning Result<T, Err> can apply (?) on returning Result<AnyT, Err>.
* it cannot apply (?) on Option<AnyT>, Result<T, OtherErr> unless OhterErr implement From<Err>.
* function returning Option<T> can apply (?) on returning Option<AnyT>.
  * Convert incompatible types with Option and Result methods such as Option::ok_or, Result::ok, Result::err.

#### Converting Error Types
The effective expansion of ? is a little more complicated than previously indicated:
```rust
expression?
```
works the same as
```rust
match expression {
    Ok(value) => value,
    Err(err)  => return Err(From::from(err)), //From::from(err) //Converting error type to the type the function returning
}
```
#### Example
```rust
use std::error::Error;                                     //Implementing Error trait below
use std::fmt::{self, Display, Formatter};
use std::fs::{self, File};
use std::io::{self, Read};

#[derive(Debug)]
enum ReadUsernameError {
    IoError(io::Error),                                    
    EmptyUsername(String),
}

impl Error for ReadUsernameError {}                         //Implementing Error trait for ReadUsernameError enum
                                                            //This is a good practice with Display and Debug trait

impl Display for ReadUsernameError {
    fn fmt(&self, f: &mut Formatter) -> fmt::Result {
        match self {
            Self::IoError(e) => write!(f, "IO error: {e}"),
            Self::EmptyUsername(filename) => write!(f, "Found no username in {filename}"),
        }
    }
}
impl From<io::Error> for ReadUsernameError {
    fn from(err: io::Error) -> ReadUsernameError {
        ReadUsernameError::IoError(err)
    }
}
fn read_username(path: &str) -> Result<String, ReadUsernameError> {
    let mut username = String::with_capacity(100);
    File::open(path)?.read_to_string(&mut username)?;
    if username.is_empty() {
        return Err(ReadUsernameError::EmptyUsername(String::from(path)));
    }
    Ok(username)
}
fn main() {
    //fs::write("config.dat", "").unwrap();        //we can use fs::write to test scenarios (no file, empty file, file with username)
    let username = read_username("config.dat");    //username can be Ok(string) or Err(error)
    println!("username or error: {username:?}");
}
```
#### Deriving Error Enums
thiserror, popular way to create Error enum
```rust
use std::{fs, io};
use std::io::Read;
use thiserror::Error;                                     //thiserror, implementing Error trait

#[derive(Debug, Error)]                                   //we also need derived Error trait
enum ReadUsernameError {
    #[error("Could not read: {0}")]
    IoError(#[from] io::Error),                           //attributes #[from]
    #[error("Found no username in {0}")].                 //attributes #[error()]
    EmptyUsername(String),
}

fn read_username(path: &str) -> Result<String, ReadUsernameError> {
    let mut username = String::new();
    fs::File::open(path)?.read_to_string(&mut username)?;
    if username.is_empty() {
        return Err(ReadUsernameError::EmptyUsername(String::from(path)));
    }
    Ok(username)
}

fn main() {
    //fs::write("config.dat", "").unwrap();
    match read_username("config.dat") {
        Ok(username) => println!("Username: {username}"),
        Err(err)     => println!("Error: {err}"),
    }
}
```
#### Dynamic Error Types
Makes easy and dynamically handling error using std::error::Error.
```rust
use std::fs;
use std::io::Read;
use thiserror::Error;
use std::error::Error;

#[derive(Clone, Debug, Eq, Error, PartialEq)]                     //we need derive Error trait
#[error("Found no username in {0}")]                              //thiserror attribute #[error()]
struct EmptyUsernameError(String);                                //automatically implement Error 

fn read_username(path: &str) -> Result<String, Box<dyn Error>> {  //Dynamic Error (Box<dyn Error>
    let mut username = String::new();
    fs::File::open(path)?.read_to_string(&mut username)?;
    if username.is_empty() {
        return Err(EmptyUsernameError(String::from(path)).into());
    }
    Ok(username)
}

fn main() {
    //fs::write("config.dat", "").unwrap();
    match read_username("config.dat") {
        Ok(username) => println!("Username: {username}"),
        Err(err)     => println!("Error: {err}"),
    }
}
Output:
Error: No such file or directory (os error 2)
```
#### Adding Context to Errors
anyhow, crate can help you give contextual information to your errors.
```rust
use std::{fs, io};
use std::io::Read;
use anyhow::{Context, Result, bail};

fn read_username(path: &str) -> Result<String> {
    let mut username = String::with_capacity(100);
    fs::File::open(path)
        .with_context(|| format!("Failed to open {path}"))?
        .read_to_string(&mut username)
        .context("Failed to read")?;
    if username.is_empty() {
        bail!("Found no username in {path}");
    }
    Ok(username)
}
fn main() {
    //fs::write("config.dat", "").unwrap();
    match read_username("config.dat") {
        Ok(username) => println!("Username: {username}"),
        Err(err)     => println!("Error: {err:?}"),
    }
}
Output:
Error: Failed to open config.dat
Caused by:
    No such file or directory (os error 2)
```
* anyhow::Result<V> is a type alias for Result<V, anyhow::Error>
* anyhow::Error wrapper around Box<dyn Error>, dynamic error.