<a href="https://hydro.run"><h1 align="center">
    <img src="https://raw.githubusercontent.com/hydro-project/hydro/main/docs/static/img/hydro-logo.svg" width="400" alt="Hydro Logo">
</h1></a>

<p align="center">
    <a href="https://crates.io/crates/hydro_lang"><img src="https://img.shields.io/crates/v/hydro_lang?style=flat-square&logo=rust" alt="Crates.io"></a>
    <a href="https://docs.rs/hydro_lang/"><img src="https://img.shields.io/badge/docs.rs-Hydro-blue?style=flat-square&logo=read-the-docs&logoColor=white" alt="Docs.rs"></a>
    <a href="https://github.com/hydro-project/hydro/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/hydro-project/hydro/ci.yml?branch=main&style=flat-square&logo=github&label=CI" alt="CI Status"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square" alt="License"></a>
    <a href="https://hydro.run/playground"><img src="https://img.shields.io/badge/try-playground-purple?style=flat-square&logo=rust" alt="Playground"></a>
</p>

<p align="center">
    <strong>A high-performance distributed programming framework for Rust</strong>
</p>

<p align="center">
    Build scalable distributed systems that are correct by construction through advanced dataflow techniques and distributed safety mechanisms
</p>

---

## Overview

Hydro is a high-performance distributed programming framework for Rust that enables safer and more efficient distributed computing.
Much like Rust helps with memory safety, Hydro helps with [**distributed safety**](https://hydro.run/docs/hydro/correctness)—preventing common distributed systems errors at compile time through Rust's type system.

Hydro integrates naturally with standard Rust constructs and IDEs, providing types and programming constructs for ensuring distributed safety.
Under the covers, Hydro is powered by the **Dataflow Intermediate Representation (DFIR)**, a compiler and low-level runtime for stream processing that enables extremely low-latency execution through Rust monomorphization while maintaining high throughput.

### Mission

Hydro aims to make distributed systems development as safe and productive as systems programming has become with Rust.
By providing distributed safety guarantees through the type system, Hydro helps developers build correct distributed services without sacrificing performance.

### Target Audience

Hydro is designed for **Rust developers working on distributed systems** who want:
- **Correctness guarantees** for distributed protocols and services
- **High performance** through zero-cost abstractions and monomorphization
- **Type-safe networking** and serialization
- **Compile-time error prevention** for distributed systems bugs
- **Integration with Rust's ecosystem** and tooling

---

## Key Features

### 🔒 Distributed Safety

Hydro's type system prevents common distributed systems bugs at compile time:
- **Non-determinism protection**: Prevent bugs due to message delays, arrival order, and retries
- **Serialization safety**: Catch mismatched serialization/deserialization formats across services
- **Cluster isolation**: Prevent misuse of node identifiers across independent clusters
- **Deterministic batching**: Avoid relying on non-deterministic clocks for event batching

### 🚀 High Performance

- **Automatic vectorization**: Rust monomorphization generates highly optimized machine code
- **Low-latency execution**: Tight coupling of control flow and data flow eliminates scheduling overhead
- **Zero-cost abstractions**: Dataflow operators compile to efficient native code
- **Flexible scheduling**: Two-layer architecture balances compilation efficiency with runtime flexibility

### 🔄 Dataflow Programming

- **Dataflow IR (DFIR)**: Expressive intermediate representation for stream processing
- **Two-layer architecture**: Compiled layer for performance + scheduled layer for flexibility
- **Reactive programming model**: Cumulative state with streaming message/data-driven execution
- **Graph-based computation**: Support for both DAGs and cyclic dataflow graphs

### 🦀 Rust Integration

- **Natural Rust syntax**: Embedded DSL feels like native Rust code
- **Type system integration**: Leverage Rust's ownership model for distributed safety guarantees
- **IDE support**: Full integration with rust-analyzer, cargo, and standard Rust tooling
- **Ecosystem compatibility**: Works seamlessly with existing Rust libraries and crates

### 🌐 Distributed Computing Primitives

- **Locations**: Type-safe abstractions for processes, clusters, and external clients
- **Live collections**: Streams, singletons, and optionals with determinism guarantees
- **Lattice types**: Built-in CRDT-like data structures for coordination-free computing
- **Deployment support**: [Hydro Deploy](https://hydro.run/docs/deploy) for launching distributed programs locally or in the cloud

---

## Prerequisites

### Required

- **Rust**: Version 1.90.0 (specified in `rust-toolchain.toml`, automatically detected by cargo)
- **Cargo**: Rust's package manager (comes with Rust)

### Optional (for specific use cases)

- **Python 3.10+**: Required for some tooling and scripts
- **Node.js**: Required for building documentation website and running WASM tests
- **wasm-pack**: For WASM target compilation
  ```bash
  curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh
  ```
- **wasm-bindgen-cli**: For WASM bindings
  ```bash
  cargo install wasm-bindgen-cli
  ```

### Platform Support

- Primary: Linux (x86_64-unknown-linux-musl)
- WASM: wasm32-unknown-unknown
- macOS and Windows are also supported

---

## Installation

### As a Library Dependency

Add Hydro to your `Cargo.toml`:

```toml
[dependencies]
hydro_lang = "0.14.0"
```

For the low-level DFIR API:

```toml
[dependencies]
dfir_rs = "0.14.0"
```

For distributed deployment support:

```toml
[dependencies]
hydro_lang = { version = "0.14.0", features = ["deploy"] }
```

### For Development

Clone the repository:

```bash
git clone https://github.com/hydro-project/hydro.git
cd hydro
```

Build the workspace:

```bash
cargo build
```

Run tests:

```bash
cargo test
```

The repository uses a pinned Rust toolchain (1.90.0) which will be automatically installed if needed.

### Using Templates

Hydro provides project templates to get started quickly:

```bash
# For DFIR projects
cp -r template/dfir my-dfir-project

# For Hydro projects
cp -r template/hydro my-hydro-project
```

---

## Quick Start

Here's a minimal example demonstrating Hydro's dataflow programming model:

### DFIR: Hello World

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut df = dfir_syntax! {
        source_iter(["Hello", "World"])
            -> map(|s| s.to_uppercase())
            -> for_each(|s| println!("{}", s));
    };

    df.run_available_sync();
}
```

This example:
1. Creates a dataflow graph using the `dfir_syntax!` macro
2. Generates data from an iterator source
3. Transforms each element to uppercase
4. Prints each result

### Hydro: Distributed Echo Service

```rust
use hydro_lang::*;

#[tokio::main]
async fn main() {
    let flow = FlowBuilder::new();
    
    let process = flow.process();
    
    // Create a simple echo service
    let messages = process.source_stream(q!(hydro_lang::tokio_stream::iter([
        "Hello".to_string(),
        "World".to_string(),
    ])));
    
    messages.for_each(q!(|msg| println!("Echo: {}", msg)));
    
    flow.run_async().await.unwrap();
}
```

### More Examples

The repository includes numerous examples demonstrating different features:

**DFIR Examples** (`dfir_rs/examples/`):
- `example_syntax_hello_world.rs`: Basic dataflow
- `echo_server/`: Network echo server
- `chat/`: Multi-client chat application
- `kvs/`: Key-value store with replication

**Hydro Examples** (`hydro_test/examples/`):
- `simple_cluster.rs`: Cluster deployment
- `two_pc.rs`: Two-phase commit protocol
- `paxos.rs`: Paxos consensus algorithm
- `map_reduce.rs`: MapReduce pattern

Run any example:

```bash
cargo run --example example_syntax_hello_world
```

---

## Usage Examples

### Dataflow Programming Patterns

#### Stateful Computation

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut df = dfir_syntax! {
        source_iter(0..10)
            -> fold(0, |sum, x| *sum += x)
            -> for_each(|sum| println!("Sum: {}", sum));
    };
    
    df.run_available_sync();
}
```

#### Stream Branching

```rust
use dfir_rs::dfir_syntax;

fn main() {
    let mut df = dfir_syntax! {
        source = source_iter(1..100);
        
        source -> filter(|x| x % 2 == 0) -> for_each(|x| println!("Even: {}", x));
        source -> filter(|x| x % 2 == 1) -> for_each(|x| println!("Odd: {}", x));
    };
    
    df.run_available_sync();
}
```

### Distributed Operations

#### Type-Safe Networking

```rust
use hydro_lang::*;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Clone, Debug)]
struct Message {
    id: u64,
    content: String,
}

// Hydro ensures serialization format matches across send/receive
```

#### Cluster Communication

```rust
use hydro_lang::*;

// Type-safe cluster with guaranteed consistent member IDs
let cluster = flow.cluster();

// Broadcast to all cluster members
data.broadcast_bincode(&cluster);

// Gather from all members
let gathered = cluster.source_iter(q!(my_data))
    .all_to_all()
    .fold(q!(|| vec![]), q!(|acc, x| acc.push(x)));
```

---

## Architecture and Design Philosophy

### Two-Layer Dataflow Architecture

Hydro uses a unique two-layer architecture that balances performance and flexibility:

#### 1. **Compiled Layer** (Inner)
- Operators are **monomorphized** by the Rust compiler
- Control flow and data flow are **tightly coupled**
- Operators directly invoke each other for minimal overhead
- Similar to Rust iterators, optimized for linear/tree-shaped subgraphs
- Provides **extremely low latency** through inlining and dead code elimination

#### 2. **Scheduled Layer** (Outer)
- Operators are organized as a **runtime dataflow graph**
- **Top-down scheduling** by a runtime scheduler
- Operators can produce multiple results before yielding
- Similar to Timely Dataflow, flexible for complex graph topologies
- Enables **dynamic graphs** and runtime optimization

### Dataflow Intermediate Representation (DFIR)

DFIR is the core compilation target and runtime:

1. **Flow Syntax**: Embedded DSL in Rust using macros
2. **Graph Construction**: Operators and edges form a dataflow graph
3. **Partitioning**: Graph is divided into compiled subtrees (in-out trees with handoffs)
4. **Monomorphization**: Rust compiler generates optimized machine code for each subtree
5. **Runtime Execution**: Scheduled layer manages execution of compiled subtrees

### Rust Integration and Safety

Hydro leverages Rust's type system for distributed safety:

- **Ownership model**: Prevents data races in distributed state
- **Type parameters**: Encode location types, serialization formats, and determinism guarantees
- **Lifetime analysis**: Ensures safe reference handling across async boundaries
- **Compile-time checking**: Catches distributed systems errors before deployment

Example safety guarantee:

```rust
// ❌ Won't compile: sending data to wrong cluster type
let cluster_a: Cluster<A> = flow.cluster();
let cluster_b: Cluster<B> = flow.cluster();

data.send_bincode(&cluster_a);  // ✅ OK
data.send_bincode(&cluster_b);  // ❌ Type error: cluster type mismatch
```

### Handoffs and Buffering

**Handoffs** are the interface between compiled subtrees:

- Accept input data when subtrees are scheduled
- Can implement different buffering strategies (unbounded, bounded, lattice-merge)
- Are generic over behavior but commonly use lattice types
- Enable flexible mechanism for policy decisions about buffer placement

---

## Distributed Computing Capabilities

### Distributed Dataflow Patterns

- **Source/Sink operators**: Integration with external systems
- **All-to-all communication**: Efficient data redistribution across cluster members
- **Broadcast/gather**: One-to-many and many-to-one patterns
- **Partitioned state**: Hash-based data partitioning for scalability

### Automatic Vectorization

Rust's monomorphization provides automatic vectorization benefits:

- Generic operators specialize for concrete types
- LLVM auto-vectorization optimizes hot loops
- Iterator fusion eliminates intermediate allocations
- Aggressive inlining removes function call overhead

### Built-in Safety Mechanisms

Hydro prevents distributed systems errors through its type system:

| Error Type | Protection Mechanism |
|------------|---------------------|
| Non-determinism from message order | Lattice-based merge semantics |
| Serialization mismatches | Type-safe network channels |
| Clock-based races | Logical tick-based batching |
| Cluster ID confusion | Parameterized cluster types |
| State corruption | Rust ownership and borrowing |

### Lattice Types for CRDT-like Computing

The `lattices` crate provides:

- **Mathematical abstractions**: Semilattices, join operations, partial orders
- **Collection lattices**: Sets, maps with union/merge semantics
- **Monotonic computation**: Coordination-free distributed algorithms
- **Built-in types**: `SetUnion`, `MapUnion`, `Max`, `Min`, etc.

Example:

```rust
use lattices::set_union::SetUnionHashSet;

// Replicas can merge independently without coordination
let mut replica1: SetUnionHashSet<String> = Default::default();
let mut replica2: SetUnionHashSet<String> = Default::default();

replica1.merge(vec!["a", "b"].into_iter().collect());
replica2.merge(vec!["b", "c"].into_iter().collect());

// Order doesn't matter - lattice merge is commutative and associative
let result = replica1.merge(replica2);  // Contains {a, b, c}
```

### Specialized Features

- **Deployment framework**: `hydro_deploy` supports localhost, GCP, AWS deployments
- **Staged programming**: `stageleft` enables meta-programming for optimization
- **Cross-platform testing**: `multiplatform_test` macro runs tests on multiple runtimes
- **Snapshot testing**: Graph visualization testing with Mermaid/DOT formats

---

## Contributing

We welcome contributions to Hydro! This is an experimental, research-driven project exploring the frontiers of distributed systems programming.

### Development Workflow

1. **Fork and clone** the repository
2. **Create a feature branch**: `git checkout -b feature/your-feature-name origin/main`
3. **Make your changes** following the code style guidelines
4. **Run precheck**: `./precheck.bash` (runs formatting, linting, and tests)
5. **Submit a pull request** with a clear description

### Code Style

Hydro follows Rust standard style with custom configurations:

**Formatting** (`rustfmt.toml`):
- `format_code_in_doc_comments = true`
- `group_imports = "StdExternalCrate"`
- `imports_granularity = "Module"`
- `normalize_comments = true`
- `use_try_shorthand = true`

**Linting** (`clippy.toml`):
- `upper-case-acronyms-aggressive = true`
- `avoid-breaking-exported-api = false`

Format your code:
```bash
cargo fmt
```

Run linting:
```bash
cargo clippy --all-targets
```

### Commit Messages

Pull requests should follow [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
feat: add support for new operator
fix: resolve race condition in scheduler
docs: update installation instructions
```

PR titles and bodies are used to generate changelogs.

### Pull Request Process

1. Ensure `./precheck.bash` passes (runs format, lint, and tests)
2. Update documentation for API changes
3. Add tests for new functionality
4. Request review from maintainers
5. Address feedback and iterate

### Reporting Issues

- **Bug reports**: Include minimal reproduction, expected vs actual behavior, and environment details
- **Feature requests**: Describe the use case and proposed API
- **Questions**: Use [GitHub Discussions](https://github.com/hydro-project/hydro/discussions) for general questions

For **security issues**, please email the maintainers directly (see [Contact](#contact) below).

### Development Setup

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed setup instructions including Python, Node.js, and WASM requirements.

---

## Testing

Hydro uses comprehensive testing with multiple test frameworks and runners.

### Running Tests

**Run all tests:**
```bash
cargo test
```

**Run with nextest** (parallel test runner):
```bash
cargo install cargo-nextest
cargo nextest run
```

**Run specific package tests:**
```bash
cargo test -p hydro_lang
cargo test -p dfir_rs
```

### Nextest Configuration

The project uses [nextest](https://nexte.st/) for improved test running performance.
Configuration is in `.config/nextest.toml`:

- **Serial integration tests**: Tests like `deadlock_detector`, `two_pc_hf`, and `kvs` run with `max-threads = 1`
- **Trybuild tests**: Compile-fail tests in `hydro_lang`, `hydro_std`, `hydro_test` are grouped together
- **Priority scheduling**: Slow tests run first for better parallelization

### Custom Testing Utilities

#### multiplatform_test (`multiplatform_test/src/lib.rs`)

Macro for running tests on multiple platforms:

```rust
use multiplatform_test::multiplatform_test;

#[multiplatform_test(test, wasm)]
fn my_test() {
    // Runs as #[test] and #[wasm_bindgen_test]
}

#[multiplatform_test(tokio)]
async fn my_async_test() {
    // Runs with #[tokio::test]
}
```

Supported platforms:
- `test`: Standard Rust test
- `tokio`: Tokio async runtime
- `async_std`: async-std runtime  
- `dfir`: DFIR runtime
- `wasm`: WASM environment with wasm-bindgen
- `env_logging`: Initializes env_logger
- `env_tracing`: Initializes tracing subscriber

#### hydro_test (`hydro_test/src/lib.rs`)

Testing utilities for Hydro distributed programs:

- **Cluster testing**: `cluster::simple_cluster` for testing distributed protocols
- **Distributed testing**: Helpers for multi-node test scenarios
- **Local testing**: `local::` module for single-process testing
- **External client testing**: `external_client::` for testing client/server interactions

### Snapshot Testing

Hydro uses two snapshot testing tools:

#### insta (Graph Visualizations)

Tests DFIR graphs by comparing Mermaid/DOT visualizations:

```bash
# Install cargo-insta
cargo install cargo-insta

# Run tests and review changes
cargo insta test
cargo insta review
```

Snapshots are in `dfir_rs/tests/snapshots/` and can be pasted into [mermaid.live](https://mermaid.live/) for visualization.

#### trybuild (Compile-Fail Tests)

Tests compiler error messages for invalid code:

```bash
# Snapshots in dfir_rs/tests/compile-fail/
TRYBUILD=overwrite cargo test
```

### Precheck Script

Run local CI checks before pushing:

```bash
# Run all checks (format, lint, test)
./precheck.bash

# Run specific checks
./precheck.bash --help
```

**Note**: `precheck.bash` automatically updates snapshots rather than failing.
Always review the diffs to ensure they match expectations.

### Writing Tests

- **Unit tests**: Place in module with `#[cfg(test)] mod tests { ... }`
- **Integration tests**: Place in `tests/` directory
- **Doc tests**: Include executable examples in doc comments
- **Snapshot tests**: Use for graph visualizations and error messages
- **Compile-fail tests**: Use trybuild for testing error messages

Example test structure:

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use multiplatform_test::multiplatform_test;

    #[multiplatform_test(test, wasm)]
    fn test_basic_operator() {
        let mut df = dfir_syntax! {
            source_iter([1, 2, 3])
                -> map(|x| x * 2)
                -> assert_eq([2, 4, 6]);
        };
        df.run_available_sync();
    }
}
```

---

## Documentation

### Primary Documentation

- **[Hydro Website](https://hydro.run)**: Main project website with comprehensive guides
- **[Hydro Framework Docs](https://hydro.run/docs/hydro/)**: High-level API documentation and tutorials
- **[DFIR Book](https://hydro.run/docs/dfir/)**: Low-level dataflow IR documentation
- **[Hydro Deploy Docs](https://hydro.run/docs/deploy)**: Deployment framework guide
- **[API Reference (docs.rs)](https://docs.rs/hydro_lang/)**: API documentation for `hydro_lang`
- **[DFIR API Reference](https://docs.rs/dfir_rs/)**: API documentation for `dfir_rs`

### Interactive Resources

- **[Playground](https://hydro.run/playground)**: Try Hydro/DFIR code in your browser (WASM-based)
- **[Examples Directory](./dfir_rs/examples/)**: Annotated code examples demonstrating key concepts
- **[Hydro Test Examples](./hydro_test/examples/)**: Distributed systems examples (two-phase commit, Paxos, MapReduce)

### Research Papers

Hydro is grounded in academic research:

- **[New Directions in Cloud Programming](https://hydro.run/papers/new-directions.pdf)** (CIDR 2021)  
  Original vision paper introducing the Hydro approach
  
- **[Optimizing Distributed Protocols with Query Rewrites](https://hydro.run/papers/david-sigmod-2024.pdf)** (SIGMOD 2024)  
  Query optimization techniques for distributed protocols
  
- **[Flo: a Semantic Foundation for Progressive Stream Processing](https://arxiv.org/abs/2411.08274)** (POPL 2025)  
  Formal semantics and theoretical foundations

See [all research publications](https://hydro.run/research) on the project website.

### Additional Resources

- **[Design Documents](./design_docs/)**: Historical design docs explaining architecture decisions
- **[CONTRIBUTING.md](./CONTRIBUTING.md)**: Developer guide and contribution workflow
- **[RELEASING.md](./RELEASING.md)**: Release process documentation
- **[Changelog](./dfir_rs/CHANGELOG.md)**: Release notes and version history

### Building Documentation Locally

Build the API docs:
```bash
cargo doc --no-deps --open
```

Build the website (requires Node.js):
```bash
cd docs
npm install
npm start
```

Build all documentation including website:
```bash
./build_docs.bash
```

---

## Community

### Getting Help

- **[GitHub Discussions](https://github.com/hydro-project/hydro/discussions)**: Ask questions, share projects, discuss ideas
- **[Issues](https://github.com/hydro-project/hydro/issues)**: Report bugs, request features
- **Documentation**: See [Documentation](#documentation) section above

### Community Channels

*(Additional community channels coming soon - Discord, forums, etc.)*

### Contributing Back

We welcome all types of contributions:
- 🐛 Bug reports and fixes
- 📝 Documentation improvements
- ✨ New features and enhancements
- 💡 Examples and tutorials
- 🧪 Test coverage improvements
- 🎨 Tooling and developer experience

See [Contributing](#contributing) section for details.

---

## Contact

### Maintainers

The Hydro project is maintained by researchers and engineers from:
- **UC Berkeley**: [Joe Hellerstein](mailto:hellerstein@berkeley.edu), [Shadaj Laddad](mailto:shadaj@berkeley.edu)
- **Sutter Hill Ventures**: [Mingwei Samuel](mailto:mingwei@shv.com), [Rohit Kulshreshtha](mailto:rohit@shv.com)

### Security Issues

For security-related issues, please **do not** open a public issue.
Instead, email the maintainers directly at:
- mingwei@shv.com
- shadaj@berkeley.edu

### General Inquiries

- **GitHub Issues**: For bug reports and feature requests
- **GitHub Discussions**: For questions and community discussion
- **Email**: For other inquiries, contact the maintainers above

---

## License

Hydro is licensed under the **Apache License, Version 2.0**.

See [LICENSE](LICENSE) file for full license text.

```
Copyright 2024 Hydro Project Contributors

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

## Citation

If you use Hydro in academic work, please cite:

```bibtex
@software{hydro2024,
  title = {Hydro: A Framework for Distributed Programming},
  author = {Samuel, Mingwei and Laddad, Shadaj and Hellerstein, Joseph M. and 
            Kulshreshtha, Rohit and Katahanas, Lucky and Jaffray, Justin and 
            Chu, David and Power, Conor},
  year = {2024},
  url = {https://hydro.run},
  license = {Apache-2.0}
}
```

See [CITATION.cff](CITATION.cff) for complete citation metadata.

---

## Acknowledgments

Hydro builds on ideas from many research systems and open source projects:
- **Timely Dataflow**: Inspiration for scheduled layer architecture
- **Rust Iterator Model**: Influence on compiled layer design
- **CALM Theorem**: Theoretical foundation for coordination-free computing
- **Bloom Language**: Early distributed programming language work

Special thanks to all [contributors](https://github.com/hydro-project/hydro/graphs/contributors) who have helped shape Hydro!

---

<p align="center">
    <b>Get started today at <a href="https://hydro.run">hydro.run</a>!</b>
</p>
