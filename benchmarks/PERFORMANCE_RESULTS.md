# RetroPort64 — Performance Results and Benchmark Methodology

### Latest measured milestone — December 22, 2026

**NR65L ALL reached 55.268 FPS in the fight segment of the original KOF94 demo**, up 0.272 FPS from NR65J LINEFAST across frames 3,601–4,800. This is the first recorded result above 55 FPS in this segment of the audio-enabled FULL BENCH series.

| Build | Late-demo FPS |
|---|---:|
| NR63D | 42.340 |
| NR63E | 42.497 |
| NR63F | 42.811 |
| NR63G | 43.622 |
| NR64C | 50.251 |
| NR64D | 50.592 |
| NR64F | 50.258 |
| NR64G AUDIO_OFF | 51.875 |
| NR64H AUDIOFIX | 47.930 |
| NR64K IDLE22 | 50.565 |
| NR64L VRAM | 50.758 |
| NR65D WRAM16 | 54.699 |
| NR65J LINEFAST | 54.996 |
| NR65K SELECT | 54.996 |
| **NR65L ALL** | **55.268** |

Ares rendered all 4,800 frames at **56.006 FPS** overall. The worst window improved from 26.794 to 26.926 FPS. These measurements cover the original demo in the emulator. Performance may vary by stage, and physical console testing remains pending. NR64G was an audio-disabled diagnostic.

#### NR65L_ALL_2_BENCH · Original demo, 8 MiB, audio enabled

| Frames | Video FPS | Frame time | Native CPU | Video preparation |
|---|---:|---:|---:|---:|
| 1–3,600 | 56.257 | 17.776 ms | 5.228 ms | 4.074 ms |
| 3,601–4,800 | 55.268 | 18.094 ms | 7.959 ms | 6.681 ms |
| 1–4,800 | 56.006 | 17.855 ms | 5.910 ms | 4.726 ms |

The on-screen counter truncates the fight average to 55.26 FPS. The report measured 55.268310 FPS, compared with 54.996055 FPS for NR65J. Frame time fell by 0.090 ms in this segment. Reaching a 60 FPS average would require saving another 1.427 ms per frame.

NR65L ALL builds on NR65J LINEFAST and combines aligned 64-bit FIX comparisons, a direct path for sprite cache hits and shorter calls to native CPU flag helpers. Video preparation dropped by 0.098 ms per frame and native CPU time by 0.010 ms. The combined run cannot isolate the contribution of each change.

Both runs completed 4,800 frames. The checkpoint hashes (`F72B9047` and `417E38EB`), cache and RSP counters, CPU call counts and recorded audio events matched NR65J. Both reports retain the CPU call-count warning against the older NR64O reference. GDB reads may be affected by data-cache coherence. These checks do not establish complete audiovisual equivalence or sustained performance across stages.

### Previous milestone — December 19, 2026

#### NR64L_VRAM_2_BENCH · Original demo, 8 MiB, audio enabled

| Frames | Video FPS | Frame time | Native CPU | Video preparation |
|---|---:|---:|---:|---:|
| 1–3,600 | 55.574 | 17.994 ms | 5.791 ms | 4.179 ms |
| 3,601–4,800 | 50.758 | 19.701 ms | 8.878 ms | 6.882 ms |
| 1–4,800 | 54.286 | 18.421 ms | 6.563 ms | 4.855 ms |

The on-screen display truncates the late-demo reading to 50.75 FPS. The report gives 50.757912 FPS. The late-demo average would need to fall by 1.520 ms per frame to reach 55 FPS or 3.035 ms to reach 60 FPS.

NR64L builds on NR64I and specializes 16-bit VRAM register writes and paired 32-bit address/data writes. The late demo recorded 53,058 paired writes. Compared with NR64D, native CPU time fell by 0.091 ms per frame while video preparation stayed within 0.001 ms. This comparison covers multiple revisions and cannot isolate the effect of the VRAM changes.

The two VRAM checkpoints matched earlier runs (`F72B9047` and `417E38EB`). The audio log recorded 159 commands, four music requests and zero invalid pairs. These checks cannot establish visual equivalence or correct music timing. The GDB capture does not guarantee data-cache coherence.


[Project Overview](../README.md) | [Development History](../docs/DEVELOPMENT_HISTORY.md) | [System Architecture](../docs/SYSTEM_ARCHITECTURE.md)

## 1. Introduction

Performance analysis is a fundamental component of the RetroPort64 research initiative.

The project uses quantitative measurements to identify computational bottlenecks, evaluate optimization strategies and support engineering decisions.

This document consolidates reported experimental performance measurements, benchmark methodology and research acceptance criteria.

## 2. Benchmark Objectives

- Measure software execution throughput.
- Measure actual video rendering throughput.
- Identify CPU and graphics bottlenecks.
- Monitor memory consumption.
- Evaluate optimization effectiveness.
- Detect performance regressions.
- Preserve execution consistency.
- Establish reproducible experimental procedures.

## 3. Performance Indicators

| Indicator | Description |
|---|---|
| Logic FPS | Software logic updates processed per second |
| Video FPS | Video frames processed per second |
| Frame time | Processing duration per frame or logic iteration, as applicable |
| Native CPU time | Time attributed to native CPU execution |
| Graphics preparation time | Time attributed to graphics preparation |
| Static memory footprint | Memory allocated to executable code and static data |
| Cache hits | Successful cached resource retrievals |
| Cache misses | Resource retrievals requiring additional processing |
| Native execution coverage | Observed execution handled by native routines |
| Fallback frequency | Observed use of compatibility mechanisms |

Logic throughput and video throughput must be reported separately.

## 4. Benchmark Methodology

The research adopts the following experimental methodology:

1. Establish a development baseline.
2. Define the test workload.
3. Record the execution environment.
4. Record the rendering configuration.
5. Collect performance measurements.
6. Implement an experimental optimization.
7. Repeat the selected workload.
8. Compare performance indicators.
9. Investigate potential regressions.
10. Document results and limitations.

Controlled comparisons require equivalent workloads, timing configurations, instrumentation and rendering settings.

## 5. Development Baselines

| Milestone | Date | Research Focus |
|---|---|---|
| NR27B | November 2026 | Development baseline |
| NR30 | December 5, 2026 | Audio efficiency and synchronization |
| NR45 | December 2026 | Hardware acceleration and memory constraints |
| NR49B | December 9, 2026 | Native execution and graphics optimization |
| NR60M | December 12, 2026 | Full-frame rendering and persistent caching |

These identifiers represent internal experimental development milestones.

## 6. NR49B Reported Results

### Overall Performance

| Metric | Result |
|---|---:|
| Logic throughput | 75.6 FPS |
| Video throughput | 37.8 FPS |
| Static memory footprint | 4,055,468 bytes |

### High-Complexity Workload

| Metric | Result |
|---|---:|
| Logic throughput | 40.4 FPS |
| Video throughput | 20.2 FPS |
| Reported processing time | 24.71 ms |
| Native CPU execution | 11.31 ms |
| Graphics preparation | 10.17 ms |

The difference between logic and video throughput demonstrates the importance of measuring rendering performance independently.

## 7. NR60M Reported Results

### Overall Performance

| Metric | Result |
|---|---:|
| Logic throughput | 52.2 FPS |
| Video throughput | 52.2 FPS |

### High-Complexity Workload

| Metric | Result |
|---|---:|
| Logic throughput | 34.6 FPS |
| Video throughput | 34.6 FPS |
| Total frame processing | 28.84 ms |
| Native CPU execution | 10.00 ms |
| Graphics preparation | 14.95 ms |

### Experimental Configuration

| Parameter | Configuration |
|---|---:|
| Target memory | 8 MiB |
| Persistent graphics cache | 256 KiB |
| Graphics tile storage | 1 MiB |
| Rendering mode | Full-frame |

### 7.1. December 13, 2026 — NR60P FOURWAY versus NR61A DIRECT VRAM

The original paired diagnostic reports were reviewed. The profiler records accumulated CP0 Count ticks, converted here using the nominal NTSC rate of 46,875,000 ticks/s. Both builds reached 4,800 logic and 4,800 rendered frames; the first 3,600 form the general window and the final 1,200 form the late-demo window. Ares was used; these are not manual gameplay tests or physical hardware measurements.

Both builds reported 8 MiB memory, full-frame rendering, four cache ways and a 32-frame retention setting. The NR61A experiment bypasses selected compatibility-layer graphics memory operations. The comparison covers one reported paired run, not a statistical sample.

| Metric | NR60P FOURWAY (reference) | NR61A DIRECT VRAM (experiment) |
|---|---:|---:|
| General logic/video FPS | 53.460 | 53.486 |
| Late-demo logic/video FPS | 37.726 | 37.687 |
| Whole-run logic/video FPS | 48.413 | 48.412 |
| General frame time | 18.7054 ms | 18.6963 ms |
| Late-demo frame time | 26.5068 ms | 26.5343 ms |
| Late-demo total CPU | 12.1526 ms | 12.2148 ms |
| Late-demo native CPU | 10.0197 ms | 10.0970 ms |
| Late-demo interpreter | 0.7832 ms | 0.7824 ms |
| Late-demo graphics preparation | 12.70146 ms | 12.70247 ms |
| Late-demo display | 0.6809 ms | 0.6447 ms |
| Late-demo DMA | 0.1925 ms | 0.1923 ms |
| Worst 120-frame window | 24.155 FPS | 24.224 FPS |
| Worst window start frame | 121 | 121 |

The profiler derives graphics preparation by subtracting DMA, RDP wait and display timing from the video category. The late-demo native CPU and preparation categories together account for approximately 85.7% of the NR60P frame-time budget, assuming non-overlapping timing categories. The interpreter accounts for approximately 3.0%; eliminating that measured cost alone would not reach the target.

At approximately 59.19 FPS, the nominal budget is 16.90 ms. The NR60P late-demo frame time exceeds that budget by about 9.61 ms (36.3% reduction required). This is a theoretical budget, not a predicted optimization result.

**Integrity and telemetry caveats:** the intermediate graphics-state hash matched between builds. The final hashes read through the debugger differed; data-cache coherence was not established. Neither build displayed its final on-screen report, and both returned the same candidate exit-function address in the debugger. The precise failure cause is unconfirmed. The debugger also returned an active profiler flag and zero DMA hit/miss counts despite completed frame counters; these fields are not accepted as reliable end-state readings. No final equivalence claim is made.

**Decision:** the late-demo throughput change is approximately -0.10%, with no meaningful improvement demonstrated. Preserve NR60P as the next research reference; retain NR61A as an unaccepted experiment. Restore a trustworthy benchmark reporting path and validate cache-coherent state before accepting a new baseline.

### 7.2. Intermediate Cache Research

NR60N TWOWAY reported 52.8 general and 37.7 late-demo video FPS in full-frame mode. Later retention and four-way cache experiments evaluated reuse versus memory occupancy. NR60P achieved 53.46 and 37.73 FPS respectively. These descriptive results do not isolate associativity, retention, memory capacity or code-layout effects; repeated controlled experiments are still required.

### 7.3. December 13, 2026 — NR61B and NR61C: Native Graphics Progress

Reported Ares telemetry, nominal NTSC Count conversion, original demonstration, full-frame rendering, 8 MiB, four cache ways, age 32. Each configuration completed 4,800 rendered frames. These are individual reported runs, not a statistical sample.

| Metric | NR60P | NR61B RSP FLIP | NR61C NATIVE CACHE |
|---|---:|---:|---:|
| General FPS | 53.460 | 53.692 | 53.351 |
| Late-demo FPS | 37.726 | 39.029 | 41.271 |
| Whole-run FPS | 48.413 | 49.082 | 49.713 |
| Late-demo frame time (ms) | 26.5068 | 25.6221 | 24.2299 |
| Late-demo native CPU (ms) | 10.0197 | 10.0395 | 9.9861 |
| Late-demo graphics preparation (ms) | 12.70146 | 11.86134 | 10.48105 |
| Worst 120-frame window (FPS) | 24.155 | 24.153 | 22.561 |
| On-screen report | Missing | Missing | Presented |

NR61C improves late-demo FPS by approximately 5.74% relative to NR61B and 9.40% relative to NR60P. Its preparation cost is approximately 17.5% lower than NR60P. The worst window regresses about 6.6% relative to NR61B, and general FPS declines about 0.6%. The 45 FPS target requires approximately 2.01 ms less late-demo time (8.3%), assuming an equivalent workload.

| Cumulative graphics counter | NR60P | NR61B | NR61C |
|---|---:|---:|---:|
| RSP jobs | 31,532 | 40,932 | 45,634 |
| RSP rows | 2,397,502 | 3,040,745 | 4,093,201 |
| RSP source tiles | 119,081 | 154,405 | 208,796 |
| Mixed flip/palette fallback counter | 14,102 | 4,702 | 0 |
| Unsupported counter | 15,430 | 15,430 | 15,430 |
| Nonprepaid fallback counter | 29,860 | 29,860 | 29,860 |
| Pin conflicts | 32 | 32 | 81 |
| Peak persistent cache pages | 3,047 | 3,082 | 3,294 |

The NR61C report records 4,702 mixed-palette jobs, 4,644 horizontal-zoom rejections, zero mixed-span overflows and 18,387 bitmap allocations. Counters cover the whole benchmark and are not timings or necessarily disjoint categories. Debugger-read cache coherence remains a limitation. Multiple optimizations changed together, so individual contributions to throughput cannot be isolated.

The NR61C report status is 3 (presented), profiler active flag is 0, and its two CPU-calculated graphics-state hashes match the recorded NR60M checkpoints. These checks do not establish frame-by-frame visual or behavioral equivalence. The slowest-window start symbol was optimized out; the duration metric remains available.

Next: investigate horizontal zoom, nonprepaid fallback and pin conflicts; measure worst-window consistency; verify heavier workloads separately; preserve the successful reporting path. NR61B is the explicitly approved development baseline; NR61C is the latest measured candidate.

## 8. Descriptive Performance Comparison

| Metric | NR49B | NR60M | Observed Change |
|---|---:|---:|---:|
| Overall video FPS | 37.8 | 52.2 | +38.1% |
| High-complexity video FPS | 20.2 | 34.6 | +71.3% |
| High-complexity native CPU time | 11.31 ms | 10.00 ms | -11.6% |

The relative changes are calculated from the reported measurements.

The milestones use different rendering configurations and system implementations.

Consequently, these results represent descriptive changes between experimental configurations rather than controlled measurements of isolated optimization gains.

The lower overall logic throughput in NR60M must also be considered when evaluating the architectural trade-offs.

## 9. NR60M Processing Time Analysis

| Processing Category | Time | Estimated Share |
|---|---:|---:|
| Native CPU execution | 10.00 ms | 34.7% |
| Graphics preparation | 14.95 ms | 51.8% |
| Remaining measured time | 3.89 ms | 13.5% |
| Total | 28.84 ms | 100% |

The remaining time is calculated by subtracting the two reported processing categories from the total.

This breakdown assumes that measurement categories are additive and do not overlap. The original instrumentation must be reviewed to confirm this assumption.

Graphics preparation represents a major candidate for further optimization.

## 10. Real-Time Performance Targets

| Target Frame Rate | Frame Time Budget |
|---|---:|
| 30 FPS | 33.33 ms |
| 40 FPS | 25.00 ms |
| 45 FPS | 22.22 ms |
| 50 FPS | 20.00 ms |
| 55 FPS | 18.18 ms |
| 60 FPS | 16.67 ms |

Based on the reported high-complexity processing time of 28.84 ms, reaching a 60 FPS processing budget would require an approximate reduction of 12.17 ms, equivalent to 42.2%.

This is a theoretical processing budget, not a guarantee of achieved display performance.

## 11. Memory Regression Testing

Memory consumption is evaluated alongside execution performance.

During the NR45 research phase:

| Metric | Result |
|---|---:|
| Maximum permitted static memory growth | 12 KiB |
| Reported static memory growth | 14,368 bytes |
| Growth above permitted limit | 2,080 bytes |
| Decision | Experimental configuration rejected |

The previously established development baseline was preserved.

This demonstrates that optimization acceptance must consider hardware constraints rather than performance alone.

## 12. Experimental Acceptance Criteria

An experimental optimization should satisfy the following criteria before replacing an established baseline:

- Successful compilation.
- Stable execution.
- Measurable performance improvement.
- Acceptable memory consumption.
- No detected regressions in evaluated workloads.
- Visual consistency.
- Audio synchronization.
- Documented configuration changes.
- Documented measurement limitations.

Unsuccessful experiments should be preserved in research records where appropriate.

## 13. Reproducibility Requirements

Future benchmark reports should record:

- Development version identifier.
- Test date.
- Execution environment.
- Compiler version and configuration.
- Memory configuration.
- Rendering configuration.
- Benchmark duration.
- Timing and frame-limiting settings.
- Workload definition.
- Number of repeated test runs.
- Average frame rate.
- Frame-time percentiles.
- Minimum and maximum measurements.
- Regression observations.

Independent synthetic workloads should be developed to support reproducibility without requiring proprietary commercial software.

## 14. Benchmark Report Template

| Field | Value |
|---|---|
| Experiment ID | |
| Date | |
| Baseline version | |
| Experimental version | |
| Execution environment | |
| Compiler configuration | |
| Memory configuration | |
| Rendering configuration | |
| Workload | |
| Test duration | |
| Overall logic FPS | |
| Overall video FPS | |
| High-complexity video FPS | |
| Average frame time | |
| P95 frame time | |
| P99 frame time | |
| Native CPU time | |
| Graphics preparation time | |
| Static memory footprint | |
| Visual regression observed | |
| Audio regression observed | |
| Final decision | |

## 15. Current Research Priorities

- Reduce graphics preparation overhead.
- Improve native CPU execution efficiency.
- Increase persistent cache effectiveness.
- Reduce redundant memory operations.
- Improve frame-time consistency.
- Establish automated regression tests.
- Develop independent synthetic benchmark workloads.
- Validate results on physical hardware.
- Approach sustained 60 FPS rendering performance.

## 16. Research Limitations

The measurements presented in this document are preliminary results recorded during experimental development.

The original benchmark reports and instrumentation definitions must be reviewed before definitive public performance claims are made.

Independent reproduction, comprehensive behavioral equivalence and physical hardware validation have not yet been established.

Differences in experimental configurations prevent direct attribution of performance changes to individual optimizations.

## 17. Intellectual Property

This document contains independently written technical explanations, experimental measurements and engineering methodologies.

No commercial software binaries, proprietary source code, extracted graphical resources, copyrighted audio materials or proprietary hardware documentation are distributed.

All contributions must comply with the project's [Publication and Intellectual Property Policy](../PUBLICATION_POLICY.md).

---

**Project:** RetroPort64

**Maintainer:** Giovane Benetti

**Document version:** 1.2

**Last updated:** December 13, 2026
