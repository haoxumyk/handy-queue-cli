# handy-queue-cli

Zero-dependency logging that keeps your scripts tidy.

## Why

Built while working on a few side projects; sharing in case it is useful to someone else.

## Features

- MIT licensed
- Streams large inputs instead of loading them into memory
- Case-insensitive matching option
- Readable error messages

## Getting started

```bash
cargo install pure-watch-py
```

## Usage

```rust
$ pure-watch-py --help
$ pure-watch-py --input data.txt
$ pure-watch-py --input data.txt --verbose
```

## Roadmap

- Add a Windows-specific test matrix
- Improve error messages for common mistakes
- Support additional output formats
- Add shell completions

## License

MIT
