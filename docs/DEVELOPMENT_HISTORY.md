# RetroPort64 — Development History

[Back to Project Overview](../README.md)

## 1. Introduction

RetroPort64 originated in November 2026 as an independent research initiative investigating software portability, static recompilation and performance optimization on legacy 64-bit computing architectures.

The project follows an experimental engineering methodology, combining low-level programming, performance analysis, incremental optimization and AI-assisted software development.

This document records major research milestones, technical decisions and lessons learned.

## 2. November 2026 — Initial Research

The initial research focused on understanding legacy software architecture and its computational requirements.

Research activities included:

- Binary structure analysis.
- Memory organization.
- Instruction execution.
- Pointer table analysis.
- Graphics processing concepts.
- Animation structures.
- Diagnostic tool development using Python.

The primary objective was to identify architectural differences between legacy computing systems and evaluate alternative execution strategies.

## 3. November 28, 2026 — Architectural Transition

Early experiments relied heavily on instruction interpretation.

Performance limitations motivated a transition toward static recompilation and native execution.

Research priorities became:

- Reducing instruction interpretation overhead.
- Increasing native execution coverage.
- Preserving execution consistency.
- Identifying frequently executed routines.
- Establishing performance measurement tools.
- Investigating hardware-specific acceleration.

This transition established the foundation for subsequent development.

## 4. NR27 — Experimental Baseline

The NR27B milestone established a development baseline based on observed visual performance.

Subsequent experiments introduced standardized benchmarking to improve comparisons between development iterations.

Key decisions:

- Preserve validated development baselines.
- Evaluate performance changes incrementally.
- Separate experimental builds from validated builds.
- Monitor potential performance regressions.
- Reduce dependence on subjective performance assessments.

## 5. December 5, 2026 — NR30 Audio Research

The NR30 research phase focused on audio processing efficiency and audiovisual synchronization.

Research objectives included:

- Reducing audio processing overhead.
- Preserving audio duration.
- Improving synchronization.
- Evaluating memory and storage trade-offs.
- Maintaining stable playback timing.

An experimental audio configuration was accepted following manual evaluation.

The audio configuration was subsequently preserved while research shifted toward CPU and graphics optimization.

## 6. December 6–7, 2026 — NR31 to NR45

This phase introduced more detailed performance profiling and hardware-oriented optimization.

Research areas included:

- Native function profiling.
- CPU execution coverage.
- Runtime telemetry.
- Graphics preparation overhead.
- Memory footprint analysis.
- Hardware-assisted graphics processing.
- AI-assisted diagnostic analysis.

Experimental changes were evaluated against memory constraints and existing performance baselines.

Some experiments were rejected because their memory requirements exceeded predefined limits.

This established the importance of balancing processing performance with available memory.

## 7. December 9, 2026 — NR49B

NR49B became a new experimental development baseline.

Reported benchmark results:

| Metric | Result |
|---|---:|
| Overall logic throughput | 75.6 FPS |
| Overall video throughput | 37.8 FPS |
| High-complexity logic throughput | 40.4 FPS |
| High-complexity video throughput | 20.2 FPS |
| High-complexity frame processing time | 24.71 ms |
| Native CPU processing time in high-complexity test | 11.31 ms |
| Video preparation time in high-complexity test | 10.17 ms |
| Static memory footprint | 4,055,468 bytes |

Research improvements included graphics structure processing, native execution optimization and static memory reduction.

The results highlighted the importance of distinguishing logic throughput from actual video frame throughput.

## 8. December 12, 2026 — NR60M

NR60M introduced a full-frame rendering research baseline with expanded memory support and persistent graphics caching.

Key configuration characteristics:

- 8 MiB target memory configuration.
- 256 KiB persistent graphics cache.
- 1 MiB graphics tile storage configuration.
- Full-frame rendering.
- Native execution and graphics preparation profiling.

Reported benchmark results:

| Metric | Result |
|---|---:|
| Overall logic throughput | 52.2 FPS |
| Overall video throughput | 52.2 FPS |
| High-complexity video throughput | 34.6 FPS |
| High-complexity frame processing time | 28.84 ms |
| Native CPU processing time in high-complexity test | 10.00 ms |
| Video preparation time in high-complexity test | 14.95 ms |

These results indicate improved reported video throughput relative to the earlier experimental baseline.

However, rendering configurations differ between milestones. Consequently, the results must not be interpreted as a strictly controlled comparison without additional validation.

The remaining research priority is reducing graphics preparation and CPU processing overhead during computationally demanding scenes.

## 9. December 13, 2026 — Repository Establishment

The RetroPort64 repository was established to preserve original technical knowledge and document the engineering research process.

Initial repository objectives:

- Preserve development history.
- Establish an intellectual property policy.
- Document engineering methodologies.
- Record benchmark results.
- Share independently developed research.
- Support future technical collaboration.

### 9.1. NR60N–NR60P — Persistent Cache Research

The full-frame research line evaluated multi-way persistent texture caching and longer resource retention. NR60N TWOWAY reported 52.8 general and 37.7 late-demo video FPS. The NR60P FOURWAY reference uses four cache ways, 32-frame retention and 8 MiB target memory. In the December 13 paired diagnostic run, it achieved 53.460 general FPS, 37.726 late-demo FPS and 48.413 FPS across all 4,800 frames, with all frames rendered. Late-demo preparation cost was 12.701 ms versus the earlier NR60M report of 14.95 ms.

These are emulator-based descriptive observations across configurations. They do not establish isolated cache gains, complete behavioral equivalence or physical hardware performance.

### 9.2. NR61A — Compatibility-Layer Bypass Experiment

An experimental direct graphics memory write path was evaluated against NR60P. It completed the test with full-frame rendering but produced no meaningful speedup (37.687 late-demo FPS). An intermediate graphics-state hash matched while final debugger-read hashes differed, with cache coherence unresolved. A missing final benchmark display was observed in both configurations; the precise cause remains open.

Decision: retain NR61A as an unaccepted experiment, preserve NR60P as the comparison reference, and focus subsequent experiments on complete graphics preparation stages rather than isolated memory writes. See the [paired performance report](../benchmarks/PERFORMANCE_RESULTS.md#71-december-13-2026--nr60p-fourway-versus-nr61a-direct-vram).

### 9.3. NR61B and NR61C — Full-Frame Graphics Milestone

NR61B expanded RSP flip handling and improved cache allocation. The measured late-demo rate reached 39.029 FPS, with 11.861 ms graphics preparation. The maintainer selected NR61B as the development baseline.

NR61C introduced mixed-palette processing, bitmap allocation and preparation optimizations, plus an on-screen report using the existing framebuffer. It reached 41.271 late-demo FPS with 10.481 ms preparation. All 4,800 frames rendered; the two CPU-calculated graphics-state checkpoint hashes match the earlier NR60M values. The benchmark report was successfully presented. The worst 120-frame rate decreased to 22.561 FPS and general throughput fell slightly, so further regression investigation is needed.

NR61C is the latest measured candidate, not a claim of full behavioral equivalence. The next target is 45 FPS during the same late-demo workload, with separate heavier-scene and manual gameplay tests planned. See [performance results](../benchmarks/PERFORMANCE_RESULTS.md).

### December 19, 2026 — NR64L VRAM

The project adopted NR64L_VRAM_2_BENCH as its development baseline. Building on NR64I's audio changes, NR64L specialized VRAM writes and reached **50.758 FPS with audio** in the final 1,200 frames of the original demo. NR63G had measured 43.622 FPS in that segment. The next target is 55 FPS while improving the worst window and checking music and effects during play.

[Full benchmark and limitations](../benchmarks/PERFORMANCE_RESULTS.md)

## 10. Engineering Principles

The project follows these principles:

1. Measure before optimizing.
2. Preserve validated baselines.
3. Prioritize reproducible experiments.
4. Evaluate CPU, graphics and memory together.
5. Distinguish logic throughput from video throughput.
6. Validate performance without sacrificing execution consistency.
7. Document unsuccessful experiments as well as successful ones.
8. Respect intellectual property and third-party licenses.
9. Review AI-generated technical contributions before acceptance.

## 11. Current Research Objectives

- Achieve sustained real-time rendering performance approaching 60 FPS.
- Reduce graphics preparation overhead.
- Increase native execution efficiency.
- Improve persistent cache utilization.
- Reduce unnecessary memory operations.
- Preserve audiovisual synchronization.
- Establish stronger regression testing procedures.
- Validate performance on physical hardware.
- Improve research reproducibility through independent test workloads.

## 12. Research Limitations

Reported performance measurements are experimental.

Results have not been independently reproduced or comprehensively validated on physical target hardware.

Complete behavioral equivalence to reference implementations has not been established.

Benchmark results may vary according to rendering configuration, workload and execution environment.

## 13. Intellectual Property

This document records original research observations, engineering decisions and performance measurements.

No proprietary source code, commercial software binaries, extracted graphical assets or copyrighted audio materials are included.

All future publication must comply with the project's [Publication and Intellectual Property Policy](../PUBLICATION_POLICY.md).

---

**Project:** RetroPort64

**Maintainer:** Giovane Benetti

**Research started:** November 2026

**Last updated:** December 19, 2026
