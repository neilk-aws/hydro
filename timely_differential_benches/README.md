# Timely and Differential Dataflow Benchmarks

This package contains benchmarks comparing Hydro/DFIR with Timely and Differential Dataflow implementations.

## Benchmarks

The following benchmarks are included:

- **arithmetic** - Arithmetic operations comparison
- **fan_in** - Fan-in pattern benchmark
- **fan_out** - Fan-out pattern benchmark
- **fork_join** - Fork-join pattern benchmark
- **identity** - Identity operation benchmark
- **join** - Join operation benchmark
- **reachability** - Graph reachability benchmark
- **upcase** - String uppercasing benchmark

## Running Benchmarks

Run all benchmarks:
```
cargo bench -p timely_differential_benches
```

Run a specific benchmark:
```
cargo bench -p timely_differential_benches --bench reachability
```

## Data Files

Some benchmarks use supporting data files:
- `reachability_edges.txt` - Graph edges for reachability benchmark
- `reachability_reachable.txt` - Expected reachable nodes
- `words_alpha.txt` - Word list for text processing benchmarks (from https://github.com/dwyl/english-words)
