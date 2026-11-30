====================================================================================
  PrimeLister v4.5.2 Universal — Build & Usage Guide (Visual Studio 2022 / 2026)
====================================================================================

Was dieses Paket enthaelt
-------------------------
  pl_common.h          Gemeinsame Typen, Zahl-Parser (1e9, 10B, 500M), HostArena
  pl_cpu_engine.h      Zero-Lock Mod-30 CPU-Sieb + SIMD-Extraktor ([A, B]-faehig)
  pl_cpu_scalar.cpp    TU 1: Baseline x64 / SSE2 (laeuft auf JEDER x64-CPU)
  pl_cpu_avx2.cpp      TU 2: AVX2 + POPCNT (wird mit /arch:AVX2 uebersetzt)
  pl_cpu_avx512.cpp    TU 3: AVX-512F/BW/VL (wird mit /arch:AVX512 uebersetzt)
  pl_cpu_dispatch.h/.cpp  Runtime-CPUID + OS-XSAVE Dispatcher (kein Illegal Instruction!)
  pl_cuda.h / pl_cuda.cu  CUDA Engine v4.5.2 (L2-Bypass-Wakeup, Persistent-Worker
                          Single-Pass Look-Back VRAM, [A, B]-Intervall-Support)
  pl_cuda_stub.cpp     Fallback-Datei fuer reine CPU-Builds ohne CUDA Toolkit
  pl_engine.h/.cpp     Hardware-Adaptiver Dispatcher, Streaming-Export (.bin/.txt/.tsv),
                       eingebaute Verifikations-Suite & Hardware-Benchmark
  main.cpp             Interaktives Konsolen-Menue (Doppelklick) + volle CLI
  build_vs_universal.bat  1-Klick-Build fuer die VS x64 Native Tools Command Prompt
  CMakeLists.txt       Erzeugt automatisch eine fertige Visual-Studio-.sln/.vcxproj

====================================================================================
Variante A: 1-Klick-Build (am schnellsten)
====================================================================================
1. Oeffne "x64 Native Tools Command Prompt for VS 2022" (oder VS 2026).
2. Wechsle mit `cd` in den entpackten Ordner.
3. Starte:
      build_vs_universal.bat
   -> Erzeugt `PrimeLister_v4.5_Universal.exe` mit statischer CUDA-Runtime
      (`cudart_static.lib`), Multi-Arch-Fatbin (SM 7.5/8.6/8.9/12.0 + PTX)
      und sauber getrennten Per-File-ISA-Flags.
   -> Keine `cudart64_*.dll` noetig; startet auch auf PCs OHNE NVIDIA-GPU/Treiber!

====================================================================================
Variante B: Manuell in der Visual Studio GUI (Release x64)
====================================================================================
1. Neues leeres C++-Konsolenprojekt (x64) anlegen -> CUDA Build Customization
   aktivieren (Projekt -> Buildabhaengigkeiten -> Buildanpassungen -> CUDA 13.x).
2. Folgende Quelldateien hinzufuegen (OHNE pl_cuda_stub.cpp!):
      main.cpp
      pl_engine.cpp
      pl_cpu_dispatch.cpp
      pl_cpu_scalar.cpp
      pl_cpu_avx2.cpp
      pl_cpu_avx512.cpp
      pl_cuda.cu
3. Projekt-weite Einstellungen (Release | x64):
   - C/C++ -> Optimierung: Geschwindigkeit maximieren (/O2), Systeminterne (/Oi)
   - C/C++ -> Sprache: ISO C++17 (/std:c++17), OpenMP-Unterstuetzung: LLVM (/openmp:llvm)
   - C/C++ -> Codegenerierung -> Erweiterter Befehlssatz: NICHT FESTGELEGT (Baseline!)
     (WICHTIG: Global KEIN /arch:AVX512 setzen, sonst stuerzt die EXE auf aelteren CPUs ab!)
   - CUDA C/C++ -> Device -> Code Generation:
       compute_75,sm_75;compute_86,sm_86;compute_89,sm_89;compute_120,sm_120;compute_75,compute_75
   - Linker -> Eingabe -> Zusaetzliche Abhaengigkeiten:
       cudart_static.lib
     (statt cudart.lib -> dann braucht die EXE keine CUDA-DLL auf Zielrechnern!)
4. Per-File ISA-Flags setzen (Rechtsklick auf die einzelne Datei -> Eigenschaften):
   - `pl_cpu_avx2.cpp`   -> C/C++ -> Codegenerierung -> Erweiterter Befehlssatz: AVX2 (/arch:AVX2)
   - `pl_cpu_avx512.cpp` -> C/C++ -> Codegenerierung -> Erweiterter Befehlssatz: AVX-512 (/arch:AVX512)
   Alle anderen `.cpp`-Dateien bleiben auf Baseline!

====================================================================================
Variante C: CMake -> Fertige Visual Studio Solution (.sln)
====================================================================================
   cmake -B build -A x64
   cmake --build build --config Release

====================================================================================
CLI-Beispiele
====================================================================================
  PrimeLister_v4.5_Universal.exe                          (Interaktives Menue)
  PrimeLister_v4.5_Universal.exe --info                   (Hardware-Diagnose)
  PrimeLister_v4.5_Universal.exe --verify deep            (22 Randfaelle + ISA/GPU + pi(10^10))
  PrimeLister_v4.5_Universal.exe --bench                  (100M..10B Hardware-Benchmark)
  PrimeLister_v4.5_Universal.exe --limit 10B --mode count (Zaehlen bis 10 Mrd.)
  PrimeLister_v4.5_Universal.exe --limit 10B --mode vram  (1-Pass VRAM Materialisierung)
  PrimeLister_v4.5_Universal.exe --from 1e9 --to 1.1e9 --out slice.tsv --format tsv
  PrimeLister_v4.5_Universal.exe --limit 1B --out primes_1B.bin --format bin
  PrimeLister_v4.5_Universal.exe --limit 1B --no-gpu --isa avx2




****************************************************************************************************************


====================================================================================
  PrimeLister v4.5.2 Universal -- Build & Usage Guide (Visual Studio 2022 / 2026)
====================================================================================

Package Contents
----------------
  pl_common.h             Shared types, number parser (1e9, 10B, 500M), HostArena
  pl_cpu_engine.h         Zero-Lock Mod-30 CPU sieve + SIMD extractor ([A, B] support)
  pl_cpu_scalar.cpp       TU 1: Baseline x64 / SSE2 (runs on ANY x64 CPU)
  pl_cpu_avx2.cpp         TU 2: AVX2 + POPCNT (compiled with /arch:AVX2)
  pl_cpu_avx512.cpp       TU 3: AVX-512F/BW/VL (compiled with /arch:AVX512)
  pl_cpu_dispatch.h/.cpp  Runtime CPUID + OS XSAVE dispatcher (no Illegal Instruction!)
  pl_cuda.h / pl_cuda.cu  CUDA Engine v4.5.2 (L2-bypass wakeup, Persistent-Worker
                          Single-Pass Look-Back VRAM, [A, B] interval support)
  pl_cuda_stub.cpp        Fallback file for CPU-only builds without the CUDA Toolkit
  pl_engine.h/.cpp        Hardware-adaptive dispatcher, streaming export (.bin/.txt/.tsv),
                          built-in verification suite & hardware benchmark
  main.cpp                Interactive console menu (double-click) + full CLI
  build_vs_universal.bat  1-click build script for VS x64 Native Tools Command Prompt
  CMakeLists.txt          Automatically generates a Visual Studio .sln/.vcxproj

====================================================================================
Option A: 1-Click Build (Fastest)
====================================================================================
1. Open "x64 Native Tools Command Prompt for VS 2022" (or VS 2026).
2. Navigate to the extracted folder using `cd`.
3. Run:
      build_vs_universal.bat
   -> Builds `PrimeLister_v4.5_Universal.exe` with the static CUDA runtime
      (`cudart_static.lib`), multi-architecture fatbin (SM 7.5/8.6/8.9/12.0 + PTX),
      and strictly separated per-file ISA flags.
   -> No `cudart64_*.dll` required; also runs on PCs WITHOUT an NVIDIA GPU or driver!

====================================================================================
Option B: Manual Setup in the Visual Studio GUI (Release x64)
====================================================================================
1. Create a new empty C++ Console Project (x64) -> enable CUDA Build Customizations
   (Project -> Build Dependencies -> Build Customizations -> CUDA 13.x).
2. Add the following source files (WITHOUT pl_cuda_stub.cpp!):
      main.cpp
      pl_engine.cpp
      pl_cpu_dispatch.cpp
      pl_cpu_scalar.cpp
      pl_cpu_avx2.cpp
      pl_cpu_avx512.cpp
      pl_cuda.cu
3. Project-wide settings (Release | x64):
   - C/C++ -> Optimization: Maximize Speed (/O2), Enable Intrinsic Functions (/Oi)
   - C/C++ -> Language: ISO C++17 Standard (/std:c++17), OpenMP Support: LLVM (/openmp:llvm)
   - C/C++ -> Code Generation -> Enable Enhanced Instruction Set: Not Set (Baseline!)
     (IMPORTANT: Do NOT set /arch:AVX512 globally, or the EXE will crash on older CPUs!)
   - CUDA C/C++ -> Device -> Code Generation:
       compute_75,sm_75;compute_86,sm_86;compute_89,sm_89;compute_120,sm_120;compute_75,compute_75
   - Linker -> Input -> Additional Dependencies:
       cudart_static.lib
     (instead of cudart.lib -> the EXE will not require any CUDA DLL on target PCs!)
4. Set per-file ISA flags (Right-click individual file -> Properties):
   - `pl_cpu_avx2.cpp`   -> C/C++ -> Code Generation -> Enable Enhanced Instruction Set: AVX2 (/arch:AVX2)
   - `pl_cpu_avx512.cpp` -> C/C++ -> Code Generation -> Enable Enhanced Instruction Set: AVX-512 (/arch:AVX512)
   Leave all other `.cpp` files on Baseline!

====================================================================================
Option C: CMake -> Ready-to-Use Visual Studio Solution (.sln)
====================================================================================
   cmake -B build -A x64
   cmake --build build --config Release

====================================================================================
CLI Examples
====================================================================================
  PrimeLister_v4.5_Universal.exe                          (Interactive menu)
  PrimeLister_v4.5_Universal.exe --info                   (Hardware diagnostics)
  PrimeLister_v4.5_Universal.exe --verify deep            (22 edge cases + ISA/GPU + pi(10^10))
  PrimeLister_v4.5_Universal.exe --bench                  (100M..10B hardware benchmark)
  PrimeLister_v4.5_Universal.exe --limit 10B --mode count (Count primes up to 10 billion)
  PrimeLister_v4.5_Universal.exe --limit 10B --mode vram  (1-Pass VRAM materialization)
  PrimeLister_v4.5_Universal.exe --from 1e9 --to 1.1e9 --out slice.tsv --format tsv
  PrimeLister_v4.5_Universal.exe --limit 1B --out primes_1B.bin --format bin
  PrimeLister_v4.5_Universal.exe --limit 1B --no-gpu --isa avx2
