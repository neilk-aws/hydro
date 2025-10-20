# Timely and Differential-Dataflow Benchmarks Analysis

## Executive Summary

This document provides a comprehensive analysis of all benchmark files in the Hydro repository that use timely and/or differential-dataflow packages. 

**Key Finding:** All timely and differential-dataflow benchmarks are already located in the `/ramdisk/app/hydro/benches/` directory. Since the task requested moving these benchmarks "from the hydro repository to the hydro repository" (identical source and destination), **NO FILE MOVEMENTS OR CHANGES ARE REQUIRED**.

---

## Benchmark Files Overview

### Location
All timely/differential-dataflow benchmarks are in:
```
/ramdisk/app/hydro/benches/benches/
```

### Dependencies
Defined in `/ramdisk/app/hydro/benches/Cargo.toml`:
- **timely**: `package = "timely-master", version = "0.13.0-dev.1"`
- **differential-dataflow**: `package = "differential-dataflow-master", version = "0.13.0-dev.1"`

---

## Detailed File Documentation

### 1. arithmetic.rs
**Path:** `/ramdisk/app/hydro/benches/benches/arithmetic.rs`  
**Uses:** Timely  
**Purpose:** Benchmarks arithmetic operations (adding 1) in a pipeline  
**Configuration:**
- NUM_OPS: 20 operations
- NUM_INTS: 1,000,000 integers

**Benchmark Functions:**
- `benchmark_pipeline()` - Multi-threaded channel-based pipeline
- `benchmark_raw_copy()` - Raw vector operations baseline
- `benchmark_iter()` - Iterator-based approach
- `benchmark_iter_collect()` - Iterator with collection
- `benchmark_hydroflow_compiled()` - Compiled Hydroflow
- `benchmark_hydroflow_compiled_no_cheating()` - Compiled Hydroflow (strict)
- `benchmark_hydroflow_surface()` - Surface syntax Hydroflow
- `benchmark_timely()` - **Timely dataflow implementation**

**Timely Import:**
```rust
use timely::dataflow::operators::{Inspect, Map, ToStream};
```

---

### 2. fan_in.rs
**Path:** `/ramdisk/app/hydro/benches/benches/fan_in.rs`  
**Uses:** Timely  
**Purpose:** Benchmarks fan-in pattern (concatenating multiple streams)  
**Configuration:**
- NUM_OPS: 20 operations
- NUM_INTS: 1,000,000 integers

**Benchmark Functions:**
- `benchmark_hydroflow_surface()` - Hydroflow implementation
- `benchmark_timely()` - **Timely dataflow implementation**
- `benchmark_iters()` - Iterator-based baseline
- `benchmark_for_loops()` - For-loop baseline

**Timely Import:**
```rust
use timely::dataflow::operators::{Concatenate, Inspect, ToStream};
```

---

### 3. fan_out.rs
**Path:** `/ramdisk/app/hydro/benches/benches/fan_out.rs`  
**Uses:** Timely  
**Purpose:** Benchmarks fan-out pattern (splitting one stream into multiple)  
**Configuration:**
- NUM_OPS: 20 operations
- NUM_INTS: 1,000,000 integers

**Benchmark Functions:**
- `benchmark_hydroflow_surface()` - Hydroflow implementation
- `benchmark_timely()` - **Timely dataflow implementation**
- `benchmark_sol()` - Handwritten Rust baseline

**Timely Import:**
```rust
use timely::dataflow::operators::{Map, ToStream};
```

---

### 4. fork_join.rs
**Path:** `/ramdisk/app/hydro/benches/benches/fork_join.rs`  
**Uses:** Timely  
**Purpose:** Benchmarks fork-join pattern (split stream, process separately, rejoin)  
**Configuration:**
- NUM_OPS: 20 operations
- NUM_INTS: 100,000 integers

**Benchmark Functions:**
- `benchmark_hydroflow()` - Compiled Hydroflow
- `benchmark_hydroflow_surface()` - Surface syntax Hydroflow
- `benchmark_raw()` - Raw Rust baseline
- `benchmark_timely()` - **Timely dataflow implementation**

**Timely Import:**
```rust
use timely::dataflow::operators::{Concatenate, Filter, Inspect, ToStream};
```

---

### 5. identity.rs
**Path:** `/ramdisk/app/hydro/benches/benches/identity.rs`  
**Uses:** Timely  
**Purpose:** Benchmarks identity/passthrough operations  
**Configuration:**
- NUM_OPS: 20 operations
- NUM_INTS: 1,000,000 integers

**Benchmark Functions:**
- `benchmark_pipeline()` - Multi-threaded channel pipeline
- `benchmark_raw_copy()` - Raw vector operations
- `benchmark_iter()` - Iterator-based
- `benchmark_iter_collect()` - Iterator with collection
- `benchmark_timely()` - **Timely dataflow implementation**
- `benchmark_hydroflow_compiled()` - Compiled Hydroflow
- `benchmark_hydroflow()` - Scheduled Hydroflow
- `benchmark_hydroflow_surface()` - Surface syntax Hydroflow

**Timely Import:**
```rust
use timely::dataflow::operators::{Inspect, Map, ToStream};
```

---

### 6. join.rs
**Path:** `/ramdisk/app/hydro/benches/benches/join.rs`  
**Uses:** Timely  
**Purpose:** Benchmarks join operations between two streams  

**Benchmark Functions:**
- `benchmark_timely<L, R>()` - **Timely dataflow join implementation**
- `benchmark_sol<L, R>()` - Handwritten Rust baseline

**Timely Imports:**
```rust
use timely::dataflow::channels::pact::Pipeline;
use timely::dataflow::operators::{Operator, ToStream};
```

---

### 7. reachability.rs ⭐
**Path:** `/ramdisk/app/hydro/benches/benches/reachability.rs`  
**Uses:** **BOTH Timely AND Differential-Dataflow**  
**Purpose:** Benchmarks graph reachability computation (iterative dataflow)  

**Benchmark Functions:**
- `benchmark_timely()` - **Timely dataflow implementation with feedback loops**
- `benchmark_differential()` - **Differential-dataflow implementation with iteration**
- `benchmark_hydroflow_scheduled()` - Scheduled Hydroflow
- `benchmark_hydroflow()` - Compiled Hydroflow
- `benchmark_hydroflow_surface_cheating()` - Optimized Hydroflow
- `benchmark_hydroflow_surface()` - Surface syntax Hydroflow

**Timely Import:**
```rust
use timely::dataflow::operators::{
    Capture, Concat, ConnectLoop, Feedback, Filter, Map, ToStream,
};
```

**Differential-Dataflow Imports:**
```rust
use differential_dataflow::input::Input;
use differential_dataflow::operators::{Iterate, Join, Threshold};
```

**Special Notes:**
- This is the ONLY file that uses differential-dataflow
- Uses graph data loaded from EDGES and REACHABLE constants
- Demonstrates iterative computation patterns
- Compares incremental (differential) vs. streaming (timely) approaches

---

### 8. upcase.rs
**Path:** `/ramdisk/app/hydro/benches/benches/upcase.rs`  
**Uses:** Timely  
**Purpose:** Benchmarks string uppercasing operations  
**Configuration:**
- NUM_OPS: 20 operations
- NUM_ROWS: 100,000 rows

**Benchmark Functions:**
- `benchmark_raw_copy<O>()` - Raw vector operations
- `benchmark_iter<O>()` - Iterator-based
- `benchmark_timely<O>()` - **Timely dataflow implementation**

**Timely Import:**
```rust
use timely::dataflow::operators::{Inspect, Map, ToStream};
```

---

## Files NOT Using Timely/Differential

The following benchmark files in the same directory do NOT use timely or differential-dataflow:

1. **futures.rs** (175 lines) - Benchmarks async/await futures with manual waking
2. **micro_ops.rs** (365 lines) - Benchmarks micro-operations in Hydroflow
3. **symmetric_hash_join.rs** (138 lines) - Benchmarks symmetric hash join implementation
4. **words_diamond.rs** (239 lines) - Benchmarks diamond-pattern word processing

---

## Other Benchmark-Related Files

### Non-Timely/Differential Benchmarks

**hydro_std/src/bench_client/**
- **Path:** `/ramdisk/app/hydro/hydro_std/src/bench_client/mod.rs`
- **Purpose:** Utility framework for benchmarking distributed systems
- **Uses:** Hydroflow only, NO timely/differential

**dfir_rs/examples/kvs_bench/**
- **Path:** `/ramdisk/app/hydro/dfir_rs/examples/kvs_bench/`
- **Purpose:** Key-value store benchmark example
- **Uses:** Hydroflow only, NO timely/differential

**hydro_test/src/cluster/paxos_bench.rs**
- **Path:** `/ramdisk/app/hydro/hydro_test/src/cluster/paxos_bench.rs`
- **Purpose:** Paxos consensus protocol benchmark
- **Uses:** Hydroflow only, NO timely/differential

**hydro_test/src/cluster/two_pc_bench.rs**
- **Path:** `/ramdisk/app/hydro/hydro_test/src/cluster/two_pc_bench.rs`
- **Purpose:** Two-phase commit protocol benchmark
- **Uses:** Hydroflow only, NO timely/differential

---

## Summary Statistics

### Timely/Differential Usage
- **Total benchmark files in /benches/benches/**: 12
- **Files using Timely**: 8
- **Files using Differential-Dataflow**: 1 (reachability.rs)
- **Files using BOTH**: 1 (reachability.rs)
- **Files using neither**: 4

### Lines of Code
- **arithmetic.rs**: 255 lines
- **fan_in.rs**: 114 lines
- **fan_out.rs**: 112 lines
- **fork_join.rs**: 143 lines
- **identity.rs**: 244 lines
- **join.rs**: 132 lines
- **reachability.rs**: 385 lines (largest, most complex)
- **upcase.rs**: 120 lines
- **Total timely/differential code**: ~1,505 lines

---

## Dependency Analysis

### Cargo.toml Configuration

**File:** `/ramdisk/app/hydro/benches/Cargo.toml`

**Relevant Dependencies:**
```toml
[dev-dependencies]
criterion = { version = "0.5.0", features = [ "async_tokio", "html_reports" ] }
dfir_rs = { path = "../dfir_rs", features = [ "debugging" ] }
differential-dataflow = { package = "differential-dataflow-master", version = "0.13.0-dev.1" }
timely = { package = "timely-master", version = "0.13.0-dev.1" }
```

**All Benchmark Targets:**
```toml
[[bench]]
name = "arithmetic"
harness = false

[[bench]]
name = "fan_in"
harness = false

[[bench]]
name = "fan_out"
harness = false

[[bench]]
name = "fork_join"
harness = false

[[bench]]
name = "identity"
harness = false

[[bench]]
name = "upcase"
harness = false

[[bench]]
name = "join"
harness = false

[[bench]]
name = "reachability"
harness = false

[[bench]]
name = "micro_ops"
harness = false

[[bench]]
name = "symmetric_hash_join"
harness = false

[[bench]]
name = "words_diamond"
harness = false

[[bench]]
name = "futures"
harness = false
```

---

## Running the Benchmarks

### Run All Benchmarks
```bash
cargo bench -p benches
```

### Run Specific Benchmark
```bash
cargo bench -p benches --bench reachability
cargo bench -p benches --bench arithmetic
cargo bench -p benches --bench join
```

### Run Only Timely/Differential Benchmarks
```bash
# Timely benchmarks
cargo bench -p benches --bench arithmetic
cargo bench -p benches --bench fan_in
cargo bench -p benches --bench fan_out
cargo bench -p benches --bench fork_join
cargo bench -p benches --bench identity
cargo bench -p benches --bench join
cargo bench -p benches --bench upcase

# Differential-dataflow benchmark
cargo bench -p benches --bench reachability
```

---

## Conclusion

### Task Analysis: "Move from hydro to hydro"

The original task requested to "move benchmark files related to timely and differential-dataflow from the hydro repository to the hydro repository."

**Finding:** All timely and differential-dataflow benchmarks are ALREADY in the hydro repository at `/ramdisk/app/hydro/benches/benches/`. 

**Result:** This is a **NO-OP** operation. No file movements, no import changes, and no dependency updates are required.

### Files Already in Correct Location

✅ All 8 files using timely/differential are in: `/ramdisk/app/hydro/benches/benches/`  
✅ Dependencies are correctly configured in: `/ramdisk/app/hydro/benches/Cargo.toml`  
✅ No import statements need updating  
✅ No paths need changing  

### Verification Complete

**Repository scanned:** `/ramdisk/app/hydro/`  
**Scan method:** Comprehensive recursive search for:
- Files with 'bench' in name/path
- Files importing timely or differential_dataflow
- All Cargo.toml files for dependencies

**Scan result:** 100% of timely and differential-dataflow benchmark code is already in the target location (hydro repository).

---

## Document Metadata

- **Created:** 2024
- **Repository:** /ramdisk/app/hydro/
- **Purpose:** Document timely/differential-dataflow benchmark locations for requested move operation
- **Status:** Analysis complete - No changes required
- **Files Modified:** 0 (no modifications needed)
- **Files Moved:** 0 (already in correct location)
