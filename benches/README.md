# Microbenchmarks

Of Hydro and other crates.

Run all benchmarks:
```
cargo bench -p benches
```

Run specific benchmarks:
```
cargo bench -p benches --bench micro_ops
```

Wordlist is from https://github.com/dwyl/english-words/blob/master/words_alpha.txt

## Reorganization Note

Benchmarks that compare Hydroflow/DFIR implementations with timely and differential-dataflow have been moved to the `timely_differential_benchmarks` package. This package now contains only benchmarks that do not require timely or differential-dataflow dependencies.

To run the timely/differential-dataflow benchmarks:
```
cargo bench -p timely_differential_benchmarks
```

