# HV ("H Vigil") Synthetic Benchmarks (`0.1.2`)

> **Disclaimer:** These are **synthetic microbenchmarks**, not real-world applications. They are published only to show where **HV** (`hvc`) sits on compute, parsing, compression, hashing, multi-threaded execution, heap allocation, and dual-plane startup latency compared to **C**, **C++**, **Zig**, **Rust**, **D**, **V**, **Go**, **C#**, **H**, **Blood**, **Alien**, **Metal**, **Sweat**, **Scala**, **OCaml**, **PHP**, **Fire**, and **Ruby**. Numbers come from one Linux `x86_64` machine and one toolchain snapshot; results will differ across CPUs, OSes, compiler versions, flags, and real application workloads.

The full cross-language source code and harness live in [`hlangdev/hbench`](https://github.com/hlangdev/hbench).

---

## Full 19-Language Interleaved Suite (`0.1.2`, HV + H `--no-gc`, Cinema GUI Chart Style)

![hbench 0.1.2 Geometric Mean across 19 Languages (Cinema Theme)](assets/benchmarks/hbench_19lang_012_geomean.png)

![hbench 0.1.2 Per-Workload Heatmap across 19 Languages (Cinema Theme)](assets/benchmarks/hbench_19lang_012_heatmap.png)

### Methodology & Caveats

- **Suite:** 20 synthetic benchmarks across **C**, **C++**, **Zig**, **Rust**, **D**, **V**, **Go**, **C#**, **H**, **HV**, **Blood**, **Alien**, **Metal**, **Sweat**, **Scala**, **OCaml**, **PHP**, **Fire**, and **Ruby** (`01_sieve`–`15_regex_nfa` single-threaded; `16_mt_mandelbrot`–`20_mt_binary_trees` parallel).
- **Parity check:** Every binary or script prints a deterministic `RESULT=...` checksum checked against `benchmarks/expected.json`. All 19 languages matched across all 20 benchmarks (`20/20` exact parity, `1,140` timed samples).
- **Sampling:** `python3 scripts/run.py --mode cold --interleave --warmup 1 --runs 3` (`1` warmup + `3` round-robin interleaved timed runs per language per benchmark; full process wall-clock lifetime including startup and JIT compilation where applicable). Charts use `hbench`'s `Cinema` theme preset (`scripts/chart.py --theme cinema --png`).
- **Limits and implementation differences:**
  - **H build (`hlc 0.5.4 -O3 --no-gc`):** All 20 H workloads compile with `--no-gc` (no garbage collector linked, `26.3–34.5 KiB` ELF binaries) using `@[nogc]` functions, raw `Ptr[T]` indexing, and OS threads (`pthread_create`/`pthread_join`) for `16`–`20`.
  - **HV build (`hvc 0.1.2`):** Compiled with precompiled `@[nogc]` `libhv_runtime.a` (`--backend=llvm`, `153.6 ms` median compile time, `258.4–263.2 KiB` ELF binaries) running inside HV's Dual-Plane Broker/Target kernel sandbox (Linux default-deny `seccomp-bpf` allowlist + Landlock) on every timed run.
  - **Fire thread cap:** Fire `0.0.3.12` (`--fast`) caps `parFor` at 8 threads on workloads `16`–`20`, whereas the host CPU has 16 physical cores.
  - **Bounds checking & ISA differences:** H, C, C++, and D (`-boundscheck=off`) use unchecked indexing on compute arrays; Rust, Go, C#, Blood, Alien, and Sweat keep bounds or ownership checks enabled. Alien emits AVX2/FMA3 by default on x86-64 (boosting tight `f64` loops and `08`/`20`), whereas `gcc -O3`, `g++ -O3`, `hlc -O3 --no-gc`, `hvc build`, `rustc -C opt-level=3`, and `ldc2 -O3` target baseline `x86_64` without `-march=native`.
  - **Managed / scripted runtimes:** C# (`.NET 11.0.101`), Scala (`3.10.1`), PHP (`8.6.0` tracing JIT), and Ruby (`4.0.10` YJIT) include runtime startup and JIT compilation inside process lifetime; reported binary size for C#/Scala/PHP/Ruby is the managed `.dll`/`.jar` or source script size and excludes the runtime.
  - **Memory management (`08_binary_trees`, `20_mt_binary_trees`):** H (`--no-gc`) uses `Heap.alloc[Node]()`/`Heap.free` (`calloc`/`free`), C uses `malloc`/`free`, C++ uses `new`/`delete`, Zig uses its allocator, Rust, Blood, and Sweat use `Box`, Metal uses static arenas/free-lists without heap `malloc` or recursion, while HV, Alien, D, V, Go, C#, Scala, OCaml, PHP, Fire, and Ruby use their respective GC/managed allocators.
  - **Platform & Hardware:** Linux `7.3.8+deb13-amd64` `x86_64`, `AMD Ryzen 9 7950X 16-Core Processor`.

### Toolchain Versions (`0.1.2` 19-Language Run)

| Language | Compiler & Flags | Version |
| :--- | :--- | :--- |
| **C** | `gcc -O3 -std=c11 -pthread -lm` | `gcc (Debian 14.2.0-19) 14.2.0` |
| **C++** | `g++ -O3 -std=c++20 -pthread -lm` | `g++ (Debian 14.2.0-19) 14.2.0` |
| **Zig** | `zig build-exe -O ReleaseFast` | `0.17.1` |
| **Rust** | `rustc -C opt-level=3` | `rustc 1.101.0 (4fe83d837 2026-12-22)` |
| **D** | `ldc2 -O3 -release -boundscheck=off` | `LDC - the LLVM D compiler (1.43.0)` |
| **V** | `v -prod` | `V 0.5.3 c5e0272` |
| **Go** | `go build` | `go version go1.27.5 linux/amd64` |
| **C#** | `csc.dll -optimize+` / `dotnet` | `11.0.101` |
| **H** | `hlc -O3 --no-gc` | `hlc 0.5.4` |
| **HV** | `hvc build` | `hvc 0.1.2` |
| **Blood** | `blood build --release --opt 3` | `blood 0.0.22 (#22a8a91f, store vintage #97d9c993)` |
| **Alien** | `alien --file bench.aln -O2 --out-elf <out>` | `Alien -- Agent Language: Immutable, Effect-safe, Native` |
| **Metal** | `metal build <src> --io [--workers] --opt -o <out>` | `metal x86_64 (no --version flag)` |
| **Sweat** | `sweat build <src> --release -o <out>` | `sweat 1.2.4 (self-hosted, Tase Technologies)` |
| **Scala** | `scalac` / `java -cp` | `Scala compiler version 3.10.1 -- Copyright 2002-2026, LAMP/EPFL` |
| **OCaml** | `ocamlopt -O2 -nodynlink` | `5.3.0` |
| **PHP** | `php -d opcache.enable_cli=1 -d opcache.jit=tracing -d opcache.jit_buffer_size=64M` | `PHP 8.6.0 (cli) (built: Dec 17 2026 17:34:28) (ZTS zig sh: zig: command not found)` |
| **Fire** | `fire build <src> --fast -o <out>` | `fire 0.0.3.12` |
| **Ruby** | `ruby --yjit --yjit-call-threshold=1` | `ruby 4.0.10 (2026-11-19 revision a704b7cd95) +YJIT +PRISM [x86_64-linux]` |

### Overall Geometric Mean vs C (`gcc -O3` = `1.000x`, Lower Is Faster)

| Rank | Language | All 20 vs C | vs Fastest (Chart) | ST (`01`–`15`) | MT (`16`–`20`) | Fastest in Row | Median Compile | Median Size |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | **H (`hlc --no-gc`)** | **`0.981x`** | **`1.263x`** | `0.996x` | `0.936x` | 3 | `92.1 ms` | `26.4 KiB` |
| 2 | **HV (`hvc`)** | **`0.981x`** | **`1.263x`** | `0.962x` | `1.041x` | 0 | `153.6 ms` | `262.4 KiB` |
| 3 | C (`gcc`) | `1.000x` | `1.288x` | `1.000x` | `1.000x` | 4 | `58.7 ms` | `15.9 KiB` |
| 4 | Zig (`zig`) | `1.015x` | `1.307x` | `1.051x` | `0.915x` | 2 | `7990.8 ms` | `3972.9 KiB` |
| 5 | Blood (`blood`) | `1.034x` | `1.332x` | `1.034x` | `1.035x` | 2 | `12.1 ms` | `112.6 KiB` |
| 6 | C++ (`g++`) | `1.039x` | `1.338x` | `1.050x` | `1.006x` | 0 | `201.6 ms` | `16.9 KiB` |
| 7 | Rust (`rustc`) | `1.040x` | `1.339x` | `1.029x` | `1.075x` | 0 | `89.2 ms` | `4503.2 KiB` |
| 8 | V (`v -prod`) | `1.304x` | `1.680x` | `1.256x` | `1.459x` | 1 | `204.1 ms` | `792.8 KiB` |
| 9 | D (`ldc2`) | `1.309x` | `1.686x` | `1.040x` | `2.609x` | 3 | `105.0 ms` | `627.9 KiB` |
| 10 | Alien (`alien`) | `1.350x` | `1.739x` | `1.439x` | `1.115x` | 5 | `53.1 ms` | `91.0 KiB` |
| 11 | Go (`go`) | `1.477x` | `1.902x` | `1.444x` | `1.580x` | 0 | `79.0 ms` | `2310.6 KiB` |
| 12 | OCaml (`ocamlopt`) | `2.183x` | `2.812x` | `2.147x` | `2.295x` | 0 | `83.9 ms` | `1241.3 KiB` |
| 13 | C# (`.NET`) | `2.586x` | `3.330x` | `2.201x` | `4.197x` | 0 | `342.4 ms` | `5.5 KiB` |
| 14 | Scala (`scalac`) | `2.908x` | `3.745x` | `2.408x` | `5.120x` | 0 | `1108.9 ms` | `7.5 KiB` |
| 15 | Sweat (`sweat`) | `2.998x` | `3.861x` | `2.692x` | `4.143x` | 0 | `6.8 ms` | `16.1 KiB` |
| 16 | Metal (`metal`) | `3.654x` | `4.706x` | `3.470x` | `4.269x` | 0 | `1.3 ms` | `6.4 KiB` |
| 17 | PHP (`php`) | `7.109x` | `9.155x` | `7.044x` | `7.306x` | 0 | `44.1 ms` | `3.8 KiB` |
| 18 | Fire (`fire`) | `7.494x` | `9.651x` | `5.707x` | `16.967x` | 0 | `521.9 ms` | `42.1 KiB` |
| 19 | Ruby (`ruby`) | `34.224x` | `44.076x` | `36.107x` | `29.146x` | 0 | `4.9 ms` | `2.6 KiB` |

Across all 20 cold-start benchmarks, **HV (`hvc 0.1.2`)** sits at **`1.000x` of standalone H (`hlc 0.5.4 --no-gc`)** (`0.966x` on single-threaded `01`–`15`, `1.112x` on multi-threaded `16`–`20`) while enforcing dual-plane isolation (`seccomp-bpf` + Landlock) on every run.

### 19-Language Interleaved Results (3-Sample Medians, Lower Is Faster)

| Benchmark | C (`gcc`) | C++ (`g++`) | Zig (`zig`) | Rust (`rustc`) | D (`ldc2`) | V (`v -prod`) | Go (`go`) | C# (`.NET`) | **H (`hlc`)** | **HV (`hvc`)** | Blood (`blood`) | Alien (`alien`) | Metal (`metal`) | Sweat (`sweat`) | Scala (`scalac`) | OCaml (`ocamlopt`) | PHP (`php`) | Fire (`fire`) | Ruby (`ruby`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `01_sieve` | 84.02 ms | 89.47 ms | 67.42 ms | 72.68 ms | 74.30 ms | 89.17 ms | 107.94 ms | 124.19 ms | 68.62 ms | **67.42 ms** | 60.35 ms | 109.06 ms | 203.33 ms | 139.16 ms | 170.87 ms | 192.82 ms | 237.63 ms | 488.89 ms | 1003.87 ms |
| `02_nbody` | 759.64 ms | 742.69 ms | 852.22 ms | 876.22 ms | 744.47 ms | 3214.21 ms | 1897.87 ms | 1024.56 ms | 747.39 ms | **748.70 ms** | 804.43 ms | 474.38 ms | 5734.03 ms | 2325.75 ms | 939.22 ms | 869.17 ms | 4357.08 ms | 10659.66 ms | 23878.34 ms |
| `03_matmul` | 18.10 ms | 20.16 ms | 27.49 ms | 19.28 ms | 19.58 ms | 18.55 ms | 54.43 ms | 55.76 ms | 18.56 ms | **19.71 ms** | 15.67 ms | 17.14 ms | 253.80 ms | 166.39 ms | 114.29 ms | 98.21 ms | 261.81 ms | 399.14 ms | 4038.77 ms |
| `04_mandelbrot` | 766.61 ms | 762.05 ms | 771.65 ms | 817.10 ms | 820.44 ms | 766.41 ms | 768.11 ms | 838.42 ms | 820.93 ms | **820.56 ms** | 815.42 ms | 739.07 ms | 3492.32 ms | 1119.28 ms | 850.56 ms | 834.78 ms | 902.81 ms | 890.10 ms | 22162.58 ms |
| `05_quicksort` | 89.76 ms | 89.67 ms | 88.86 ms | 90.74 ms | 87.65 ms | 90.32 ms | 91.51 ms | 145.79 ms | 87.11 ms | **87.45 ms** | 89.39 ms | 151.27 ms | 116.21 ms | 142.21 ms | 180.44 ms | 824.42 ms | 300.06 ms | 1822.75 ms | 2901.04 ms |
| `06_sha256` | 278.30 ms | 347.20 ms | 395.84 ms | 313.07 ms | 328.19 ms | 297.27 ms | 329.65 ms | 396.27 ms | 331.68 ms | **334.16 ms** | 306.20 ms | 786.63 ms | 4245.04 ms | 730.41 ms | 477.82 ms | 936.42 ms | 2179.96 ms | 3895.61 ms | 3369.42 ms |
| `07_hashmap` | 111.99 ms | 110.76 ms | 109.07 ms | 118.60 ms | 109.72 ms | 107.82 ms | 126.97 ms | 142.82 ms | 114.42 ms | **112.16 ms** | 129.16 ms | 383.80 ms | 198.31 ms | 228.68 ms | 202.77 ms | 181.20 ms | 847.71 ms | 382.41 ms | 8502.50 ms |
| `08_binary_trees` | 137.60 ms | 155.34 ms | 100.02 ms | 158.03 ms | 283.46 ms | 138.13 ms | 256.83 ms | 165.60 ms | 161.05 ms | **82.76 ms** | 226.49 ms | 44.37 ms | 93.99 ms | 360.71 ms | 122.92 ms | 58.16 ms | 995.98 ms | 108.18 ms | 632.23 ms |
| `09_json_parse` | 9.69 ms | 10.76 ms | 8.97 ms | 9.37 ms | 9.54 ms | 9.77 ms | 12.95 ms | 101.88 ms | 8.51 ms | **9.90 ms** | 11.51 ms | 26.73 ms | 28.83 ms | 34.06 ms | 119.16 ms | 25.16 ms | 225.33 ms | 70.38 ms | 137.02 ms |
| `10_dijkstra` | 82.39 ms | 85.96 ms | 84.50 ms | 81.79 ms | 78.97 ms | 246.45 ms | 91.71 ms | 122.48 ms | 86.56 ms | **83.46 ms** | 87.80 ms | 92.29 ms | 120.15 ms | 199.61 ms | 178.17 ms | 136.74 ms | 337.22 ms | 174.88 ms | 2833.49 ms |
| `11_fft` | 79.68 ms | 80.46 ms | 107.75 ms | 71.52 ms | 71.36 ms | 82.60 ms | 96.52 ms | 104.49 ms | 72.33 ms | **71.05 ms** | 80.70 ms | 63.61 ms | 371.64 ms | 143.04 ms | 157.68 ms | 73.80 ms | 1581.46 ms | 412.15 ms | 3518.99 ms |
| `12_raytrace` | 17.21 ms | 17.58 ms | 14.29 ms | 15.98 ms | 20.89 ms | 23.77 ms | 20.48 ms | 195.59 ms | 16.62 ms | **16.83 ms** | 14.56 ms | 27.73 ms | 95.80 ms | 72.52 ms | 97.77 ms | 21.23 ms | 86.90 ms | 122.99 ms | 495.08 ms |
| `13_lz77` | 33.37 ms | 34.15 ms | 44.59 ms | 34.48 ms | 33.33 ms | 47.20 ms | 45.79 ms | 76.97 ms | 35.24 ms | **34.11 ms** | 39.76 ms | 63.05 ms | 87.22 ms | 161.05 ms | 158.90 ms | 94.14 ms | 614.14 ms | 147.78 ms | 21308.99 ms |
| `14_blake3` | 125.80 ms | 127.28 ms | 130.27 ms | 153.30 ms | 146.04 ms | 130.54 ms | 378.01 ms | 1242.05 ms | 140.18 ms | **141.34 ms** | 151.23 ms | 545.00 ms | 1822.79 ms | 349.83 ms | 451.21 ms | 802.60 ms | 1125.58 ms | 2223.43 ms | 4747.01 ms |
| `15_regex_nfa` | 384.40 ms | 402.70 ms | 400.70 ms | 371.86 ms | 249.31 ms | 388.36 ms | 433.72 ms | 417.66 ms | 310.78 ms | **316.73 ms** | 280.64 ms | 712.27 ms | 411.23 ms | 827.22 ms | 407.13 ms | 1255.79 ms | 3218.05 ms | 1197.96 ms | 18037.80 ms |
| `16_mt_mandelbrot` | 206.41 ms | 208.85 ms | 212.48 ms | 225.13 ms | 222.60 ms | 215.90 ms | 217.09 ms | 245.01 ms | 220.75 ms | **220.94 ms** | 221.14 ms | 208.08 ms | 970.29 ms | 570.26 ms | 540.72 ms | 448.58 ms | 300.92 ms | 4343.81 ms | 8012.72 ms |
| `17_mt_matmul` | 20.17 ms | 18.02 ms | 23.49 ms | 18.82 ms | 20.02 ms | 16.64 ms | 24.38 ms | 80.16 ms | 13.43 ms | **15.29 ms** | 15.11 ms | 16.24 ms | 150.99 ms | 127.58 ms | 154.08 ms | 64.68 ms | 460.98 ms | 534.85 ms | 2400.98 ms |
| `18_mt_raytrace` | 73.58 ms | 69.11 ms | 59.22 ms | 67.12 ms | 87.64 ms | 95.88 ms | 90.30 ms | 276.29 ms | 62.96 ms | **67.30 ms** | 63.40 ms | 132.78 ms | 431.55 ms | 332.83 ms | 385.45 ms | 191.97 ms | 223.03 ms | 1849.80 ms | 2100.57 ms |
| `19_mt_blake3` | 20.03 ms | 21.43 ms | 21.23 ms | 27.11 ms | 31.59 ms | 23.12 ms | 61.98 ms | 211.21 ms | 22.02 ms | **26.45 ms** | 23.63 ms | 81.14 ms | 276.91 ms | 52.74 ms | 281.34 ms | 128.30 ms | 266.12 ms | 983.80 ms | 934.74 ms |
| `20_mt_binary_trees` | 53.59 ms | 60.77 ms | 33.55 ms | 61.25 ms | 3222.56 ms | 273.46 ms | 109.24 ms | 373.58 ms | 57.55 ms | **66.83 ms** | 77.95 ms | 15.57 ms | 26.64 ms | 314.45 ms | 128.09 ms | 29.32 ms | 831.33 ms | 109.39 ms | 183.14 ms |

### HV (`0.1.2`, `hvc build`) Per-Benchmark Stats

| Benchmark | Median | Min – Max | SD | p95 | Ratio vs C | Compile | Size | Parity Checksum |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `01_sieve` | **67.42 ms** | 66.93 – 69.10 ms | 1.14 ms | 68.93 ms | `0.80x` | `142.6 ms` | `258.4 KiB` | `RESULT=5761455:17422162` |
| `02_nbody` | **748.70 ms** | 748.25 – 750.08 ms | 0.95 ms | 749.94 ms | `0.99x` | `146.0 ms` | `258.4 KiB` | `RESULT=-169031665` |
| `03_matmul` | **19.71 ms** | 19.39 – 20.32 ms | 0.47 ms | 20.26 ms | `1.09x` | `146.8 ms` | `258.4 KiB` | `RESULT=26242188:15750000` |
| `04_mandelbrot` | **820.56 ms** | 820.56 – 822.85 ms | 1.32 ms | 822.62 ms | `1.07x` | `141.2 ms` | `258.4 KiB` | `RESULT=1594960:14681621457362101993` |
| `05_quicksort` | **87.45 ms** | 86.91 – 88.14 ms | 0.62 ms | 88.07 ms | `0.97x` | `150.2 ms` | `258.5 KiB` | `RESULT=1:19606741146561:9231308693830019223:18446737634249660920` |
| `06_sha256` | **334.16 ms** | 334.16 – 335.25 ms | 0.63 ms | 335.14 ms | `1.20x` | `169.2 ms` | `262.4 KiB` | `RESULT=52bc53846995fd9be5576e1806b9aa336ed6c8a7ca6dba6ee19ca791617d1a53` |
| `07_hashmap` | **112.16 ms** | 111.01 – 112.48 ms | 0.77 ms | 112.45 ms | `1.00x` | `155.2 ms` | `258.4 KiB` | `RESULT=1500000:1500000:5625008250000` |
| `08_binary_trees` | **82.76 ms** | 82.56 – 83.19 ms | 0.32 ms | 83.15 ms | `0.60x` | `142.5 ms` | `258.5 KiB` | `RESULT=262143:14592688:131071` |
| `09_json_parse` | **9.90 ms** | 9.81 – 9.97 ms | 0.08 ms | 9.96 ms | `1.02x` | `180.0 ms` | `262.4 KiB` | `RESULT=200000:3250000:4999950000:4999950000:66666` |
| `10_dijkstra` | **83.46 ms** | 82.79 – 83.94 ms | 0.58 ms | 83.89 ms | `1.01x` | `151.9 ms` | `262.4 KiB` | `RESULT=1301433947 4191` |
| `11_fft` | **71.05 ms** | 70.93 – 72.33 ms | 0.78 ms | 72.20 ms | `0.89x` | `146.9 ms` | `258.6 KiB` | `RESULT=3998720:789757` |
| `12_raytrace` | **16.83 ms** | 16.79 – 17.26 ms | 0.26 ms | 17.22 ms | `0.98x` | `164.4 ms` | `262.5 KiB` | `RESULT=9817260:12124669:15460613` |
| `13_lz77` | **34.11 ms** | 33.88 – 35.06 ms | 0.62 ms | 34.96 ms | `1.02x` | `168.9 ms` | `262.5 KiB` | `RESULT=1843973:6235489784869813101` |
| `14_blake3` | **141.34 ms** | 140.67 – 141.65 ms | 0.50 ms | 141.62 ms | `1.12x` | `168.5 ms` | `262.5 KiB` | `RESULT=4ec337e3aad2c0aaa15e0b62f2e7d10c41aba0c3a4fa48f439e41c686e797ca7` |
| `15_regex_nfa` | **316.73 ms** | 315.67 – 317.51 ms | 0.93 ms | 317.43 ms | `0.82x` | `166.7 ms` | `262.5 KiB` | `RESULT=99806:12534607399846086761` |
| `16_mt_mandelbrot` | **220.94 ms** | 220.53 – 223.94 ms | 1.86 ms | 223.64 ms | `1.07x` | `144.5 ms` | `259.1 KiB` | `RESULT=6380124:1738002543:16431120539883852268` |
| `17_mt_matmul` | **15.29 ms** | 15.26 – 15.65 ms | 0.22 ms | 15.61 ms | `0.76x` | `148.8 ms` | `263.1 KiB` | `RESULT=2000000:148533203` |
| `18_mt_raytrace` | **67.30 ms** | 66.40 – 69.90 ms | 1.82 ms | 69.64 ms | `0.91x` | `171.5 ms` | `263.2 KiB` | `RESULT=39265129:48494499:61838188` |
| `19_mt_blake3` | **26.45 ms** | 23.57 – 31.21 ms | 3.86 ms | 30.73 ms | `1.32x` | `172.3 ms` | `263.1 KiB` | `RESULT=7e55f4b606e0aa92765d4bddc23eedee246c3007f5f09ea69c06433f806f1d2c:4276244280556121230` |
| `20_mt_binary_trees` | **66.83 ms** | 66.30 – 77.30 ms | 6.20 ms | 76.25 ms | `1.25x` | `157.5 ms` | `263.1 KiB` | `RESULT=262143:29185376:131071` |

```bash
git clone https://github.com/hlangdev/hbench.git
cd hbench
python3 scripts/run.py --mode cold --interleave --warmup 1 --runs 3 --json results.json
python3 scripts/chart.py results.json --out-dir charts --title "hbench 0.1.2 (19 Languages, HV + H --no-gc)" --theme cinema --png
```

---

## Full 20-Benchmark Suite (`0.0.1`, `C`, `H`, `HV`, `V`, Historical Baseline)

### Methodology & Caveats

- **Suite:** All 20 synthetic benchmarks in `hbench` across **C**, **H**, **HV**, and **V**:
  - `01_sieve` through `15_regex_nfa` (single-threaded)
  - `16_mt_mandelbrot` through `20_mt_binary_trees` (16-worker parallel workloads)
- **Parity check:** Every binary prints a deterministic `RESULT=...` checksum. All 4 languages matched exactly across all 20 benchmarks (`20/20` exact parity, verified before timing and on every sample).
- **Sampling:** `python3 scripts/run.py --langs c,h,hv,v --mode cold --warmup 1 --runs 5` (`1` warmup + `5` timed runs per language per benchmark; wall-clock process execution time including full startup and teardown).
- **What runs inside every HV benchmark invocation:** Every HV binary runs the full dual-plane `_hv_entry` boot path on every timed sample — `@[nogc]` linear-time HVBC bytecode verification, Broker static arena + `AF_UNIX SOCK_SEQPACKET` + anonymous shared-memory SPSC ring setup, `fork()`, and Linux kernel Target lockdown (`seccomp-bpf` + Landlock LSM) before executing the benchmark workload in the Target child.
- **Limits and implementation differences:**
  - **HV build:** `hvc 0.0.1` built from `hv-lang` commit `7cdc3ce` (post-`v0.0.1` `main`, which adds Target `hl_gc_init()` pre-initialization before lockdown and in-process `CLONE_THREAD` Linux `seccomp-bpf` support for multithreaded workloads while keeping `fork`/`vfork`/namespaces denied).
  - **Optimization flags:** `hvc build` currently lowers `.hlv` to `.hln` and invokes `hlc --backend llvm -O2` (strict policy), whereas standalone **H** (`hlc 0.5.1`) runs with `-O3` and **C** (`gcc 14.2.0`) runs with `-O3 -std=c11 -pthread -lm`. Both `gcc` and `hlc` target baseline `x86_64` without `-march=native`.
  - **Bounds checking & pointer style:** Both H and HV compute workloads (`01`–`07`, `09`–`19`) use `@[nogc]` and raw `Ptr[T]` indexing (matching C); `08_binary_trees` and `20_mt_binary_trees` use the H BIBOP mark-and-sweep GC (`runtime/hl_gc.hln`) inside the locked-down Target sandbox, whereas C uses glibc `malloc`/`free` and V uses its default GC (`v -prod`).
  - **Compile time:** HV's `516 ms` median compile time reflects compiling the embedded `.rodata.hv_bc`/`.note.hv` C section object and lowering + compiling the Broker/Target runtime modules together with the benchmark via `hlc --backend llvm -O2`.
  - **Platform & Hardware:** Linux `7.3.4+deb13-amd64` `x86_64`, `AMD Ryzen 9 7950X 16-Core Processor` (16 cores / 32 threads).

### Toolchain Versions

| Language | Compiler & Flags | Version |
| :--- | :--- | :--- |
| **C** | `gcc -O3 -std=c11 -pthread -lm` | `gcc (Debian 14.2.0-19) 14.2.0` |
| **H** | `hlc -O3` (LLVM backend) | `hlc 0.5.1` |
| **HV** | `hvc build <file.hlv> -o <out>` (strict policy, LLVM `-O2`, dual-plane) | `hvc 0.0.1` (`7cdc3ce`) |
| **V** | `v -prod` | `V 0.5.3 c5e0272` |

### Overall Geometric Mean vs C (`gcc -O3` = `1.000x`, Lower Is Faster)

| Rank | Language | All 20 Geomean | ST (`01`–`15`) | MT (`16`–`20`) | Fastest in Row | Median Compile | Median Size |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | H (`hlc -O3`) | `0.990x` | `0.947x` | `1.128x` | 4 | `56.2 ms` | `145.4 KiB` |
| 2 | **HV (`hvc`, LLVM `-O2`)** | **`0.998x`** | **`0.955x`** | **`1.141x`** | **5** | **`516.3 ms`** | **`192.9 KiB`** |
| 3 | C (`gcc -O3`) | `1.000x` | `1.000x` | `1.000x` | 9 | `58.4 ms` | `15.9 KiB` |
| 4 | V (`v -prod`) | `1.329x` | `1.241x` | `1.634x` | 2 | `147.5 ms` | `792.8 KiB` |

Across all 20 cold-start benchmarks, **HV** averages **`1.009x` of standalone H** (`1.008x` on single-threaded `01`–`15`, `1.012x` on 16-worker multi-threaded `16`–`20`) while enforcing dual-plane isolation (`seccomp-bpf` + Landlock) on every run.

### 4-Language Cold-Start Results (5-Sample Medians, Lower Is Faster)

| Benchmark | C (`gcc -O3`) | H (`hlc -O3`) | **HV (`hvc`)** | V (`v -prod`) | HV / C | HV / H |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `01_sieve` | 84.29 ms | 70.58 ms | **68.64 ms** | 84.03 ms | `0.81x` | `0.97x` |
| `02_nbody` | 762.65 ms | 752.70 ms | **752.14 ms** | 3233.94 ms | `0.99x` | `1.00x` |
| `03_matmul` | 18.38 ms | 19.10 ms | **19.54 ms** | 18.71 ms | `1.06x` | `1.02x` |
| `04_mandelbrot` | 770.02 ms | 823.46 ms | **824.39 ms** | 775.61 ms | `1.07x` | `1.00x` |
| `05_quicksort` | 89.24 ms | 89.58 ms | **89.56 ms** | 91.73 ms | `1.00x` | `1.00x` |
| `06_sha256` | 282.26 ms | 334.32 ms | **339.95 ms** | 300.32 ms | `1.20x` | `1.02x` |
| `07_hashmap` | 122.75 ms | 124.06 ms | **121.45 ms** | 120.05 ms | `0.99x` | `0.98x` |
| `08_binary_trees` | 145.37 ms | 84.89 ms | **82.38 ms** | 139.59 ms | `0.57x` | `0.97x` |
| `09_json_parse` | 10.05 ms | 8.82 ms | **9.28 ms** | 10.01 ms | `0.92x` | `1.05x` |
| `10_dijkstra` | 91.31 ms | 90.67 ms | **98.02 ms** | 281.04 ms | `1.07x` | `1.08x` |
| `11_fft` | 81.19 ms | 72.52 ms | **71.56 ms** | 77.32 ms | `0.88x` | `0.99x` |
| `12_raytrace` | 16.80 ms | 16.59 ms | **16.38 ms** | 23.20 ms | `0.98x` | `0.99x` |
| `13_lz77` | 33.66 ms | 34.43 ms | **35.06 ms** | 46.71 ms | `1.04x` | `1.02x` |
| `14_blake3` | 127.77 ms | 139.84 ms | **140.05 ms** | 130.46 ms | `1.10x` | `1.00x` |
| `15_regex_nfa` | 387.17 ms | 310.73 ms | **320.78 ms** | 388.71 ms | `0.83x` | `1.03x` |
| `16_mt_mandelbrot` | 206.76 ms | 219.79 ms | **220.08 ms** | 244.44 ms | `1.06x` | `1.00x` |
| `17_mt_matmul` | 18.97 ms | 18.33 ms | **17.90 ms** | 17.46 ms | `0.94x` | `0.98x` |
| `18_mt_raytrace` | 71.91 ms | 68.75 ms | **74.62 ms** | 104.86 ms | `1.04x` | `1.09x` |
| `19_mt_blake3` | 23.06 ms | 27.63 ms | **27.88 ms** | 24.77 ms | `1.21x` | `1.01x` |
| `20_mt_binary_trees` | 51.42 ms | 79.67 ms | **78.78 ms** | 351.47 ms | `1.53x` | `0.99x` |

### HV Per-Benchmark Stats (`hvc 0.0.1`, `7cdc3ce`)

| Benchmark | Median | Min – Max | SD | p95 | Ratio vs C | Compile | Size | Parity Checksum |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `01_sieve` | **68.64 ms** | 66.98 – 72.38 ms | 2.07 ms | 71.66 ms | `0.81x` | `545.0 ms` | `192.9 KiB` | `RESULT=5761455:17422162` |
| `02_nbody` | **752.14 ms** | 747.00 – 757.12 ms | 4.59 ms | 756.98 ms | `0.99x` | `505.4 ms` | `192.9 KiB` | `RESULT=-169031665` |
| `03_matmul` | **19.54 ms** | 18.57 – 21.03 ms | 0.88 ms | 20.77 ms | `1.06x` | `495.4 ms` | `192.9 KiB` | `RESULT=26242188:15750000` |
| `04_mandelbrot` | **824.39 ms** | 822.31 – 825.81 ms | 1.39 ms | 825.54 ms | `1.07x` | `501.1 ms` | `192.9 KiB` | `RESULT=1594960:14681621457362101993` |
| `05_quicksort` | **89.56 ms** | 89.19 – 91.70 ms | 1.08 ms | 91.50 ms | `1.00x` | `506.2 ms` | `192.9 KiB` | `RESULT=1:19606741146561:9231308693830019223:18446737634249660920` |
| `06_sha256` | **339.95 ms** | 336.18 – 345.38 ms | 4.28 ms | 345.38 ms | `1.20x` | `531.5 ms` | `192.9 KiB` | `RESULT=52bc53846995fd9be5576e1806b9aa336ed6c8a7ca6dba6ee19ca791617d1a53` |
| `07_hashmap` | **121.45 ms** | 117.45 – 126.91 ms | 3.60 ms | 126.26 ms | `0.99x` | `516.6 ms` | `192.9 KiB` | `RESULT=1500000:1500000:5625008250000` |
| `08_binary_trees` | **82.38 ms** | 81.12 – 85.87 ms | 1.94 ms | 85.33 ms | `0.57x` | `514.9 ms` | `192.9 KiB` | `RESULT=262143:14592688:131071` |
| `09_json_parse` | **9.28 ms** | 9.05 – 9.89 ms | 0.39 ms | 9.85 ms | `0.92x` | `551.9 ms` | `196.9 KiB` | `RESULT=200000:3250000:4999950000:4999950000:66666` |
| `10_dijkstra` | **98.02 ms** | 92.68 – 99.92 ms | 2.78 ms | 99.65 ms | `1.07x` | `516.0 ms` | `192.8 KiB` | `RESULT=1301433947 4191` |
| `11_fft` | **71.56 ms** | 70.68 – 74.25 ms | 1.51 ms | 74.10 ms | `0.88x` | `497.8 ms` | `197.0 KiB` | `RESULT=3998720:789757` |
| `12_raytrace` | **16.38 ms** | 16.12 – 16.82 ms | 0.28 ms | 16.75 ms | `0.98x` | `514.2 ms` | `201.0 KiB` | `RESULT=9817260:12124669:15460613` |
| `13_lz77` | **35.06 ms** | 34.59 – 35.88 ms | 0.50 ms | 35.80 ms | `1.04x` | `527.7 ms` | `196.9 KiB` | `RESULT=1843973:6235489784869813101` |
| `14_blake3` | **140.05 ms** | 136.96 – 141.37 ms | 2.05 ms | 141.28 ms | `1.10x` | `536.8 ms` | `196.9 KiB` | `RESULT=4ec337e3aad2c0aaa15e0b62f2e7d10c41aba0c3a4fa48f439e41c686e797ca7` |
| `15_regex_nfa` | **320.78 ms** | 319.52 – 354.78 ms | 15.21 ms | 348.37 ms | `0.83x` | `534.8 ms` | `192.9 KiB` | `RESULT=99806:12534607399846086761` |
| `16_mt_mandelbrot` | **220.08 ms** | 219.39 – 220.77 ms | 0.62 ms | 220.72 ms | `1.06x` | `506.9 ms` | `192.9 KiB` | `RESULT=6380124:1738002543:16431120539883852268` |
| `17_mt_matmul` | **17.90 ms** | 16.10 – 23.59 ms | 2.90 ms | 22.74 ms | `0.94x` | `528.9 ms` | `192.9 KiB` | `RESULT=2000000:148533203` |
| `18_mt_raytrace` | **74.62 ms** | 66.07 – 81.73 ms | 5.72 ms | 80.44 ms | `1.04x` | `530.3 ms` | `201.0 KiB` | `RESULT=39265129:48494499:61838188` |
| `19_mt_blake3` | **27.88 ms** | 24.58 – 29.01 ms | 1.86 ms | 28.84 ms | `1.21x` | `544.6 ms` | `197.0 KiB` | `RESULT=7e55f4b606e0aa92765d4bddc23eedee246c3007f5f09ea69c06433f806f1d2c:4276244280556121230` |
| `20_mt_binary_trees` | **78.78 ms** | 68.30 – 94.63 ms | 10.67 ms | 91.52 ms | `1.53x` | `507.1 ms` | `192.9 KiB` | `RESULT=262143:29185376:131071` |

---

## Dual-Plane Boot Overhead (`empty_main`, `50` Timed Runs)

To isolate HV's fixed startup cost from benchmark compute time, an empty `main() -> I32` binary (returning `0` immediately) was timed on the same machine (`warmup = 5`, `runs = 50`, wall-clock medians):

| Language | Median Startup | Notes |
| :--- | ---: | :--- |
| **V** (`v -prod`) | `0.437 ms` | Single process |
| **C** (`gcc -O3`) | `0.452 ms` | Single process |
| **H** (`hlc -O3`) | `0.538 ms` | Single process |
| **HV** (`hvc`, strict) | **`0.999 ms`** | Full `_hv_entry`: HVBC BLAKE3 verify + `AF_UNIX` + shm + `fork()` + `seccomp-bpf` + Landlock |

Net dual-plane sandbox boot cost over standalone **H** is **`~0.46 ms`** per process invocation. Once inside the locked-down Target process, steady-state compute runs at native LLVM speed (`1.00x` parity with **H** on pure compute workloads; short ~9–20 ms binaries absorb the ~0.46 ms boot cost in cold-start runs).

---

## Reproducing Locally

```bash
git clone https://github.com/hlangdev/hbench.git
cd hbench
python3 scripts/run.py --langs c,h,hv,v --mode cold --warmup 1 --runs 5
# Or using the native H harness:
make build
./build/hlbench all --langs c,h,hv,v --warmup 1 --runs 5 --compile-time --binary-size
```
