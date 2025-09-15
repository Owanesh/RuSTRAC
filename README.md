# RuSTRAC [![Fuzz](https://github.com/Jacarte/RuSTRAC/actions/workflows/fuzz_lite.yml/badge.svg)](https://github.com/Jacarte/RuSTRAC/actions/workflows/fuzz_lite.yml) [![CI](https://github.com/Jacarte/RuSTRAC/actions/workflows/ci.yml/badge.svg)](https://github.com/Jacarte/RuSTRAC/actions/workflows/ci.yml) [![Build Assets](https://github.com/Jacarte/RuSTRAC/actions/workflows/ci_build.yml/badge.svg)](https://github.com/Jacarte/RuSTRAC/actions/workflows/ci_build.yml)

Reimplementation of STRAC in Rust.

## How to use it

### Quickstart

You can either **download a prebuilt binary** from the [release page](https://github.com/Jacarte/RuSTRAC/releases) and run it directly, or build from source.

#### Option 1: Download prebuilt binary

1. Go to the [Releases](https://github.com/Jacarte/RuSTRAC/releases) page.
2. Download the binary for your platform.
3. Run it:
	```sh
	./dtw-tools --help
	```

#### Option 2: Build from source

Clone the repository and build the project:

```sh
git clone https://github.com/Jacarte/RuSTRAC.git
cd RuSTRAC
cargo build --release
```

Run the CLI tool to see available commands:

```sh
./target/release/dtw-tools --help
```

Align two example traces (replace with your files):

```sh
./target/release/dtw-tools dtw --input1 trace1.txt --input2 trace2.txt --output result.txt
```

For development or quick testing:

```sh
cargo run --bin dtw-tools -- --help
```

## Compiling and testing

- Run `cargo test -p dtw` for testing.
- Run `cargo bench -p dtw` for benching the different implementations.
- Run `cargo build` for compiling.
- Run `cargo build --target=wasm32-wasi` to create a Wasm-WASI binary with the DTW implementations.

## Roadmap

- [x] Traditional DTW
- [x] Processing of generic files using endline as the separator between trace tokens
- [x] Memoized DTW
- [x] CLI tool
- [x] Generic discrete cost function
- [ ] Wavefront implementation for SIMD
- [x] Generic tokens separator
- [x] Generic token filter
- [x] FastDTW
- [x] Export alignment
- [x] Writing the trace in a custom bin file for faster reading.
- [x] Clippy and fmt in CI
- [ ] SIMD target superoptimization.
- [ ] Automatic package deploy in cargo
- [ ] Doc generation
- [ ] Errorify ?

## Goals:

- To be faster than STRAC.
- CLI fully compilable to Wasm. Then we could use the argo Wasm integration to escalate pairwise comparison.
- File mapped memory to compare. Therefore, larger files.
