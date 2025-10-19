<a href="https://hydro.run"><h1 align="center">
    <img src="https://raw.githubusercontent.com/hydro-project/hydro/main/docs/static/img/hydro-logo.svg" width="400" alt="Hydro Logo">
</h1></a>

<p align="center">
    <a href="https://crates.io/crates/hydro_lang"><img src="https://img.shields.io/crates/v/hydro_lang?style=flat-square&logo=rust" alt="Crates.io"></a>
    <a href="https://docs.rs/hydro_lang/"><img src="https://img.shields.io/badge/docs.rs-Hydro-blue?style=flat-square&logo=read-the-docs&logoColor=white" alt="Docs.rs"></a>
    <a href="https://github.com/hydro-project/hydro/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/hydro-project/hydro/ci.yml?branch=main&style=flat-square&logo=github" alt="CI Status"></a>
    <a href="https://github.com/hydro-project/hydro/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="License"></a>
    <a href="https://hydro.run"><img src="https://img.shields.io/badge/website-hydro.run-blue?style=flat-square" alt="Website"></a>
</p>

<p align="center">
    <b>A high-performance distributed programming framework for Rust</b>
</p>

---

## Overview

Hydro is a high-performance distributed programming framework for Rust that helps you write scalable distributed services that are **correct by construction**.
Much like Rust provides memory safety, Hydro provides [**distributed safety**](https://hydro.run/docs/hydro/correctness) through compile-time guarantees.

Hydro integrates naturally with standard Rust constructs and IDEs, providing types and programming constructs for ensuring distributed safety.
Under the covers, Hydro is powered by the **Dataflow Intermediate Representation (DFIR)**, a compiler and low-level runtime for stream processing that enables advanced dataflow techniques, automatic vectorization, and extremely low-latency execution.

### Core Capabilities

- **Advanced Dataflow Techniques**: Hybrid architecture combining compiled and scheduled dataflow layers for optimal performance
- **Automatic Vectorization**: Rust's monomorphization enables aggressive inlining and SIMD optimization
- **Distributed Safety Mechanisms**: Compile-time type checking prevents common distributed systems bugs
- **Zero-Overhead Abstractions**: Two-stage compilation produces highly optimized machine code
- **Location-Oriented Programming**: Express computation across multiple machines with clear semantics

<b>Get started today at <a href="https://hydro.run">hydro.run</a>!</b>

---

## Key Features

### 🚀 High-Performance Dataflow Engine
- **Hybrid Architecture**: Combines compiled (iterator-based) and scheduled (Timely-style) dataflow layers
- **Low Latency**: Monomorphized operators with tight control/data flow coupling
- **High Throughput**: Flexible scheduling for complex graph topologies
- **Optimized Compilation**: Release builds use LTO and aggressive optimization (`opt-level=3`, `lto="fat"`)

### 🔒 Distributed Safety
- **Type-Safe Distribution**: Prevent non-determinism from message delays, interleaving, or retries
- **Monotonicity Enforcement**: Leverages the CALM theorem for coordination-free distributed implementations
- **Lattice Types**: Built-in CRDTs with associativity, commutativity, and idempotence guarantees
- **Stream Type System**: SeqFlow, LatticeFlow, and CumuLatticeFlow enforce ordering and monotonicity requirements

### ⚡ Automatic Vectorization
- **SIMD-Ready**: Rust's type system enables automatic vectorization of dataflow operators
- **Monomorphization**: Inlines operators in sequence and eliminates dead code at compile time
- **Iterator Fusion**: Tight loops with minimal overhead for maximum throughput

### 🌐 Cloud-Native Deployment
- **Multi-Platform Support**: Native (Linux, macOS, Windows), WASM (browser/Node.js), and cloud platforms
- **Cloud Providers**: First-class support for GCP (Compute Engine), AWS (EC2), and Azure
- **Hydro Deploy**: Integrated framework for launching and managing distributed Hydro programs
- **Flexible Networking**: Automatic network configuration and service discovery

### 🧩 Rich Programming Model
- **Flow Builder API**: Intuitive arrow syntax (`->`) for composing dataflow operators
- **Location Types**: Process, Cluster, External, and Tick for clear distributed semantics
- **Live Collections**: Stream, KeyedStream, Singleton, KeyedSingleton, and Optional abstractions
- **Reactive Programming**: Cumulative state management for stateful services

---

## Installation

### Prerequisites

- **Rust**: Version 1.90.0 (automatically configured via `rust-toolchain.toml`)
- **Python**: Version 3.10 or later (for some utilities)
- **Operating System**: Linux, macOS, Windows, or WASM-compatible environment

### System Requirements

The Hydro toolchain will automatically configure the following components:

- **Rust Components**: `rustfmt`, `clippy`, `rust-src` (for compile-fail tests)
- **Targets**: `wasm32-unknown-unknown`, `x86_64-unknown-linux-musl`

### Basic Installation

Add Hydro to your Rust project by including it in your `Cargo.toml`:

```toml
[dependencies]
# High-level Hydro framework
hydro_lang = "0.10"

# Low-level DFIR runtime (if needed)
dfir_rs = "0.10"

# Lattice types for distributed state
lattices = "0.5"

# For deployment
hydro_deploy = "0.10"

# For async runtime
tokio = { version = "1.29", features = ["full"] }
```

### WASM Support (Optional)

For WASM targets, install additional tools:

```bash
# Install wasm-bindgen CLI
cargo install wasm-bindgen-cli

# Install wasm-pack
curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh
```

### Verifying Installation

Clone the repository and run tests to verify your setup:

```bash
git clone https://github.com/hydro-project/hydro.git
cd hydro
cargo test
```

---

## Quick Start

### Hello World (DFIR Low-Level API)

The simplest Hydro program using the low-level DFIR API:

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut flow = dfir_syntax! {
        source_iter(0..10) -> for_each(|n| println!("Hello {}", n));
    };
    flow.run_available_sync();
}
```

Run it:

```bash
cargo run --example example_1_simplest
```

### String Processing

Transform and print strings:

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut flow = dfir_syntax! {
        source_iter(["Hello", "World"])
            -> map(|s| s.to_uppercase())
            -> for_each(|s| println!("{}", s));
    };
    flow.run_available_sync();
}
```

### Distributed Echo Server (High-Level Hydro API)

A complete distributed service using Hydro's high-level API:

```rust
use dfir_rs::tokio_util::codec::LinesCodec;
use hydro_deploy::Deployment;
use hydro_lang::deploy::TrybuildHost;
use hydro_lang::location::NetworkHint;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut deployment = Deployment::new();
    let flow = hydro_lang::compile::builder::FlowBuilder::new();

    // Define locations
    let process = flow.process::<()>();
    let external = flow.external::<()>();

    // Create bidirectional communication channel
    let (port, input, membership, output_ref) =
        process.bidi_external_many_bytes::<_, _, LinesCodec>(
            &external,
            NetworkHint::Auto
        );

    // Implement echo logic
    output_ref.complete(input);

    // Build and deploy
    let built = flow.finalize();
    let nodes = built
        .with_default_optimize()
        .with_process(&process, TrybuildHost::new(deployment.Localhost()))
        .with_external(&external, deployment.Localhost())
        .deploy(&mut deployment);

    deployment.deploy().await?;
    let server_port = nodes.raw_port(port).server_port().await;
    deployment.start().await?;

    println!("Echo server running on port {:?}", server_port);
    tokio::signal::ctrl_c().await?;
    Ok(())
}
```

---

## Usage Examples

### Basic Dataflow Operations

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut flow = dfir_syntax! {
        // Source data
        source_iter(1..=10)
            // Filter even numbers
            -> filter(|n| n % 2 == 0)
            // Square them
            -> map(|n| n * n)
            // Sum them up
            -> fold(0, |acc, n| acc + n)
            // Print result
            -> for_each(|sum| println!("Sum of squares: {}", sum));
    };
    flow.run_available_sync();
}
```

### Multi-Process Distributed System

```rust
use hydro_deploy::Deployment;
use hydro_lang::deploy::TrybuildHost;

#[tokio::main]
async fn main() {
    let mut deployment = Deployment::new();
    let builder = hydro_lang::compile::builder::FlowBuilder::new();

    // Create multiple processes
    let p1 = builder.process();
    let p2 = builder.process();
    let external = builder.external();

    // Define distributed computation
    // ... (your distributed logic here)

    // Deploy to cloud or localhost
    let built = builder.finalize();
    let _nodes = built
        .with_default_optimize()
        .with_process(&p1, TrybuildHost::new(deployment.Localhost()))
        .with_process(&p2, TrybuildHost::new(deployment.Localhost()))
        .with_external(&external, deployment.Localhost())
        .deploy(&mut deployment);

    deployment.deploy().await.unwrap();
    deployment.start().await.unwrap();
}
```

### Cloud Deployment (GCP)

```rust
use std::sync::Arc;
use hydro_deploy::gcp::GcpNetwork;
use tokio::sync::RwLock;

let project = "my-gcp-project";
let network = Arc::new(RwLock::new(GcpNetwork::new(project, None)));

let host = deployment
    .GcpComputeEngineHost()
    .project(project)
    .machine_type("e2-micro")
    .image("debian-cloud/debian-11")
    .region("us-west1-a")
    .network(network.clone())
    .add();
```

### Using Lattice Types for Distributed State

```rust
use lattices::{Max, Merge};

let mut max_val = Max::new(5);
let other = Max::new(10);

// Lattice merge is associative, commutative, and idempotent
max_val.merge(other);
assert_eq!(*max_val.as_reveal_ref(), 10);
```

---

## Contributing

We welcome contributions to Hydro! This is an experimental, research-driven project with exciting opportunities for impact.

### Development Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/hydro-project/hydro.git
   cd hydro
   ```

2. **Verify your setup**:
   ```bash
   ./precheck.bash --help
   ```

### Testing Framework

Hydro uses multiple testing utilities:

- **multiplatform_test**: Run tests across platforms (test, tokio, async_std, dfir, wasm)
  ```rust
  #[multiplatform_test(tokio, wasm)]
  async fn my_test() {
      // Test code here
  }
  ```

- **hydro_test**: Utilities for cluster, distributed, and local testing
- **insta**: Snapshot testing for DFIR graph visualizations
  ```bash
  cargo install cargo-insta
  cargo insta test
  cargo insta review
  ```

- **nextest**: Fast test runner (recommended)
  ```bash
  cargo install cargo-nextest
  cargo nextest run
  ```

### Code Style

Hydro uses automated formatting and linting:

- **rustfmt**: Configured in `rustfmt.toml`
  ```bash
  cargo fmt --all
  ```

- **clippy**: Configured in `clippy.toml` with workspace lints in `Cargo.toml`
  ```bash
  cargo clippy --all-targets -- -D warnings
  ```

### Local Checks Before Submitting

Run comprehensive checks before pushing:

```bash
./precheck.bash
```

This script runs formatting, linting, and tests. Note: It automatically updates snapshots, so verify changes are expected.

### Commit Guidelines

- Follow [Conventional Commits specification](https://www.conventionalcommits.org/)
- PR titles and bodies generate changelogs
- Individual commits show code evolution during review
- Default merge strategy: Squash+Merge

Example commit message:
```
feat(hydro_lang): add support for stateful operators

- Implement state management for operators
- Add tests for stateful transformations
- Update documentation with examples

Closes #123
```

### Snapshot Testing

When modifying DFIR graph generation:

```bash
# Run tests and review snapshot changes
cargo insta test
cargo insta review

# Or auto-accept all changes
INSTA_UPDATE=always cargo test

# For trybuild error message snapshots
TRYBUILD=overwrite cargo test
```

### Pull Request Process

1. Create a feature branch: `git checkout -b feature/my-feature origin/main`
2. Make your changes following code style guidelines
3. Add tests for new functionality
4. Run `./precheck.bash` to verify all checks pass
5. Push your branch: `git push origin HEAD`
6. Open a Pull Request with a clear title and description
7. Address review feedback
8. Ensure CI passes before merging

For more detailed information, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Documentation

### Official Documentation
- **Website**: [hydro.run](https://hydro.run)
- **High-Level Hydro Docs**: [hydro.run/docs/hydro](https://hydro.run/docs/hydro/)
- **Low-Level DFIR Docs**: [hydro.run/docs/dfir](https://hydro.run/docs/dfir)
- **Hydro Deploy Docs**: [hydro.run/docs/deploy](https://hydro.run/docs/deploy)
- **Interactive Playground**: [hydro.run/docs/dfir/playground](https://hydro.run/docs/dfir/playground)

### API Documentation
- **hydro_lang**: [docs.rs/hydro_lang](https://docs.rs/hydro_lang/)
- **dfir_rs**: [docs.rs/dfir_rs](https://docs.rs/dfir_rs/)
- **lattices**: [docs.rs/lattices](https://docs.rs/lattices/)

### Research Papers
- **CIDR 2021**: [New Directions in Cloud Programming](https://hydro.run/papers/new-directions.pdf) (vision paper)
- **SIGMOD 2024**: [Optimizing Distributed Protocols with Query Rewrites](https://hydro.run/papers/david-sigmod-2024.pdf) (optimizations)
- **POPL 2025**: [Flo: a Semantic Foundation for Progressive Stream Processing](https://arxiv.org/abs/2411.08274) (formal semantics)

More research publications: [hydro.run/research](https://hydro.run/research)

---

## Architecture

Hydro's architecture consists of two main layers:

### Compiled Layer (Inner)
- Rust iterator-based execution model
- Monomorphization for tight control/data flow coupling
- Extremely low-latency execution
- Ideal for simple dataflow subgraphs

### Scheduled Layer (Outer)
- Timely-style top-down scheduling
- Handles complex graph topologies
- Flexible operator placement
- Supports backpressure and dynamic scheduling

### Hybrid Approach Benefits
- Best of both worlds: low latency + flexible scheduling
- Graphs partitioned into "compiled subtrees" connected by "handoffs"
- Handoffs are generic buffers (unbounded/bounded/blocking/lattice-merging)
- Enables both data parallelism (horizontal) and operator parallelism (vertical)

---

## Platform Support

### Native Platforms
- **Linux**: Full support with optimized performance
- **macOS**: Full support for development and testing
- **Windows**: Full support for development and testing

### WASM
- **Browser**: Run Hydro programs in web browsers
- **Node.js**: Server-side JavaScript runtime support

### Cloud Platforms
- **Google Cloud Platform**: Compute Engine deployment
- **Amazon Web Services**: EC2 instance deployment
- **Microsoft Azure**: Cloud deployment support

---

## License

Hydro is licensed under the [Apache License 2.0](LICENSE).

Copyright 2025 Hydro Contributors

---

## Community

- **GitHub**: [github.com/hydro-project/hydro](https://github.com/hydro-project/hydro)
- **Issues**: [github.com/hydro-project/hydro/issues](https://github.com/hydro-project/hydro/issues)
- **Discussions**: [github.com/hydro-project/hydro/discussions](https://github.com/hydro-project/hydro/discussions)

---

## Acknowledgments

Hydro is a research project developed by the Hydro Project team.
See [CITATION.cff](CITATION.cff) for citation information.

For release information and changelog, see [RELEASING.md](RELEASING.md).
