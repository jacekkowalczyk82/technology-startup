# Rust: Getting Started

A step-by-step introduction to writing, running, testing, and growing Rust programs. Work through one step at a time; you do not need to memorize everything before moving on.


## official resources 


https://rust-lang.org/learn/

https://doc.rust-lang.org/book/


https://www.google.com/url?sa=t&source=web&cd=&ved=2ahUKEwjy4fLa2s2YAxVqExAIHU5QM1cQFnoECCcQAQ&url=https%3A%2F%2Fgithub.com%2Frust-lang%2Fbook&usg=AOvVaw0AN8UppnQo0rHyE_gHzyve&opi=89978449

https://www.google.com/url?sa=t&source=web&cd=&ved=2ahUKEwjy4fLa2s2YAxVqExAIHU5QM1cQFnoECDgQAQ&url=https%3A%2F%2Fdoc.rust-lang.org%2Fbook%2F&usg=AOvVaw3SkEPVVs04-wpxmpnXjZaU&opi=89978449



## Before you start

You will need a terminal and a text editor. Commands below work in a Linux or macOS terminal. On Windows, use PowerShell or a terminal configured for your Rust installation; the Rust commands are the same.

## Part 1: Get a program running

### Step 1: Install Rust

Install Rust with `rustup`, the official Rust installer and toolchain manager. Follow the current instructions at [rustup.rs](https://rustup.rs/). On Linux or macOS, the installer can also be started with:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Open a new terminal after installation, then check that the tools are available:

```sh
rustc --version
cargo --version
```

`rustc` compiles Rust source code. Cargo manages projects and runs the compiler for you.

**Try it:** Confirm both commands print a version.

### Step 2: Create a project

In the directory where you keep projects, create a small executable application:

```sh
cargo new hello-rust
cd hello-rust
```

Cargo creates this structure:

```text
hello-rust/
├── Cargo.toml
└── src/
    └── main.rs
```

`Cargo.toml` describes the project. `src/main.rs` is the program's starting point.

**Try it:** Open the new folder in your editor and find both files.

### Step 3: Write and run your first program

Cargo creates a starter program in `src/main.rs`. Replace it with:

```rust
fn main() {
    println!("Hello, Rust!");
}
```

Run it from the project directory:

```sh
cargo run
```

`fn` starts a function definition. `main` is where an executable begins. `println!` is a macro; the `!` marks it as one. Rust statements usually end in a semicolon.

**Try it:** Change the message and run the program again.

### Step 4: Let the compiler help

Compile without running the program:

```sh
cargo check
```

When Rust reports an error, read the first error and its source location. Fix that issue, then check again. Compiler messages often include a suggested correction.

**Try it:** Remove a semicolon or misspell `println!`, run `cargo check`, then repair the error.

## Part 2: Learn the language basics

### Step 5: Variables and mutability

Rust variables are immutable unless you say otherwise:

```rust
let name = "Ada";
let mut score = 0;
score = score + 1;
println!("{name} has {score} point");
```

Use `let` to bind a value and `mut` when that binding needs to change. Prefer immutability when a value does not need to change.

**Try it:** Add an immutable `city` variable and print it.

### Step 6: Common types

Rust has familiar types such as `i32` (integer), `f64` (decimal number), `bool`, and `char`. Text is commonly stored as a string slice (`&str`) or an owned `String`.

```rust
let count: i32 = 3;
let temperature: f64 = 21.5;
let ready: bool = true;
let initial: char = 'R';
let greeting: &str = "hello";
let owned_greeting: String = String::from("hello");
```

Rust often infers a type from how a value is used, but you can write the type after a colon when it helps.

**Try it:** Create one value of each type and print them.

### Step 7: Functions

Functions make reusable pieces of work. Parameters need types, and a return type follows `->`:

```rust
fn double(number: i32) -> i32 {
    number * 2
}

fn main() {
    let result = double(4);
    println!("{result}");
}
```

The final expression in a function, without a semicolon, is its return value. `return value;` is also allowed, but is often unnecessary.

**Try it:** Write a function that adds two `i32` values.

### Step 8: Decisions and repetition

`if` is an expression, and `loop`, `while`, and `for` handle repetition:

```rust
let label = if score >= 10 { "high" } else { "low" };

for number in 1..=3 {
    println!("{number}: {label}");
}
```

`1..=3` includes both endpoints. `1..3` stops before `3`. The loop variable is created for each iteration.

**Try it:** Print the numbers from 1 through 5, labeling each as even or odd.

### Step 9: Arrays, vectors, and maps

An array has a fixed length. A `Vec` can grow. A `HashMap` stores key-value pairs.

```rust
let days = ["Mon", "Tue", "Wed"];
let mut names = vec!["Ada", "Linus"];
names.push("Grace");

use std::collections::HashMap;
let mut capitals = HashMap::new();
capitals.insert("France", "Paris");
```

Use a vector when you need a resizable sequence. A map lookup may not find a key, so its result is optional.

**Try it:** Loop over `names` and print each name.

### Step 10: Ownership, the key Rust idea

Every value has an owner. When an owned value is assigned to another variable, it may be moved; the old binding can no longer be used:

```rust
let first = String::from("hello");
let second = first;
println!("{second}");
// `first` is no longer usable here.
```

This rule helps Rust prevent invalid memory access without a garbage collector. Simple types such as integers are copied instead of moved.

**Try it:** Make a `String`, move it to another variable, and observe the compiler message if you use the original.

### Step 11: Borrowing and references

Borrow a value to use it without taking ownership. A reference is written with `&`:

```rust
fn print_length(text: &String) {
    println!("{}", text.len());
}

fn main() {
    let message = String::from("hello");
    print_length(&message);
    println!("{message}");
}
```

Use `&str` as a function parameter for read-only text when possible; it accepts both string literals and borrowed `String` values. To change borrowed data, use a mutable reference (`&mut T`). Rust permits either one mutable reference or multiple read-only references at a time, which prevents conflicting access.

**Try it:** Change `print_length` to accept `&str` and call it with both a literal and a `String`.

### Step 12: Structs and enums

Structs group related fields. Enums describe one of several possible forms:

```rust
struct User {
    name: String,
    active: bool,
}

enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}
```

Create a value with `User { name: ..., active: ... }`. Enums can carry data, which makes the set of possible cases explicit.

**Try it:** Create a `User` and print its name.

### Step 13: Match values

`match` handles each enum case. The compiler checks that all cases are covered:

```rust
enum TrafficLight {
    Red,
    Yellow,
    Green,
}

let light = TrafficLight::Green;
match light {
    TrafficLight::Red => println!("stop"),
    TrafficLight::Yellow => println!("wait"),
    TrafficLight::Green => println!("go"),
}
```

`if let` is a shorter option when you only care about one pattern.

**Try it:** Add a `Blue` variant and decide how your match should handle it.

### Step 14: Handle absence with `Option`

Rust does not use `null` for ordinary missing values. `Option<T>` is either `Some(value)` or `None`:

```rust
let maybe_number = Some(5);
match maybe_number {
    Some(number) => println!("Found {number}"),
    None => println!("Nothing found"),
}
```

Methods such as `unwrap_or` provide a default. Avoid calling `unwrap()` on values you do not know are present; it can stop the program with a panic.

**Try it:** Use `Option<i32>` and print a default value when it is `None`.

### Step 15: Handle errors with `Result`

Operations that can fail often return `Result<T, E>`: either `Ok(value)` or `Err(error)`. The `?` operator returns an error to the caller:

```rust
use std::fs;
use std::io;

fn read_notes() -> Result<String, io::Error> {
    let text = fs::read_to_string("notes.txt")?;
    Ok(text)
}
```

The caller still needs to decide what to do with the result. `?` is not a way to ignore an error; it passes it along.

**Try it:** In `main`, match on `read_notes()` and print either the text or the error.

## Part 3: Organize real projects

### Step 16: Cargo commands you will use often

Run these commands from a Cargo project directory:

```sh
cargo run       # build and run a development version
cargo check     # check types and code without a final executable
cargo build     # build a development version
cargo test      # run tests
cargo build --release  # build an optimized version
```

Build output goes under `target/`. You normally do not edit files in that directory.

**Try it:** Run `cargo check`, then `cargo run` in `hello-rust`.

### Step 17: Packages, crates, and source files

A Cargo **package** is described by `Cargo.toml` and can contain one or more **crates**. A crate is a compilation unit: usually a binary program or a library. A **module** organizes code inside a crate. These related terms are not interchangeable.

Create an executable package with `cargo new my-app`, or a library package with `cargo new --lib my-library`. An executable usually starts at `src/main.rs`; a library starts at `src/lib.rs`. Additional Rust code can live in files under `src/` and be declared as modules.

**Try it:** Create a library project and inspect its generated `src/lib.rs` and test.

### Step 18: Split code into modules

Modules keep related code together. For example, in `src/main.rs`:

```rust
mod greetings;

fn main() {
    greetings::hello();
}
```

Put this in `src/greetings.rs`:

```rust
pub fn hello() {
    println!("Hello from another file!");
}
```

`mod greetings;` declares the module and tells Rust to find its source file. `pub` makes the function accessible outside the module. Items are private by default.

**Try it:** Add a second public function to `greetings.rs` and call it.

### Step 19: Use dependencies

Dependencies are libraries your package uses. Add one under `[dependencies]` in `Cargo.toml`, using the crate's instructions. For example:

```toml
[dependencies]
rand = "0.8"
```

Then import the items you need in Rust code. Cargo downloads and builds dependencies. `Cargo.lock` records the resolved versions; commit it for applications so builds stay reproducible.

**Try it:** Add a small, well-documented crate from [crates.io](https://crates.io/) and use one of its examples.

### Step 20: Write and run tests

Unit tests can live next to the code they test. Add a test module in a source file:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn doubles_a_number() {
        assert_eq!(double(4), 8);
    }
}
```

Run tests with `cargo test`. `assert_eq!` fails the test if its two values differ. Integration tests can go in a separate `tests/` directory.

**Try it:** Add one passing test and one test that fails, run them, then fix the failing expectation.

### Step 21: Formatting, linting, and documentation

Use the standard tools to keep code readable and catch common mistakes:

```sh
cargo fmt
cargo clippy
cargo doc --open
```

`cargo fmt` formats Rust files. `cargo clippy` reports helpful lints. `cargo doc` builds documentation from Rust docs; start a documentation comment with `///` above a public item.

**Try it:** Add a `///` comment above a public function and open the generated docs.

### Step 22: Iterators and closures

An iterator processes a sequence without requiring you to manage indexes. A closure is a small anonymous function:

```rust
let numbers = vec![1, 2, 3, 4];
let doubled: Vec<i32> = numbers.iter().map(|number| number * 2).collect();
println!("{doubled:?}");
```

`map` transforms each item; `collect` builds a collection from the results. Rust can often infer the collection type, but the annotation here makes it clear.

**Try it:** Keep only even numbers using `filter` before collecting them.

### Step 23: Traits and generics

A trait describes behavior that types can share. Generics let functions work with more than one type:

```rust
trait Describe {
    fn describe(&self) -> String;
}

fn print_description<T: Describe>(value: &T) {
    println!("{}", value.describe());
}
```

A type can implement a trait with `impl Describe for MyType { ... }`. `T: Describe` says the generic type must provide that behavior. Learn these after you are comfortable with structs, enums, and references.

**Try it:** Implement `Describe` for a small struct.

### Step 24: Lifetimes, briefly

Lifetimes describe how long references remain valid. Rust usually infers them. You may see an explicit lifetime when a function returns a reference:

```rust
fn longer<'a>(left: &'a str, right: &'a str) -> &'a str {
    if left.len() >= right.len() { left } else { right }
}
```

`'a` says the returned reference cannot outlive either input reference. Lifetimes do not extend the life of data; they help the compiler check references.

**Try it:** Read the compiler's lifetime suggestion when you temporarily remove `'a` from this example.

### Step 25: Concurrency

Rust supports threads and message passing in its standard library. The ownership rules help prevent data races:

```rust
use std::thread;

let worker = thread::spawn(|| {
    println!("Hello from a thread");
});
worker.join().expect("worker thread panicked");
```

Shared mutable state needs synchronization tools such as `Mutex`. Start with threads that own their data before exploring shared state.

**Try it:** Spawn two threads, give each a different message, and join both.

## Part 4: Keep learning and ship a program

### Step 26: Async Rust

Asynchronous Rust is useful for work that waits on I/O, such as network requests. `async` functions produce futures, which need an async runtime to execute. The standard library provides the language building blocks, while runtimes such as Tokio are external dependencies.

You do not need async for every program. Learn it when your project has many concurrent I/O tasks, and follow the chosen runtime's getting-started guide.

**Try it:** Later, create a small project using the official Tokio tutorial.

### Step 27: Unsafe Rust and FFI

`unsafe` allows a small set of operations that the compiler cannot fully verify, such as dereferencing raw pointers or calling some foreign functions. It does not turn off all Rust checks. Keep unsafe code small, document the assumptions, and prefer safe library APIs.

FFI (foreign function interface) connects Rust to code written in another language. Both topics require care with memory layout and lifetimes; they are advanced subjects, not prerequisites for ordinary applications.

**Try it:** For now, find one safe Rust crate that wraps a C library rather than writing unsafe code yourself.

### Step 28: Build and share

For a local optimized build, run `cargo build --release`; the executable is placed under `target/release/`. To share a command-line application, you can publish a package to crates.io or distribute a built executable for the target operating system.

Check your project's license, dependencies, target platform, and release instructions before distributing it. A binary built for one operating system or processor may not run on another.

**Try it:** Build `hello-rust` in release mode and run the resulting executable.

### Step 29: A small project to tie it together

Make a command-line notes program that can add a note and list saved notes. Build it in small increments:

1. Read command-line arguments with `std::env::args`.
2. Store notes in a `Vec<String>` and print them.
3. Move the note operations into a module.
4. Return `Result` from file-reading and file-writing functions.
5. Add tests for the parsing or note logic.
6. Use a dependency only if the standard library does not meet a real need.

Start with in-memory notes; add file persistence only after the simple version works.

## Where to go next

- The [Rust Book](https://doc.rust-lang.org/book/) is the main guided course.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) teaches through runnable examples.
- The [standard library documentation](https://doc.rust-lang.org/std/) explains built-in APIs.
- [crates.io](https://crates.io/) is the Rust package registry.

When you get stuck, reduce the code to a small example, run `cargo check`, and read the complete compiler message. Learning ownership and borrowing takes practice; small compiler experiments are part of the process.