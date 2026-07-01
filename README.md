# minesweeper-rs

A port of [robmikh/Minesweeper](https://github.com/robmikh/Minesweeper) using [windows-rs](https://github.com/microsoft/windows-rs).

## Requirements

Running this sample requires Windows build 1803 (v10.0.17134.0) or newer and a Rust toolchain that can build the Windows desktop target. The repository pins the toolchain channel in `rust-toolchain.toml`, and CI runs the same basic checks on `windows-latest`.

## Running

To compile and run the game from a Windows developer shell:

```console
cargo run --release
```

For debugging board generation, enable the optional `show-mines` feature declared in `Cargo.toml`:

```console
cargo run --release --features show-mines
```

## Validation

Before sending changes, run the same checks used by the GitHub Actions workflow:

```console
cargo test --all
cargo fmt --all -- --check
```

The workflow also sets `RUSTFLAGS=-Dwarnings`, so warning-free builds are expected.

![minesweeper-opt2](https://user-images.githubusercontent.com/7089228/80656536-45ac2c80-8a36-11ea-8521-ab40fc922ce1.gif)
