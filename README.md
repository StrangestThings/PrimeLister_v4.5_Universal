\# PrimeLister v4.5.2 Universal



\*\*PrimeLister\*\* is a standalone, zero-dependency, hardware-adaptive C++17 / NVIDIA CUDA prime number engine for exact prime counting, in-memory 64-bit materialization (GPU VRAM or Host RAM), and chunked streaming file export over arbitrary 64-bit intervals $\[A, B]$.



Compiled into a single self-adapting binary, PrimeLister detects CPU SIMD capabilities (`AVX-512` / `AVX2` / `Scalar SSE2`), logical threads, system RAM, and CUDA GPU hardware (`SM 7.5` Turing through `SM 12.0` Blackwell and forward-compatible PTX) at runtime — with transparent multi-core CPU fallback on machines without an NVIDIA GPU or driver.



\---



\## Key Features



\* \*\*Runtime CPUID + OS XSAVE Dispatch:\*\* Separate translation units (`pl\_cpu\_scalar.cpp`, `pl\_cpu\_avx2.cpp`, `pl\_cpu\_avx512.cpp`) prevent `Illegal Instruction` crashes on older x64 CPUs while utilizing full AVX-512 `\_mm512\_mask\_compressstoreu\_epi64` extraction where available.

\* \*\*CUDA v4.5.2 GPU Engine:\*\*

&#x20; \* \*\*L2-Adaptive Modulo-30 Presieve:\*\* 8-pattern tier (primes `7–109`) for GPUs with $\\ge 12\\text{ MiB}$ L2 cache; automatic 6-pattern fallback (`7–83`) for smaller-L2 GPUs.

&#x20; \* \*\*Warp-LPT Small-Prime Load Balancing:\*\* Longest-Processing-Time-First warp packing with 4×-unrolled crossing lanes (`p <= 4096`) and Shared-Memory wheel lookup tables (`p > 4096`).

&#x20; \* \*\*Single-Pass Persistent-Worker Decoupled-Look-Back VRAM Kernel:\*\* Materializes sorted 64-bit prime arrays directly into GPU VRAM in one pass (`48,628 B` static Shared Memory, strictly resident worker wave, 128-bit streaming `\_\_stcs` GDDR bursts) without WDDM preemption stalls.

&#x20; \* \*\*L2-Bypassing P0 Clock Conditioning:\*\* Dynamic $4\\times\\text{L2}$ wakeup buffer (`144 MiB` on 36 MiB L2 GPUs) forces GDDR memory out of P5/P8 idle power states prior to timed execution.

&#x20; \* \*\*Static CUDA Runtime:\*\* Links `cudart\_static.lib` (no `cudart64\_\*.dll` required on target systems).

\* \*\*GPU+CPU Hybrid `HostArena`:\*\* 4-slot pinned-memory asynchronous ring buffer overlapping GPU sieving, PCIe D2H transfers, and parallel CPU SIMD extraction into a reusable page-aligned memory arena (`VirtualAlloc` / `mmap`).

\* \*\*Arbitrary Interval `\[A, B]` \& Streaming File Export:\*\* Exports primes to `.bin` (raw `uint64\_t`), `.txt`, or `.tsv` in bounded memory with separate \*\*Compute Time\*\*, \*\*File I/O\*\*, and \*\*Total Time\*\* reporting.

\* \*\*Built-In Verification Suite (`--verify deep`):\*\* Validates 22 interval boundary cases against a deterministic 64-bit Miller-Rabin oracle, 1:1 byte-exact Cross-ISA \& GPU equality, and OEIS A006880 $\\pi(10^k)$ counts.



\---



\## Benchmark Summary



Matched head-to-head campaign (30 November 2026) against \*\*primesieve 12.18\*\* on an \*\*AMD Ryzen 9 9955HX\*\* (16C / 32T) + \*\*NVIDIA GeForce RTX 5070 Ti Laptop GPU\*\* (SM 12.0, 46 SMs, 36 MB L2, 11.91 GB VRAM), Windows 11, MSVC 195136257 (1,830 timed invocations, 225 warm-ups across `10M–15B`):



| Workload \& Backend | Limit $N$ | Median Time | Median Rate | vs. primesieve 12.18 |

|---|---:|---:|---:|---:|

| \*\*GPU Count-Only\*\* (`v4.5.2`) | `2B` | `0.69 ms` | \*\*142.15 B/s\*\* | \*\*26.54×\*\* (`primesieve\_Cnt\_MT`) |

| \*\*GPU Count-Only\*\* (`v4.5.2`) | `10B` | `3.72 ms` | \*\*122.23 B/s\*\* | \*\*18.74×\*\* (`primesieve\_Cnt\_MT`) |

| \*\*GPU Count-Only\*\* (`v4.5.2`) | `15B` | `5.83 ms` | \*\*115.02 B/s\*\* | \*\*17.56×\*\* (`primesieve\_Cnt\_MT`) |

| \*\*GPU Single-Pass VRAM\*\* (`v4.5.2`) | `10B` | `10.25 ms` | \*\*44.39 B/s\*\* (`355.2 GB/s`) | \*\*17.26×\*\* (`primesieve\_OMP\_MT`) |

| \*\*GPU Single-Pass VRAM\*\* (`v4.5.2`) | `15B` | `17.28 ms` | \*\*38.78 B/s\*\* (`43.36 B/s` peak) | \*\*15.23×\*\* (`primesieve\_OMP\_MT`) |

| \*\*Hybrid Host-RAM Arena\*\* (`HybArena`, 32T) | `10B` | `150.49 ms` | \*\*3.024 B/s\*\* (CV 1.47%) | \*\*1.18×\*\* (`primesieve\_OMP\_MT`) |

| \*\*Hybrid Host-RAM Arena\*\* (`HybArena`, 32T) | `15B` | `230.05 ms` | \*\*2.913 B/s\*\* (CV 2.50%) | \*\*1.14×\*\* (`primesieve\_OMP\_MT`) |



\### Extended Standalone GPU Counting (`PrimeLister\_v4.5\_Universal.exe`, OEIS A006880 Verified)



| Limit $N$ | Exact $\\pi(N)$ | Elapsed Time | Throughput | Sieve Rate |

|---|---:|---:|---:|---:|

| $10^9$ (`1B`) | `50,847,534` | `0.3445 ms` | \*\*147.60 B/s\*\* | `2,902.8 B ints/s` |

| $10^{10}$ (`10B`) | `455,052,511` | `3.6803 ms` | \*\*123.65 B/s\*\* | `2,717.2 B ints/s` |

| $10^{11}$ (`100B`) | `4,118,054,813` | `55.188 ms` | \*\*74.62 B/s\*\* | `1,812.0 B ints/s` |

| $10^{12}$ (`1T`) | `37,607,912,018` | `1,079.256 ms` | \*\*34.85 B/s\*\* | `926.6 B ints/s` |



\*Note: Native single-thread `primesieve` remains faster than single-thread CPU PrimeLister (`0.407` vs. `0.328 B/s` median at `15B`). Full methodology, raw logs, and limitations are documented in `PrimeLister\_Technical\_Report\_v4.5.2\_Rev4.0.pdf`.\*



\---



\## Building from Source



\### Option A: Windows 1-Click Build (Visual Studio 2022 / 2026)

Open \*\*x64 Native Tools Command Prompt for VS 2022/2026\*\* in the repository folder and run:

```cmd

build\_vs\_universal.bat

