<a href="https://hydro.run"><h1 align="center">
    <img src="https://raw.githubusercontent.com/hydro-project/hydro/main/docs/static/img/hydro-logo.svg" width="400" alt='"hf"'>
</h1></a>
<p align="center">
    <a href="https://crates.io/crates/hydro_lang"><img src="https://img.shields.io/crates/v/hydro_lang?style=flat-square&logo=rust" alt="Crates.io"></a>
    <a href="https://docs.rs/hydro_lang/"><img src="https://img.shields.io/badge/docs.rs-Hydro-blue?style=flat-square&logo=read-the-docs&logoColor=white" alt="Docs.rs"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="License"></a>
</p>

Hydro is a high-performance distributed programming framework for Rust that enables safer and more efficient distributed computing through advanced dataflow techniques, automatic vectorization, and built-in distributed safety mechanisms.

Much like Rust helps with memory safety, Hydro helps with [**distributed safety**](https://hydro.run/docs/hydro/correctness), allowing you to write scalable distributed services that are correct by construction.

Hydro integrates naturally with standard Rust constructs and IDEs, providing types and programming constructs for ensuring distributed safety.
Under the covers, Hydro is powered by the Dataflow Intermediate Representation (DFIR), a compiler and low-level runtime for stream processing that enables extremely low-latency dataflow programs through Rust's monomorphization and zero-cost abstractions.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
  - [Simple Dataflow](#simple-dataflow)
  - [Distributed Service](#distributed-service)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Testing](#testing)
- [Research](#research)
- [License](#license)

---

## Overview

Hydro is a high-level distributed programming framework designed to make distributed systems development in Rust both safer and more efficient.
It addresses the challenges of distributed computing by providing compile-time safety guarantees and runtime optimizations that prevent common distributed systems bugs.

### What is Hydro?

Hydro is built on two key components:

1. **DFIR (Dataflow Intermediate Representation)**: A low-level dataflow runtime and compiler that provides the foundation for high-performance streaming and message-driven applications.
2. **Hydro Lang**: A high-level functional programming interface built on top of DFIR that provides distributed safety guarantees and natural Rust integration.

### Purpose and Benefits

- **Distributed Safety**: Compile-time guarantees that help prevent distributed systems bugs, analogous to Rust's memory safety guarantees
- **High Performance**: Extremely low-latency dataflow execution through Rust monomorphization and zero-cost abstractions
- **Correct by Construction**: Write distributed services with correctness guarantees built into the type system
- **Natural Rust Integration**: Works seamlessly with standard Rust constructs, IDEs, and tooling
- **Advanced Dataflow**: Sophisticated dataflow techniques including reactive programming, cumulative state, and automatic vectorization
- **Research-Backed**: Built on formal semantics and proven optimization techniques from academic research

---

## Key Features

- ✅ **Distributed Safety Guarantees**: Type-level safety for distributed systems programming
- ⚡ **Ultra-Low Latency**: Dataflow execution optimized through Rust's compilation model
- 🔄 **Reactive Programming**: Built-in support for streaming and event-driven architectures
- 🛡️ **Correctness by Construction**: Compile-time verification of distributed protocols
- 🎯 **Automatic Vectorization**: Performance optimizations applied automatically
- 🧩 **Modular Architecture**: Composable abstractions from low-level DFIR to high-level Hydro Lang
- 📊 **Graph Visualization**: Built-in tools for visualizing dataflow graphs (Mermaid/DOT format)
- 🔍 **Query Rewriting**: Automatic optimization of distributed protocols
- 🧪 **Comprehensive Testing**: Snapshot testing, multiplatform support, and distributed testing utilities

---

## Prerequisites

### System Requirements

- **Rust**: Version 1.90.0 (automatically managed via `rust-toolchain.toml`)
- **Python**: Version 3.10 or later (for some repository components)
- **Node.js**: Required for WebAssembly tests (optional for basic usage)

### Required Rust Components

The following components are automatically configured in `rust-toolchain.toml`:
- `rustfmt` - Code formatting
- `clippy` - Linting
- `rust-src` - Source code for standard library

### Required Rust Targets

- `wasm32-unknown-unknown` - WebAssembly support
- `x86_64-unknown-linux-musl` - Linux musl target

---

## Installation

### Basic Setup

Hydro uses a pinned Rust version specified in `rust-toolchain.toml`.
When you clone the repository and run `cargo` commands, the correct Rust version and components will be automatically installed.

```bash
# Clone the repository
git clone https://github.com/hydro-project/hydro.git
cd hydro

# Build the project (automatically installs correct Rust version)
cargo build

# Run tests
cargo test
```

### Using Hydro in Your Project

Add Hydro to your `Cargo.toml`:

```toml
[dependencies]
hydro_lang = "0.14"  # High-level Hydro framework
dfir_rs = "0.14"     # Low-level DFIR runtime
```

Or use `cargo add`:

```bash
cargo add hydro_lang
cargo add dfir_rs
```

### WebAssembly Development (Optional)

For WebAssembly support and running Wasm tests:

```bash
# Install wasm-bindgen-cli
cargo install wasm-bindgen-cli

# Install wasm-pack
curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh
```

---

## Quick Start

### Your First Hydro Program

Create a simple dataflow program using DFIR:

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut flow = dfir_syntax! {
        source_iter(0..10) -> for_each(|n| println!("Hello {}", n));
    };
    
    flow.run_available_sync();
}
```

This creates a simple dataflow that iterates over numbers 0-9 and prints them.

---

## Usage Examples

### Simple Dataflow

Process a stream of data with transformations:

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut flow = dfir_syntax! {
        source_iter(0..10)
            -> map(|n| n * n)
            -> filter(|n| *n > 10)
            -> map(|n| n..=n+1)
            -> flatten()
            -> for_each(|n| println!("Result: {}", n));
    };

    flow.run_available_sync();
}
```

This example demonstrates:
- **Data transformation** with `map`
- **Filtering** with `filter`
- **Stream flattening** with `flatten`
- **Operator chaining** using the `->` arrow syntax

### Distributed Service

Create a distributed echo server using Hydro:

```rust
use hydro_lang::deploy::TrybuildHost;
use hydro_lang::graph::config::GraphConfig;
use hydro_lang::location::NetworkHint;
use hydro_deploy::Deployment;
use dfir_rs::tokio_util::codec::LinesCodec;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut deployment = Deployment::new();
    let flow = hydro_lang::compile::builder::FlowBuilder::new();

    let process = flow.process::<()>();
    let external = flow.external::<()>();

    let (port, input, membership, output_ref) =
        process.bidi_external_many_bytes::<_, _, LinesCodec>(
            &external, 
            NetworkHint::Auto
        );

    output_ref.complete(
        hydro_test::external_client::echo::echo_server(input, membership)
    );

    let built = flow.finalize();
    
    let nodes = built
        .with_default_optimize()
        .with_process(&process, TrybuildHost::new(deployment.Localhost()))
        .with_external(&external, deployment.Localhost())
        .deploy(&mut deployment);

    deployment.deploy().await?;
    deployment.start().await?;

    println!("Echo server running on port: {:?}", 
        nodes.raw_port(port).server_port().await);
    
    tokio::signal::ctrl_c().await?;
    Ok(())
}
```

This example shows:
- **Distributed deployment** with Hydro Deploy
- **External network connections** with bidirectional channels
- **Process optimization** with `with_default_optimize()`
- **Async execution** with Tokio runtime

For more examples, see the [`dfir_rs/examples`](dfir_rs/examples) and [`hydro_test/examples`](hydro_test/examples) directories.

---

## Project Structure

This repository is organized as a Cargo workspace containing multiple crates:

### Core Components

- **`dfir_rs`**: Main DFIR runtime package with flow syntax macros
- **`dfir_lang`**: DFIR language compiler
- **`dfir_macro`**: Procedural macros for DFIR syntax
- **`hydro_lang`**: High-level Hydro framework built on DFIR
- **`hydro_deploy`**: Framework for launching and deploying Hydro programs
- **`hydro_std`**: Standard library for Hydro
- **`hydro_test`**: Testing utilities (cluster, distributed, external_client, local)

### Supporting Libraries

- **`lattices`**: Abstract algebra library for lattice types and CRDT operations
- **`variadics`**: Emulation of variadic generics using tuple lists
- **`stageleft`**: Framework for staged programming in Rust
- **`pusherator`**: Push-based iterators for efficient dataflow
- **`multiplatform_test`**: Cross-platform testing macros
- **`sinktools`**: Utilities for working with async sinks

### Additional Directories

- **`docs/`**: Documentation website (hydro.run)
- **`benches/`**: Performance benchmarks
- **`design_docs/`**: Architecture and design documentation
- **`template/`**: Project templates for new Hydro applications

---

## Documentation

### Online Documentation

- **Website**: [https://hydro.run](https://hydro.run)
- **Hydro Framework**: [https://hydro.run/docs/hydro/](https://hydro.run/docs/hydro/)
- **DFIR Documentation**: [https://hydro.run/docs/dfir](https://hydro.run/docs/dfir)
- **Hydro Deploy**: [https://hydro.run/docs/deploy](https://hydro.run/docs/deploy)
- **API Documentation**: [https://docs.rs/hydro_lang/](https://docs.rs/hydro_lang/)
- **Interactive Playground**: [https://hydro.run/docs/dfir/playground](https://hydro.run/docs/dfir/playground)

### Building Documentation Locally

```bash
# Build the documentation website
cd docs
npm install
npm run build

# Serve documentation locally
npm run start
```

---

## Contributing

We welcome contributions to Hydro! This is an experimental, research-driven project, and your contributions can help shape the future of distributed systems programming in Rust.

### Getting Started

1. Fork the repository
2. Create a feature branch from `main`
3. Make your changes following our coding style
4. Run tests and validation checks
5. Submit a pull request

### Development Workflow

#### Feature Branches

Create feature branches for new work:

```bash
git fetch origin
git checkout -b feature/your-feature-name origin/main
git push origin HEAD
```

#### Code Style

Hydro enforces consistent code style using `rustfmt` and `clippy` with custom configurations:

**rustfmt Configuration** ([`rustfmt.toml`](rustfmt.toml)):
- Groups imports by `StdExternalCrate`
- Normalizes comments and documentation
- Uses field initialization shorthand
- Formats code in documentation comments

**clippy Configuration** ([`clippy.toml`](clippy.toml)):
- Aggressive upper-case acronym handling
- Allows breaking exported API for improvements

Format your code before submitting:

```bash
cargo fmt --all
cargo clippy --all-targets -- -D warnings
```

#### Pre-Submission Checks

Run the pre-check script before submitting pull requests:

```bash
./precheck.bash
```

This script runs formatting, linting, and tests.
Use `./precheck.bash --help` to see available options for checking specific parts of the codebase.

**Note**: `precheck.bash` automatically updates snapshot tests rather than failing.
Always review snapshot diffs to ensure they match your expectations.

#### Commit Messages

Pull request titles and descriptions must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.
These are used to automatically generate changelogs.

Examples:
- `feat: add new operator for stream joining`
- `fix: resolve race condition in deployment`
- `docs: update installation instructions`
- `chore: upgrade dependency versions`

---

## Testing

Hydro uses a comprehensive testing framework with multiple specialized tools:

### Testing Framework

#### nextest with Custom Configuration

Hydro uses [nextest](https://nexte.st/) as its test runner with custom configurations defined in [`.config/nextest.toml`](.config/nextest.toml):

- **Serial Integration Tests**: Some tests run serially to avoid conflicts (e.g., `deadlock_detector`, `two_pc_hf`, `kvs`, `kvs_replicated`)
- **Trybuild Test Groups**: Compiler error tests are grouped and prioritized for efficient execution

Run tests with nextest:

```bash
cargo install cargo-nextest
cargo nextest run
```

#### Multiplatform Testing

The [`multiplatform_test`](multiplatform_test) crate provides a macro for running tests across multiple platforms:

- **test**: Standard Rust tests
- **tokio**: Tokio async runtime tests
- **async_std**: async-std runtime tests
- **dfir**: DFIR runtime tests
- **wasm**: WebAssembly tests
- **env_logging**: Tests with logging enabled
- **env_tracing**: Tests with tracing enabled

Example usage:

```rust
use multiplatform_test::multiplatform_test;

#[multiplatform_test(test, wasm, dfir)]
fn my_test() {
    // Test runs on native, Wasm, and DFIR platforms
}
```

#### Hydro Test Utilities

The [`hydro_test`](hydro_test) crate provides utilities for testing distributed systems:

- **`cluster`**: Cluster testing utilities
- **`distributed`**: Distributed system testing helpers
- **`external_client`**: External client testing support
- **`local`**: Local testing utilities

### Snapshot Testing

Hydro uses two types of snapshot testing:

#### Insta Snapshots

[`insta`](https://insta.rs/) is used for testing DFIR graph visualizations in Mermaid and DOT formats.
Snapshots are stored in `dfir_rs/tests/snapshots`.

```bash
# Install cargo-insta
cargo install cargo-insta

# Run tests
cargo insta test

# Review and approve changes
cargo insta review
```

#### Trybuild Snapshots

[`trybuild`](https://github.com/dtolnay/trybuild) tests compiler error messages to ensure helpful diagnostics.
Test cases are in `dfir_rs/tests/compile-fail`.

Update trybuild snapshots:

```bash
TRYBUILD=overwrite cargo test
```

### Running Tests

```bash
# Run all tests
cargo test --all-targets

# Run tests with nextest
cargo nextest run

# Run tests with snapshot updates
INSTA_UPDATE=always cargo test

# Run Wasm tests (requires Node.js)
wasm-pack test --node
```

### Continuous Integration

CI runs comprehensive checks on all pull requests:
- Code formatting (`cargo fmt`)
- Linting (`cargo clippy`)
- Tests on stable and nightly Rust
- Snapshot test validation
- Documentation builds

---

## Research

Hydro is backed by academic research in distributed systems and programming languages:

### Publications

- **[New Directions in Cloud Programming](https://hydro.run/papers/new-directions.pdf)** (CIDR 2021)  
  The original vision paper introducing Hydro's approach to distributed programming

- **[Optimizing Distributed Protocols with Query Rewrites](https://hydro.run/papers/david-sigmod-2024.pdf)** (SIGMOD 2024)  
  Techniques for automatically optimizing distributed protocols through query rewriting

- **[Flo: a Semantic Foundation for Progressive Stream Processing](https://arxiv.org/abs/2411.08274)** (POPL 2025)  
  Formal semantics for Hydro's dataflow model

More publications available at [https://hydro.run/research](https://hydro.run/research)

---

## License

Hydro is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for the full license text.

```
Copyright 2025 Hydro Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

<p align="center">
    <b>Get started today at <a href="https://hydro.run">hydro.run</a>!</b>
</p>
