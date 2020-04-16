In this page you can find information about benchmarks available and how they are run.

## Running the benchmarks

```bash
rustup run nightly cargo bench --workspace
```

## Checking memory usage

To obtain reading of the memory usage (supposing that after running the benchmark the file `target/release/deps/lorawan-bc1aa162cacdfa6f` has been created`).

```bash
valgrind --tool=massif \
  target/release/deps/lorawan-bc1aa162cacdfa6f \
    --bench \
    --profile-time 30
```

Supposing that the _pid_ of the process was `13992`.

```bash
ms_print massif.out.13992
```

## Checking parts of the code that take most time

To obtain reading of the CPU utilization (supposing that after running the benchmark the file `target/release/deps/lorawan-bc1aa162cacdfa6f` has been created`).

```bash
valgrind --tool=callgrind \
  --dump-instr=yes \
  --collect-jumps=yes \
  --simulate-cache=yes 
  target/release/deps/lorawan-bc1aa162cacdfa6f \
    --bench \
    --profile-time 30
```

Supposing that the _pid_ of the process was `28050`, you can run 

```bash
kcachegrind callgrind.out.28050
```