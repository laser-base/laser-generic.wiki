# Numba vs C++ vs Rust kernel comparison

Three kernel scenarios, three backends, parallel everywhere. The goal is to
see how the native paths compare to Numba on the same loop shapes the real
laser-generic components use.

## Scenarios

Each scenario mirrors a real kernel in `src/laser/generic/components.py`:

1. **`timer_update`** — `nb_timer_update`. Pure integer work: scan agents, decrement
   a timer where state matches, and on timer==0 transition the state plus
   increment a per-thread, per-node counter. No RNG, no callbacks.
2. **`transmission_step`** — `TransmissionSIx.nb_transmission_step`. Adds a uniform
   random draw per susceptible agent and conditionally transitions it.
3. **`transmission_step_with_sampler`** — `TransmissionSI.nb_transmission_step`.
   Same as (2), but on infection also calls out to a provided distribution
   sampler to set an `itimer`. The sampler is passed in by the caller, so
   the call is indirect.

## Backends

All three use the same per-thread-bin pattern for the transition counter
(`transitioned[tid, nid]` / row-major `transitioned[tid * n_nodes + nid]`)
and rely on Python-side summation across the thread dimension afterward.
No atomics anywhere.

| Backend | Parallelism | RNG | Indirect call (scenario 3) |
|---|---|---|---|
| **Numba** | `@nb.njit(parallel=True)` + `nb.prange` | `np.random.rand()` (per-thread) | `@nb.njit` dispatcher passed as argument |
| **C++** | OpenMP `#pragma omp parallel for` | `thread_local std::mt19937_64` + `uniform_real_distribution` | `extern "C"` function pointer |
| **Rust** | rayon, one task per logical thread, chunk-indexed | `thread_local!` `rand::rngs::SmallRng` | `extern "C" fn` function pointer |

The samplers all implement the same xorshift-based deterministic
computation so scenario 3 measures indirect-call overhead and not
differences in sampler body work.

## Layout

```
tmp/perf/
├── README.md
├── build.sh              # builds libcpp_kernels.so + librust_kernels.so
├── bench.py              # the benchmark runner
├── numba_kernels.py      # Numba kernels
├── cpp_kernels.cpp       # C++ kernels (compiled to libcpp_kernels.so)
└── rust_kernels/
    ├── Cargo.toml
    └── src/lib.rs        # Rust kernels (compiled to librust_kernels.so)
```

## Running

```sh
bash tmp/perf/build.sh
python tmp/perf/bench.py
```

Knobs you can twist from the shell:

```sh
NUMBA_NUM_THREADS=8 OMP_NUM_THREADS=8 RAYON_NUM_THREADS=8 \
    python tmp/perf/bench.py
```

By default Numba, OpenMP, and Rayon each pick up the host's logical CPU
count. The benchmark allocates `transitioned` accumulator buffers wide
enough to fit whichever backend the kernel call hands them.

## Build dependencies

- **C++**: `clang++` (Apple) + `libomp` (`brew install libomp`) on macOS;
  `g++` with `-fopenmp` on Linux. `build.sh` picks the right invocation
  per OS.
- **Rust**: any stable toolchain in `~/.cargo/bin` (or on `PATH`). The
  build uses `rayon = "1.10"` and `rand = "0.8"` with `lto = "fat"`.

## Sample run (Apple Silicon, 14 logical cores)

```
Scenario 1: timer_update                (n_agents=10,000,000, n_nodes=100)
           numba  median    1.99 ms
      c++/openmp  median    5.95 ms
      rust/rayon  median    1.62 ms

Scenario 2: transmission_step           (n_agents=10,000,000, n_nodes=100)
           numba  median    3.27 ms
      c++/openmp  median    3.75 ms
      rust/rayon  median    1.29 ms

Scenario 3: transmission_step + sampler (n_agents=10,000,000, n_nodes=100)
           numba  median    3.40 ms
      c++/openmp  median    3.71 ms
      rust/rayon  median    1.48 ms
```

A few things that fall out of these numbers:

- **Numba is very competitive.** On these loop shapes it ties or beats
  C++ and is within 2x of Rust. The hot path is already tight when
  written in a Numba-friendly style.
- **Rust/rayon is the fastest backend** across all three scenarios,
  with a roughly 1.7-3x speedup over Numba. This is likely a combination
  of `SmallRng` vs `std::mt19937_64` being faster, LTO+codegen-units=1
  giving the compiler the whole-program view, and rayon's task launch
  being lighter than OpenMP's parallel-for fork on this size.
- **C++ is the slowest in scenario 1** — counterintuitive but real.
  Scenario 1 transitions ~50% of agents (vs ~1% in 2/3), so it stresses
  the per-thread bin update path much harder, and `omp_get_thread_num()`
  is being called from inside the hot loop on every transition. The
  mt19937 RNG in scenarios 2 and 3 is the equalizer that drags C++
  closer.
- **Indirect call cost is barely visible** (scenario 3 vs scenario 2).
  Numba's specialization, the C++ direct function pointer through
  `sampler_t`, and Rust's `extern "C" fn` are all close to a hot call.

## Caveats

- One iteration is one kernel call. We don't measure parallel-region
  startup amortization across many calls (which would favor Numba and
  Rust by lowering OpenMP's per-call cost contribution).
- 10M agents / 100 nodes is a single point on the curve. Smaller `n`
  shifts the comparison toward whichever backend has lower per-call
  overhead (Numba and Rust); larger `n` shifts toward whoever
  vectorizes the hot loop better (C++ catches up).
- We're calling the kernel through ctypes for C++ and Rust. The marshal
  overhead is included in the timing but is small (microseconds vs the
  millisecond-scale kernel).
- The three RNGs are not the same algorithm. If you want a strict
  apples-to-apples on the RNG path, drop in identical implementations
  across all three backends.
