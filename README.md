<a href="https://hydro.run"><h1 align="center">
    <img src="https://raw.githubusercontent.com/hydro-project/hydro/main/docs/static/img/hydro-logo.svg" width="400" alt='"hf"'>
</h1></a>
<p align="center">
    <a href="https://crates.io/crates/hydro_lang"><img src="https://img.shields.io/crates/v/hydro_lang?style=flat-square&logo=rust" alt="Crates.io"></a>
    <a href="https://docs.rs/hydro_lang/"><img src="https://img.shields.io/badge/docs.rs-Hydro-blue?style=flat-square&logo=read-the-docs&logoColor=white" alt="Docs.rs"></a>
    <a href="https://github.com/hydro-project/hydro"><img src="https://img.shields.io/github/license/hydro-project/hydro?style=flat-square" alt="License"></a>
</p>

Hydro is a high-performance distributed programming framework for Rust that enables safer and more efficient distributed computing.
Hydro helps you quickly write scalable distributed services that are correct by construction.
Much like Rust helps with memory safety, Hydro helps with [**distributed safety**](https://hydro.run/docs/hydro/correctness).

Hydro integrates naturally with standard Rust constructs and IDEs, providing types and programming constructs for ensuring distributed safety.
Under the covers, Hydro is powered by the **Dataflow Intermediate Representation (DFIR)**, a compiler and low-level runtime for stream processing that provides:

- **Advanced Dataflow Techniques**: Hybrid two-layer architecture combining compiled (iterator-based, monomorphized) and scheduled (timely-style dataflow) execution for optimal performance and flexibility
- **Automatic Vectorization**: Extreme low-latency execution through Rust monomorphization, inlining operators and removing dead code automatically
- **Built-in Distributed Safety Mechanisms**: Lattice-based state management ensuring monotonicity and automatic convergence without coordination overhead

<b>Get started today at <a href="https://hydro.run">hydro.run</a>!</b>

## Table of Contents

- [Key Features](#key-features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [Architecture](#architecture)
- [Contributing](#contributing)
- [Documentation and Resources](#documentation-and-resources)
- [License](#license)

## Key Features

### 🛡️ Distributed Safety
Hydro provides compile-time guarantees for distributed systems, helping you avoid common pitfalls like race conditions, message ordering issues, and coordination bugs.

### ⚡ High Performance
- **Monomorphization**: Leverages Rust's type system for automatic inlining and dead code elimination
- **Zero-copy streaming**: Efficient data processing with minimal overhead
- **Low-latency execution**: Optimized dataflow scheduling for real-time applications

### 🔄 Dataflow Programming
Express complex distributed computations as intuitive dataflow graphs with automatic optimization and parallelization.

### 🌐 Flexible Deployment
Deploy to localhost, Google Cloud Platform (GCP), AWS, or hybrid configurations with the same codebase using [Hydro Deploy](https://hydro.run/docs/deploy).

### 📊 Lattice-Based State
Built-in support for CRDTs (Conflict-free Replicated Data Types) through ergonomic lattice abstractions that guarantee convergence without coordination.

### 🔍 Visualization and Debugging
Generate Mermaid and DOT graph visualizations of your dataflow programs for debugging and optimization.

## Installation

### Prerequisites

- **Rust**: Hydro requires Rust. Install from [rustup.rs](https://rustup.rs/)
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```

- **Rust Toolchain**: Hydro uses Rust edition 2024 with a pinned nightly version (automatically handled via `rust-toolchain.toml`)

### Add Hydro to Your Project

Add Hydro to your `Cargo.toml`:

```toml
[dependencies]
hydro_lang = "0.14.0"
hydro_deploy = "0.14.0"  # For deployment features
hydro_std = "0.14.0"     # For standard distributed patterns
tokio = { version = "1", features = ["full"] }
```

### Create a New Hydro Project

You can also create a new Hydro project using cargo:

```bash
cargo new my_hydro_app
cd my_hydro_app
```

Then add the dependencies above to your `Cargo.toml`.

### Development Dependencies (Optional)

For testing and development:

```bash
# For snapshot testing
cargo install cargo-insta

# For WASM support (optional)
cargo install wasm-bindgen-cli
curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh
```

## Quick Start

Here's a simple example to get you started with Hydro:

```rust
use hydro_lang::prelude::*;
use hydro_deploy::Deployment;

#[tokio::main]
async fn main() {
    let mut deployment = Deployment::new();
    
    let flow = hydro_lang::compile::builder::FlowBuilder::new();
    let process = flow.process();
    
    // Define your dataflow
    process
        .source_iter(q!(0..10))
        .for_each(q!(|n| println!("Number: {}", n)));
    
    // Deploy and run
    let _nodes = flow
        .with_process(&process, deployment.Localhost())
        .deploy(&mut deployment);
    
    deployment.run_ctrl_c().await.unwrap();
}
```

Run your program:

```bash
cargo run
```

## Usage Examples

### Basic Dataflow Processing

```rust
use hydro_lang::prelude::*;

pub fn basic_dataflow(process: &Process) {
    process
        .source_iter(q!(0..10))
        .map(q!(|x| x * 2))
        .filter(q!(|x| x % 3 == 0))
        .for_each(q!(|n| println!("Result: {}", n)));
}
```

### Distributed Cluster Processing

```rust
use hydro_lang::prelude::*;

pub struct Leader {}
pub struct Worker {}

pub fn distributed_processing<'a>(
    leader: &Process<'a, Leader>,
    workers: &Cluster<'a, Worker>
) {
    leader
        .source_iter(q!(0..100))
        // Distribute work across cluster
        .round_robin_bincode(workers, nondet!())
        // Process on workers
        .map(q!(|n| n * 2))
        .inspect(q!(|n| println!("Worker processed: {}", n)))
        // Send results back to leader
        .send_bincode(leader)
        .values()
        .assume_ordering(nondet!())
        .for_each(q!(|n| println!("Leader received: {}", n)));
}
```

### Deploying to a Cluster

```rust
use hydro_deploy::Deployment;
use hydro_lang::compile::builder::FlowBuilder;

#[tokio::main]
async fn main() {
    let mut deployment = Deployment::new();
    let localhost = deployment.Localhost();
    
    let flow = FlowBuilder::new();
    let leader = flow.process();
    let workers = flow.cluster();
    
    // Define your distributed application
    distributed_processing(&leader, &workers);
    
    // Deploy with 1 leader and 4 workers
    let _nodes = flow
        .with_process(&leader, localhost.clone())
        .with_cluster(&workers, vec![localhost.clone(); 4])
        .deploy(&mut deployment);
    
    deployment.deploy().await.unwrap();
    deployment.start().await.unwrap();
    
    // Wait for completion
    tokio::signal::ctrl_c().await.unwrap();
}
```

### Using Lattices for Distributed State

```rust
use hydro_lang::prelude::*;
use lattices::set_union::SetUnionHashSet;

pub fn lattice_example(process: &Process) {
    // SetUnion lattice automatically handles conflicts
    let state = process
        .source_iter(q!(vec![1, 2, 3]))
        .fold::<SetUnionHashSet<i32>>(
            q!(|| SetUnionHashSet::default()),
            q!(|set, elem| {
                set.merge(SetUnionHashSet::new_from([elem]));
            })
        );
    
    state.for_each(q!(|s| println!("Set: {:?}", s)));
}
```

For more examples, check the [`template`](template/), [`hydro_test/examples`](hydro_test/examples), and documentation at [hydro.run/docs](https://hydro.run/docs).

## Architecture

Hydro's architecture is built on several key innovations that work together to provide high-performance, safe distributed computing:

### Two-Layer Dataflow System

Hydro employs a hybrid architecture with two layers:

1. **Compiled Layer (Inner)**: Iterator-based, monomorphized code that leverages Rust's type system for:
   - Automatic inlining of operators
   - Dead code elimination
   - Zero-cost abstractions
   - Compile-time optimizations

2. **Scheduled Layer (Outer)**: Timely-style dataflow system providing:
   - Dynamic graph scheduling
   - Top-down execution model
   - Flexible operator composition
   - Runtime adaptability

This dual-layer approach balances the extreme performance of compiled code with the flexibility of dynamic dataflow scheduling.

### Dataflow Intermediate Representation (DFIR)

DFIR is the core compiler and runtime that powers Hydro:

- **Embeddable Flow Syntax**: Write dataflow programs directly in Rust with natural syntax integration
- **Reactive Programming Model**: Event-driven computation with cumulative state management
- **Stream Processing**: Efficient handling of unbounded data streams
- **Graph Optimization**: Automatic optimization passes before execution

The main DFIR package (`dfir_rs`) provides the runtime, while `dfir_macro` and `dfir_lang` provide the flow syntax macros that compile to efficient Rust code.

### Automatic Vectorization

Hydro achieves high performance through aggressive automatic vectorization:

- **Monomorphization**: Rust's generic type system generates specialized code for each concrete type
- **Inline Expansion**: Operator functions are inlined at compile time, eliminating function call overhead
- **SIMD Opportunities**: Optimized code patterns enable automatic SIMD vectorization by LLVM
- **Memory Layout Optimization**: Efficient data structures that minimize cache misses

### Distributed Safety Mechanisms

Hydro ensures correctness in distributed systems through several mechanisms:

#### Monotonicity and Lattices

Based on the CALM theorem, Hydro makes monotonic operations the default:

- **Lattice Types**: All distributed state is represented as lattices (via the `lattices` crate)
- **Automatic Convergence**: Lattice-based state converges automatically regardless of message order or duplication
- **No Coordination Overhead**: Monotonic operations require no coordination between nodes
- **CRDT Support**: Built-in Conflict-free Replicated Data Types (SetUnion, MapUnion, Max/Min, etc.)

#### Type-Safe Distribution

- **Location Types**: Compile-time tracking of where data resides (`Process`, `Cluster`, etc.)
- **Explicit Communication**: Clear distinction between local and distributed operations
- **Serialization Safety**: Automatic handling of serialization boundaries with type checking

#### Non-Determinism Tracking

Hydro explicitly tracks sources of non-determinism:

- **`nondet!()` Macro**: Mark intentionally non-deterministic operations
- **Ordering Assumptions**: Explicit `assume_ordering()` for operations that don't require deterministic order
- **Replay Safety**: Clear boundaries for operations that affect reproducibility

### Component Overview

The Hydro monorepo includes several key components:

- **`hydro_lang`**: High-level Hydro API with ergonomic abstractions
- **`dfir_rs`**: Core DFIR runtime and dataflow execution engine
- **`hydro_deploy`**: Deployment framework for multi-cloud and hybrid environments
- **`hydro_std`**: Standard library of distributed patterns (quorum, request-response, etc.)
- **`lattices`**: Abstract algebra library for lattice types and CRDTs
- **`stageleft`**: Staged programming framework enabling metaprogramming
- **`hydro_test`**: Testing utilities and integration test examples

For deeper technical details, see:
- [Hydro Architecture Documentation](https://hydro.run/docs/hydro/)
- [DFIR Documentation](https://hydro.run/docs/dfir)
- [Research Papers](https://hydro.run/research)

## Contributing

We welcome contributions to Hydro! Whether you're fixing bugs, adding features, improving documentation, or sharing ideas, your input is valuable.

### Development Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/hydro-project/hydro.git
   cd hydro
   ```

2. **Install Dependencies**:
   - Rust (handled automatically via `rust-toolchain.toml`)
   - Python 3.10+ (for some tooling)
   - Node.js and WASM tools (optional, for WASM tests)

3. **Run Tests**:
   ```bash
   cargo test --all-targets
   ```

4. **Run Local Checks**:
   ```bash
   ./precheck.bash
   ```
   This runs format checks, lints, and tests. Use `./precheck.bash --help` for options.

### Code Style and Quality

Hydro maintains high code quality standards using:

- **Formatting**: [`rustfmt.toml`](rustfmt.toml) defines custom Rust formatting rules
  - Imports grouped by `StdExternalCrate` with `Module` granularity
  - Field init shorthand and try shorthand enabled
  - Code formatting in doc comments enabled

- **Linting**: [`clippy.toml`](clippy.toml) configures custom linting rules
  - Aggressive upper-case acronyms checking
  - Workspace-level lints for safety and code quality (see [`Cargo.toml`](Cargo.toml))

- **Testing**: Rust's built-in testing with custom extensions
  - Configuration in [`.config/nextest.toml`](.config/nextest.toml) for parallel test execution
  - Serial integration tests for distributed components
  - Custom testing utilities in [`multiplatform_test/src/lib.rs`](multiplatform_test/src/lib.rs) for cross-platform tests
  - Hydro-specific test helpers in [`hydro_test/src/lib.rs`](hydro_test/src/lib.rs)

Run format and lint checks:
```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
```

### Snapshot Testing

Hydro uses snapshot testing to track changes in generated code and graphs:

- **[`insta`](https://insta.rs/)**: For general snapshot testing (Mermaid/DOT visualizations)
- **[`trybuild`](https://github.com/dtolnay/trybuild)**: For compile-fail error message testing

Install and use:
```bash
cargo install cargo-insta
cargo insta test
cargo insta review
```

### Submitting Changes

1. Fork the repository and create a feature branch
2. Make your changes following the code style guidelines
3. Add tests for new functionality
4. Run `./precheck.bash` to ensure all checks pass
5. Submit a pull request with a clear description

Pull requests should follow the [Conventional Commits](https://www.conventionalcommits.org/) specification for titles and descriptions.

For detailed contribution guidelines, see [**CONTRIBUTING.md**](CONTRIBUTING.md).

## Documentation and Resources

### Official Documentation

- **Main Website**: [hydro.run](https://hydro.run)
- **Hydro Framework Guide**: [hydro.run/docs/hydro/](https://hydro.run/docs/hydro/)
- **DFIR Documentation**: [hydro.run/docs/dfir](https://hydro.run/docs/dfir)
- **Hydro Deploy Guide**: [hydro.run/docs/deploy](https://hydro.run/docs/deploy)
- **API Documentation**: [docs.rs/hydro_lang/](https://docs.rs/hydro_lang/)
- **Interactive Playground**: [hydro.run/docs/dfir/playground](https://hydro.run/docs/dfir/playground)

### Research Publications

Hydro is backed by cutting-edge research in distributed systems and programming languages:

- **[New Directions in Cloud Programming](https://hydro.run/papers/new-directions.pdf)** (CIDR 2021) - The original Hydro vision paper
- **[Optimizing Distributed Protocols with Query Rewrites](https://hydro.run/papers/david-sigmod-2024.pdf)** (SIGMOD 2024) - Query optimization for distributed systems
- **[Flo: a Semantic Foundation for Progressive Stream Processing](https://arxiv.org/abs/2411.08274)** (POPL 2025) - Formal semantics for stream processing
- **[Hydroflow Thesis](https://hydro.run/papers/hydroflow-thesis.pdf)** (2021) - Comprehensive technical overview

Full list of publications: [hydro.run/research](https://hydro.run/research)

### Community and Support

- **GitHub Repository**: [github.com/hydro-project/hydro](https://github.com/hydro-project/hydro)
- **Issue Tracker**: [github.com/hydro-project/hydro/issues](https://github.com/hydro-project/hydro/issues)
- **Discussions**: [github.com/hydro-project/hydro/discussions](https://github.com/hydro-project/hydro/discussions)

### Additional Resources

- **Examples**: Browse the [`template`](template/) and [`hydro_test/examples`](hydro_test/examples) directories for more code samples
- **Benchmarks**: See [`benches`](benches/) for performance comparisons with other frameworks
- **Design Documents**: Historical design docs in [`design_docs`](design_docs/) (note: some may be outdated)

### Crates.io Packages

- [`hydro_lang`](https://crates.io/crates/hydro_lang) - High-level Hydro framework
- [`dfir_rs`](https://crates.io/crates/dfir_rs) - DFIR runtime
- [`hydro_deploy`](https://crates.io/crates/hydro_deploy) - Deployment framework
- [`hydro_std`](https://crates.io/crates/hydro_std) - Standard library
- [`lattices`](https://crates.io/crates/lattices) - Lattice types and CRDTs

## License

Hydro is licensed under the [Apache License 2.0](LICENSE).

---

<p align="center">
    <b>Built with ❤️ by the Hydro team at UC Berkeley and Sutter Hill Ventures</b>
</p>
