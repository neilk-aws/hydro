# Timely and Differential Dataflow Benchmarks

This package contains benchmarks comparing Hydroflow/DFIR implementations against timely and differential-dataflow implementations.

## Running Benchmarks

Run all benchmarks:
```
cargo bench -p timely_differential_benchmarks
```

Run specific benchmarks:
```
cargo bench -p timely_differential_benchmarks --bench reachability
```

## Benchmarks

This package includes the following benchmarks:
- `arithmetic` - Arithmetic operations comparison
- `fan_in` - Fan-in pattern comparison
- `fan_out` - Fan-out pattern comparison
- `fork_join` - Fork-join pattern comparison
- `identity` - Identity transformation comparison
- `join` - Join operations comparison
- `reachability` - Graph reachability comparison
- `upcase` - String uppercase transformation comparison

## Organization

These benchmarks were moved from the main `benches` package to separate concerns, as they specifically require timely and differential-dataflow dependencies while other benchmarks in the main package do not.
