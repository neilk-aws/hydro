# Complete Inventory of Moved Benchmark Files

This document provides a detailed inventory of all files moved from the benches package to the new timely_differential_benchmarks package.

## Files Moved: Complete List

### 1. arithmetic.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/arithmetic.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/arithmetic.rs
- **Size**: 7,687 bytes
- **Purpose**: Benchmarks arithmetic operations (+1 repeatedly) comparing:
  - Pipeline implementation (multi-threaded channels)
  - Raw copy (baseline)
  - Iterator operations
  - **Timely dataflow**
  - Hydroflow compiled
  - Hydroflow surface syntax
- **Uses**: timely::dataflow::operators

### 2. fan_in.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/fan_in.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/fan_in.rs
- **Size**: 3,530 bytes
- **Purpose**: Benchmarks fan-in pattern comparing:
  - **Timely dataflow**
  - Hydroflow implementations
- **Uses**: timely::dataflow::operators

### 3. fan_out.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/fan_out.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/fan_out.rs
- **Size**: 3,625 bytes
- **Purpose**: Benchmarks fan-out pattern comparing:
  - **Timely dataflow**
  - Hydroflow implementations
- **Uses**: timely::dataflow::operators

### 4. fork_join.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/fork_join.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/fork_join.rs
- **Size**: 4,333 bytes
- **Purpose**: Benchmarks fork-join pattern comparing:
  - **Timely dataflow**
  - Hydroflow implementations
- **Uses**: timely::dataflow::operators

### 5. identity.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/identity.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/identity.rs
- **Size**: 6,891 bytes
- **Purpose**: Benchmarks identity transformation comparing:
  - **Timely dataflow**
  - Hydroflow scheduled
  - Hydroflow compiled
  - Hydroflow surface syntax
- **Uses**: timely::dataflow::operators

### 6. join.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/join.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/join.rs
- **Size**: 4,484 bytes
- **Purpose**: Benchmarks join operations comparing:
  - **Timely dataflow**
  - Hydroflow implementations
- **Uses**: timely::dataflow::operators

### 7. reachability.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/reachability.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/reachability.rs
- **Size**: 13,681 bytes
- **Purpose**: Benchmarks graph reachability algorithm comparing:
  - **Timely dataflow** (with feedback loops)
  - **Differential dataflow** (with iteration and semijoin)
  - Hydroflow scheduled
  - Hydroflow compiled
  - Hydroflow surface syntax (with and without optimizations)
- **Uses**: 
  - timely::dataflow::operators
  - differential_dataflow::input::Input
  - differential_dataflow::operators::{Iterate, Join, Threshold}
- **Data Files**: Requires reachability_edges.txt and reachability_reachable.txt

### 8. upcase.rs
- **Old Path**: /ramdisk/app/hydro/benches/benches/upcase.rs
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/upcase.rs
- **Size**: 3,170 bytes
- **Purpose**: Benchmarks uppercase string transformation comparing:
  - **Timely dataflow**
  - Hydroflow implementations
- **Uses**: timely::dataflow::operators

### 9. reachability_edges.txt
- **Old Path**: /ramdisk/app/hydro/benches/benches/reachability_edges.txt
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/reachability_edges.txt
- **Size**: 532,876 bytes (521K)
- **Lines**: 55,008
- **Purpose**: Edge list for graph reachability benchmark
- **Format**: Space-separated pairs of node IDs (one edge per line)
- **Used By**: reachability.rs

### 10. reachability_reachable.txt
- **Old Path**: /ramdisk/app/hydro/benches/benches/reachability_reachable.txt
- **New Path**: /ramdisk/app/hydro/timely_differential_benchmarks/benches/reachability_reachable.txt
- **Size**: 38,704 bytes (38K)
- **Lines**: 7,855
- **Purpose**: Expected reachable nodes for verification in reachability benchmark
- **Format**: One node ID per line
- **Used By**: reachability.rs

## Summary by Category

### Benchmark Files
- **Total**: 8 files
- **Total Size**: ~47 KB (excluding data files)
- **All use timely**: Yes
- **Use differential**: 1 file (reachability.rs)

### Data Files
- **Total**: 2 files
- **Total Size**: ~571 KB
- **Purpose**: Graph data for reachability benchmark

### Total Move
- **Files**: 10
- **Total Size**: ~615 KB

## Frameworks Compared

The moved benchmarks compare the following implementations:

1. **Timely Dataflow** - All 8 benchmarks
2. **Differential Dataflow** - 1 benchmark (reachability)
3. **Hydroflow/DFIR** - All 8 benchmarks (various APIs)
   - Scheduled API
   - Compiled API
   - Surface syntax
4. **Baseline** - Some benchmarks include raw/iterator baselines

## Benchmark Patterns Tested

1. **Arithmetic operations** - Simple transformations
2. **Fan-in** - Multiple inputs merging
3. **Fan-out** - Single input broadcasting
4. **Fork-join** - Split and merge patterns
5. **Identity** - Pass-through operations
6. **Join** - Relational join operations
7. **Reachability** - Graph algorithms with iteration
8. **Upcase** - String transformations

## Dependencies Required

The benchmarks require these external framework dependencies:

```toml
timely = { package = "timely-master", version = "0.13.0-dev.1" }
differential-dataflow = { package = "differential-dataflow-master", version = "0.13.0-dev.1" }
```

Plus these supporting dependencies:
- criterion (benchmarking framework)
- dfir_rs (Hydroflow implementation)
- futures, rand, tokio, sinktools, etc.

## Files NOT Moved (Remaining in Original Package)

The following benchmarks remain in /ramdisk/app/hydro/benches/benches/ because they do NOT use timely or differential-dataflow:

1. **futures.rs** - Hydroflow futures benchmark
2. **micro_ops.rs** - Hydroflow micro-operations benchmark
3. **symmetric_hash_join.rs** - Hydroflow symmetric hash join benchmark
4. **words_diamond.rs** - Hydroflow diamond pattern benchmark
5. **words_alpha.txt** - Word list (3.7M, used by words_diamond.rs)

## Verification Status

✅ All files successfully moved to new location
✅ All files removed from old location
✅ All data files moved with their dependent benchmarks
✅ No orphaned files or broken dependencies
✅ Configuration files properly updated

---

**Generated**: October 22, 2024
**Source Repository**: /ramdisk/app/hydro
