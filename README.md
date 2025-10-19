# Hydro

[![Crates.io](https://img.shields.io/crates/v/hydro_lang?style=flat-square&logo=rust)](https://crates.io/crates/hydro_lang)
[![Docs.rs](https://img.shields.io/badge/docs.rs-Hydro-blue?style=flat-square&logo=read-the-docs&logoColor=white)](https://docs.rs/hydro_lang/)

Hydro is a high-performance distributed programming framework for Rust that enables safer and more efficient distributed computing through advanced dataflow techniques, automatic vectorization, and built-in distributed safety mechanisms.

Just as Rust helps prevent memory safety bugs, Hydro helps prevent distributed system bugs by providing compile-time guarantees for distributed programs.

## What Makes Hydro Different

- **Distributed Safety**: Catches common distributed system errors at compile time, including non-determinism from message delays, mismatched serialization, and incorrect clock usage
- **High Performance**: Built on the Dataflow Intermediate Representation (DFIR), a low-level compiler and runtime optimized for stream processing
- **Natural Integration**: Works seamlessly with standard Rust constructs and tools like IDEs and the type system
- **Location-Oriented Programming**: Write code that clearly expresses computation across different processes and machines

## Installation

First, ensure you have Rust installed. We recommend using [rustup](https://www.rust-lang.org/tools/install).

Create a new Hydro project using the template:

```bash
# Install cargo-generate
cargo install cargo-generate

# Create a new project from the Hydro template
cargo generate gh:hydro-project/hydro-template

# Navigate to your project
cd my-hydro-project

# Test the sample code
cargo test
```

Alternatively, add Hydro to an existing project by adding these dependencies to your `Cargo.toml`:

```toml
[dependencies]
hydro_lang = "0.14.0"
hydro_std = { git = "https://github.com/hydro-project/hydro.git", branch = "main" }
stageleft = "0.10.0"

[build-dependencies]
stageleft_tool = "0.10.0"

[dev-dependencies]
hydro_deploy = { git = "https://github.com/hydro-project/hydro.git", branch = "main" }
tokio = { version = "1.29.0", features = ["full"] }
```

## Quick Start

### Single Process Example

Create a simple dataflow that prints the numbers 0 through 9:

```rust
use hydro_lang::prelude::*;

pub fn first_ten(process: &Process) {
    process
        .source_iter(q!(0..10))
        .for_each(q!(|n| println!("{}", n)));
}
```

Run it with a deployment script:

```rust
use hydro_deploy::Deployment;

#[tokio::main]
async fn main() {
    let mut deployment = Deployment::new();
    
    let flow = hydro_lang::compile::builder::FlowBuilder::new();
    let process = flow.process();
    first_ten(&process);
    
    let _nodes = flow
        .with_process(&process, deployment.Localhost())
        .deploy(&mut deployment);
    
    deployment.run_ctrl_c().await.unwrap();
}
```

### Distributed Example

Distribute computation across two processes:

```rust
use hydro_lang::prelude::*;

pub struct P1 {}
pub struct P2 {}

pub fn first_ten_distributed<'a>(p1: &Process<'a, P1>, p2: &Process<'a, P2>) {
    p1.source_iter(q!(0..10))
        .send_bincode(p2)
        .for_each(q!(|n| println!("{}", n)));
}
```

The `q!` macro marks code that runs at runtime, while unmarked code runs at compile time to build the dataflow graph.

## Learn More

- **Documentation**: [hydro.run/docs](https://hydro.run/docs/hydro/)
- **API Reference**: [docs.rs/hydro_lang](https://docs.rs/hydro_lang/)
- **Examples**: Check the `hydro_test/examples` directory for more complex examples including Paxos, two-phase commit, and MapReduce implementations

## Contributing

For development setup and contribution guidelines, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
