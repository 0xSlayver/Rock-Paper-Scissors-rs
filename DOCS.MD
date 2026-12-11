# Rust Language Guide (Based on `rusty`)

This document explains the Rust language features, standard library (`std`) concepts, and external crate usage found in this project, using examples directly from `src/main.rs` and `Cargo.toml`.

---

## 1. The Standard Library (`std`) & `use` Statements

Rust comes with a standard library called `std` that provides core types, I/O, collections, and utilities.

### Importing from `std`
```rust
use std::io;
```
- Rust automatically brings a small set of essentials into every file (called the **prelude**—things like `String`, `Option`, `Some`, `None`, `println!`).
- Anything outside the prelude, like terminal input/output (`std::io`), must be brought into scope with `use`.
- `use std::io;` lets you write `io::stdin()` instead of `std::io::stdin()`.

### Reading Terminal Input with `std::io`
```rust
let mut input = String::new();
io::stdin()
    .read_line(&mut input)
    .expect("Failed to read line");
```
- `io::stdin()` returns a handle to the standard input stream (the keyboard/terminal).
- `.read_line(&mut input)` reads a line of text and appends it to `input` (including the trailing newline `\n` or `\r\n`).
- `read_line` returns a `Result<usize, io::Error>`—an enum representing either success (`Ok`) or failure (`Err`).
- `.expect("Failed to read line")` unwraps the `Result`: if it's `Ok`, it continues; if it's `Err`, the program panics (crashes) with your message.

### Scoped `use` Inside a Function
```rust
fn judge(player: Move, computer: Move) -> Outcome {
    use Move::{Paper, Rock, Scissors};
    // ...
}
```
You can also put `use` inside a function block. Here, it brings `Move`'s variants directly into `judge`'s scope so you can write `Rock` instead of `Move::Rock` in every pattern.

---

## 2. Variables, Mutability, and Strings

### `let` vs `let mut`
In Rust, variables are **immutable by default**. Once assigned, they cannot be changed unless you opt in with `mut`:

```rust
let mut wins = 0;      // mutable: incremented later with `wins += 1;`
let computer = random_move(); // immutable: never reassigned
```
Making immutability the default helps prevent accidental state changes and makes code easier to reason about.

### `String` vs `&str`
Rust has two main string types, and both appear in this project:

- **`String`** (owned, growable, heap-allocated):
  ```rust
  let mut input = String::new();
  ```
  Used when you need to own or modify text—like reading user input into a buffer.
- **`&str`** (a "string slice"—a borrowed, read-only view into string data):
  ```rust
  fn parse_move(text: &str) -> Option<Move>
  ```
  String literals like `"rock"` or `"quit"` also have type `&'static str`. Accepting `&str` in a function parameter is idiomatic because it can accept both string literals and `&String` (via automatic *deref coercion*, as seen in `parse_move(&input)`).

### Borrowing (`&` and `&mut`)
- `&input` creates an **immutable reference** (borrows `input` for reading without taking ownership).
- `&mut input` creates a **mutable reference** (borrows `input` so `read_line` can write into it).
- Rust enforces that you can have either multiple `&` readers OR one `&mut` writer at a time, preventing data races.

### Useful String Methods Used
- `.trim()` — removes leading/trailing whitespace (crucial because `read_line` keeps the `\n` when the user presses Enter).
- `.eq_ignore_ascii_case("quit")` — case-insensitive comparison without allocating a new `String`.
- `.to_lowercase()` — returns a new lowercase `String`.
- `.as_str()` — converts a `String` into a `&str` so it can be matched against string literals like `"rock"`.

---

## 3. Enums (`enum`)

An `enum` (enumeration) defines a type by listing all of its possible variants:

```rust
enum Move {
    Rock,
    Paper,
    Scissors,
}

enum Outcome {
    Win,
    Lose,
    Draw,
}
```

Why use enums instead of strings (`"rock"`) or numbers (`0`, `1`, `2`)?
- **Type safety**: You can't accidentally pass `"rck"` or `99` to `judge()`.
- **Exhaustiveness**: The compiler knows every possible variant of `Move` and `Outcome` and will warn/error if you forget to handle one in a `match`.

### Built-in `Option<T>` Enum
```rust
fn parse_move(text: &str) -> Option<Move> {
    match text.trim().to_lowercase().as_str() {
        "rock" | "r" => Some(Move::Rock),
        // ...
        _ => None,
    }
}
```
Rust doesn't have `null`. Instead, it uses `Option<T>`, a standard enum with two variants:
- `Some(value)` — a value is present.
- `None` — no value is present (e.g., the user typed something invalid).

---

## 4. `#[derive(Debug, Clone, Copy, PartialEq)]`

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
enum Move {
    Rock,
    Paper,
    Scissors,
}
```

`#[derive(...)]` is an **attribute** that tells the Rust compiler to automatically generate implementations of common **traits** (similar to interfaces in other languages) for your type.

| Trait | What it enables | Where it's used in your project |
| :--- | :--- | :--- |
| **`Debug`** | Formatting with `{:?}` for debugging/printing | `println!("Computer Chose {computer:?}");` |
| **`Clone`** | Explicit duplication via `.clone()` | Required as a supertrait by `Copy` |
| **`Copy`** | Implicit, cheap bitwise copying instead of moving ownership | Passing `player` and `computer` into `judge(player, computer)` without consuming them |
| **`PartialEq`** | Equality comparisons with `==` and `!=` | `(a, b) if a == b => Outcome::Draw` in `judge()` |

### Why `Copy` matters
Normally in Rust, passing a value to a function **moves** ownership into that function, making the original variable unusable afterward. Types that only contain simple data (like `Move`, which has no heap allocations) can derive `Copy` (along with `Clone`). When a type is `Copy`, assigning or passing it to a function duplicates the value automatically.

---

## 5. Control Flow: `loop`, `break`, and `continue`

### `loop`
```rust
loop {
    // runs forever until `break`
}
```
`loop` creates an unconditional infinite loop—idiomatic in Rust for game loops or event loops where the exit condition happens partway through the body.

### `break`
```rust
if input.trim().eq_ignore_ascii_case("quit") {
    break;
}
```
`break` immediately exits the `loop`, jumping to the line after it (`println!("Final Score: ...")`).

### `continue`
```rust
let player = match parse_move(&input) {
    Some(m) => m,
    None => {
        println!("I did not understand that. Try Again..");
        continue;
    }
};
```
`continue` skips the rest of the current iteration and jumps straight back to the top of the `loop` to ask the user again.

---

## 6. Pattern Matching (`match`)

`match` compares a value against a series of patterns and executes the first matching arm. Rust **requires `match` to be exhaustive**—every possible value must be covered.

### `match` as an Expression
In Rust, `match` returns a value, so you can assign its result directly to a variable or return it from a function:

```rust
let player = match parse_move(&input) {
    Some(m) => m,
    None => {
        println!("I did not understand that. Try Again..");
        continue;
    }
};
```
*(Because `continue` never produces a value—its type is `!`, the "never" type—Rust allows it in the `None` arm even though `Some(m)` evaluates to a `Move`.)*

### Wildcard Pattern (`_`)
```rust
match rand::random_range(0..3) {
    0 => Move::Rock,
    1 => Move::Paper,
    _ => Move::Scissors,
}
```
`_` is a catch-all pattern that matches anything not matched by earlier arms (here, `2`, or any other integer since the compiler checks exhaustiveness over all integers).

### Or-Patterns (`|`)
```rust
"rock" | "r" => Some(Move::Rock),
```
The `|` operator lets multiple patterns share the same arm.

### Tuple Matching & Match Guards
```rust
match (player, computer) {
    (Rock, Scissors) | (Paper, Rock) | (Scissors, Paper) => Outcome::Win,
    (a, b) if a == b => Outcome::Draw,
    _ => Outcome::Lose,
}
```
- **Tuple matching**: `(player, computer)` pairs two values together so you can match on both at once.
- **Match guard (`if a == b`)**: An extra boolean condition attached to a pattern. `(a, b)` binds both values, and the arm only matches if `a == b` is true (which works because `Move` derives `PartialEq`).

---

## 7. Functions & Implicit Returns

```rust
fn parse_move(text: &str) -> Option<Move> {
    match text.trim().to_lowercase().as_str() {
        "rock" | "r" => Some(Move::Rock),
        "paper" | "p" => Some(Move::Paper),
        "scissors" | "s" => Some(Move::Scissors),
        _ => None,
    }
}
```
- `-> Option<Move>` declares the return type.
- In Rust, the **last expression** in a function body (without a trailing semicolon `;`) is automatically returned—no `return` keyword needed. Adding a `;` turns an expression into a statement that evaluates to `()` (unit).

---

## 8. Macros (`println!`) & String Formatting

- The `!` in `println!` means it is a **macro**, not a regular function. Macros expand at compile time, which allows `println!` to accept a variable number of arguments and validate format strings at compile time.
- **Inline format arguments**:
  ```rust
  println!("Final Score: {wins} Wins - {losses} Losess - {draws} Draws.");
  ```
  Variables in scope can be placed directly inside `{}` in the format string.
- **Debug formatting (`:?`)**:
  ```rust
  println!("Computer Chose {computer:?}");
  ```
  `{computer:?}` uses the `Debug` trait (which `Move` derived) to print the variant name (`Rock`, `Paper`, or `Scissors`).

---

## 9. Crates, `Cargo.toml`, and `rand`

### `Cargo.toml`
```toml
[package]
name = "rusty"
version = "0.1.0"
edition = "2024"

[dependencies]
rand = "0.10.5"
```
- **Crate**: Rust's term for a library or binary package.
- **`edition = "2024"`**: Selects the Rust edition (sets language/syntax rules without breaking older crates).
- **`[dependencies]`**: Lists external crates from [crates.io](https://crates.io). Cargo downloads and compiles `rand` automatically.

### Using `rand` and Ranges (`0..3`)
```rust
fn random_move() -> Move {
    match rand::random_range(0..3) {
        0 => Move::Rock,
        1 => Move::Paper,
        _ => Move::Scissors,
    }
}
```
- `rand::random_range(0..3)` generates a random integer in the range `[0, 3)`.
- `0..3` is a **half-open range**: it includes `0` and `1` and `2`, and **excludes** `3`. (If you wanted `3` included, you would write `0..=3`.)
