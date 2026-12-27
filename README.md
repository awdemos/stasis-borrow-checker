# Stasis Borrow Checker

<!-- product-intro-video -->
<a href="https://github.com/awdemos/stasis-borrow-checker/releases/download/intro-video/awdemos-stasis-borrow-checker-intro.mp4"><img src="https://github.com/awdemos/stasis-borrow-checker/releases/download/intro-video/awdemos-stasis-borrow-checker-preview.gif" alt="Stasis Borrow Checker intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/stasis-borrow-checker/releases/download/intro-video/awdemos-stasis-borrow-checker-intro.mp4">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/stasis-borrow-checker/releases/download/intro-video/awdemos-stasis-borrow-checker-poster.jpg">Poster image</a></p>
<!-- /product-intro-video -->


A Rust library that parses a small subset of Rust syntax and checks ownership and borrowing rules, reporting problems such as use after move, two live mutable borrows, and moving a value that is still borrowed. The repository is named `stasis-borrow-checker`; the crate itself is published as `borrow-checker`.

## What it does

The crate parses a simplified Rust program into an AST (abstract syntax tree) and runs it through a flow-sensitive borrow checker, meaning the check follows statements in the order they appear rather than treating the whole function at once. It enforces:

- **Use after move**: reads of values that have already been moved
- **Move while borrowed**: moving a value that has an active borrow
- **Multiple mutable borrows**: two live `&mut x` on the same variable
- **Mutable and immutable overlap**: conflicts in either direction
- **Borrow after move**: taking a reference to a moved value
- **Assign while borrowed**: writing to a variable that is currently borrowed
- **Block scoping**: borrows and local variables end at `}`
- **Copy types**: types whose values are duplicated rather than moved (such as `int`, `bool`, and `()`), tracked separately from non-Copy types like strings

## Examples

Accepted:

```rust
fn main() {
    let x = "hello";
    {
        let r = &mut x;    // mutable borrow, valid inside the block
    }                       // borrow ends here
    let r2 = &x;            // OK: the mutable borrow was dropped
}
```

Rejected:

```rust
fn main() {
    let x = "hello";       // x owns the string
    let r = &x;            // immutable borrow of x
    let y = x;             // error: cannot move x while it is borrowed
}
```

## Modules

| Module | Purpose |
|---|---|
| `ast` | AST types for the simplified Rust subset |
| `parser` | Hand-written recursive descent parser (a parser that calls itself once per grammar rule) |
| `span` | Source location tracking |
| `ownership` | `OwnershipState` machine: Owned, Moved, Borrowed |
| `borrow_graph` | Tracks which borrows are currently active |
| `checker` | Core borrow checking algorithm |
| `error` | Error diagnostics |

## Grammar

Summary of what the parser accepts, not a complete specification:

```
program   ::= function*
function  ::= "fn" ident "(" params? ")" ("->" type)? block
block     ::= "{" stmt* expr? "}"
stmt      ::= "let" pat (":" type)? ("=" expr)? ";" | expr ";"
pat       ::= ident | "_"
```

The parser also handles `if`/`else`, `while`, `return`, `&` and `&mut` references, and `.clone()`.

## Prerequisites

A Rust toolchain with `cargo` and `rustc` on your `PATH`, recent enough to support the 2024 edition declared in `Cargo.toml`.

## Run

```bash
cargo run --example demo    # runs examples/demo.rs, which exercises each rule
cargo test                  # runs the test suite in tests/borrow_checker_tests.rs
```

To use the checker from your own Rust code, start from `examples/demo.rs`, which shows how the library is driven end to end.

## Contributing

See `AGENTS.md` at the repository root for project guidance.

## License

See the `LICENSE` file at the repository root.
