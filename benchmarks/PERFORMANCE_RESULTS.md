# RetroPort64 — Performance Results and Benchmark Methodology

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

**Document version:** 1.0

**Last updated:** December 13, 2026
