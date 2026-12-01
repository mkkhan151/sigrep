# sigrep

`sigrep` is a small command-line grep-style program written in Rust as part of
learning Rust with [The Rust Programming Language](https://doc.rust-lang.org/book/)
book. It reads a text file, searches for a query string, and prints every
matching line.

## Features

- Accept a search query and file path as command-line arguments
- Read the contents of a UTF-8 text file
- Print each matching line
- Search case-insensitively when the `IGNORE_CASE` environment variable is set
- Handle missing arguments and file-reading errors
- Keep the reusable search logic in a library module

## Requirements

- Rust and Cargo (edition 2024)

No third-party dependencies are required.

## Installation

Clone the repository and build the project:

```sh
git clone https://github.com/mkkhan151/sigrep.git
cd sigrep
cargo build
```

## Usage

Run `sigrep` with a query followed by a file path. Search is case-sensitive by
default:

```sh
cargo run -- <QUERY> <FILE_PATH>
```

For example, to search `poem.txt` for the word `nobody`:

```sh
cargo run -- nobody poem.txt
```

The matching lines would be:

```text
I'm nobody! Who are you?
Are you nobody, too?
```

To search without regard to letter case, set `IGNORE_CASE` when running the
program. The variable's value does not matter; it only needs to be set.

On macOS or Linux:

```sh
IGNORE_CASE=1 cargo run -- rust poem.txt
```

In PowerShell:

```powershell
$env:IGNORE_CASE = "1"
cargo run -- rust poem.txt
```

If fewer than two arguments are provided or the file cannot be read, the
program displays an error and exits with a non-zero status.

## Project Structure

```text
.
├── Cargo.toml       # Package and dependency configuration
├── poem.txt         # Sample text file
└── src
    ├── main.rs      # CLI argument handling and application entry point
    └── lib.rs       # Search implementation
```

## Running Tests

Run the unit tests with:

```sh
cargo test
```

## Learning Goals

This project provides practice with several Rust concepts, including:

- Command-line arguments
- Structs and associated functions
- Result-based error handling
- File I/O
- Lifetimes
- Library and binary crates
- Iterators
- Unit testing
- Test-driven development

## License

This project is for educational purposes.