# RetroPort64 — Graphics Pipeline and Memory Optimization

[Project Overview](../README.md) | [System Architecture](SYSTEM_ARCHITECTURE.md) | [CPU Optimization](CPU_OPTIMIZATION.md)

## 1. Introduction

Graphics processing represents one of the most significant computational challenges in the RetroPort64 research initiative.

Legacy hardware architectures require careful coordination between CPU execution, specialized graphics processing units, memory allocation and data transfers.

The primary research objective is to improve rendering performance by distributing computational workloads according to native hardware capabilities.

## 2. Research Objectives

- Reduce CPU involvement in graphics processing.
- Improve sprite rendering efficiency.
- Reduce texture preparation overhead.
- Minimize redundant memory transfers.
- Improve persistent cache utilization.
- Reduce rendering command overhead.
- Preserve visual consistency.
- Achieve sustained real-time rendering performance.

## 3. Conceptual Graphics Pipeline

```mermaid
flowchart TD
    A[Graphics State] --> B[CPU Preparation]
    B --> C{Cache Hit?}
    C -->|Yes| D[Reuse Cached Texture]
    C -->|No| E[Prepare Texture]
    E --> F[Transfer and Cache]
    D --> G[Rendering Commands]
    F --> G
    G --> H[Hardware-Assisted Rendering]
    H --> I[Frame Presentation]
    I --> J[Performance Telemetry]
```

This diagram represents the conceptual research architecture and intended optimization strategy rather than a complete implementation specification.

## 4. Native Graphics Processing

The research investigates opportunities to use specialized graphics hardware instead of relying exclusively on general-purpose CPU processing.

Relevant areas include:

- Texture mapping.
- Sprite scaling.
- Rasterization.
- Graphics command execution.
- Framebuffer operations.
- Geometry processing.
- Hardware-assisted workload distribution.

Hardware acceleration must be evaluated together with memory transfer costs and graphics command preparation overhead.

Moving an operation to specialized hardware does not automatically guarantee improved overall performance.

## 5. Sprite Processing

Sprite-based rendering can impose substantial processing requirements when numerous graphical objects must be evaluated and displayed during each frame.

Research priorities include:

- Visibility evaluation.
- Sprite positioning.
- Scaling operations.
- Texture selection.
- Rendering order.
- Graphics command batching.
- Avoidance of redundant calculations.
- Efficient resource reuse.

The objective is to reduce per-frame preparation costs while preserving expected visual behavior.

## 6. Persistent Texture Caching

Repeated texture preparation can increase CPU workload and memory transfer overhead.

Persistent caching investigates the reuse of previously prepared graphical resources across multiple frames.

Potential benefits include:

- Reduced redundant texture processing.
- Lower CPU workload.
- Fewer memory transfers.
- Improved resource reuse.
- More consistent frame preparation times.

Relevant performance indicators include:

| Metric | Purpose |
|---|---|
| Cache hits | Measure successful resource reuse |
| Cache misses | Identify additional preparation requirements |
| Cache hit ratio | Evaluate cache effectiveness |
| Cache occupancy | Monitor allocated cache utilization |
| Resource evictions | Identify cache capacity limitations |
| Preparation time | Measure computational overhead |

Cache capacity must be balanced against total available system memory.

## 7. Memory Transfers and DMA

Direct Memory Access can reduce general-purpose CPU involvement in suitable data transfer operations.

Research areas include:

- Transfer frequency.
- Transfer size.
- Data alignment.
- Buffer reuse.
- Transfer scheduling.
- Synchronization overhead.
- CPU and graphics hardware coordination.

Optimization must consider the complete transfer lifecycle.

Repeated small transfers, unnecessary synchronization and inefficient resource preparation may reduce the expected performance benefits.

## 8. Memory Management

Available memory is a critical constraint in legacy computing environments.

The research evaluates the relationship between:

- Executable code size.
- Static data allocation.
- Runtime memory consumption.
- Texture storage.
- Persistent graphics caches.
- Framebuffers.
- Audio buffers.
- Diagnostic instrumentation.

Increasing cache capacity may improve rendering performance but can also reduce memory available to other system components.

## 9. Memory Budget Validation

Experimental implementations are evaluated against predefined memory budgets.

During the NR45 research phase, an experimental hardware-oriented optimization increased the reported static memory footprint by 14,368 bytes.

The experiment exceeded its predefined growth limit of 12 KiB.

The existing development baseline was therefore preserved.

This experiment demonstrated the importance of considering memory growth together with potential performance improvements.

An optimization should not be accepted solely because it introduces hardware acceleration.

## 10. NR49B Graphics Research

The NR49B milestone investigated graphics structure processing and native execution improvements.

Reported experimental results:

| Metric | Result |
|---|---:|
| Overall logic throughput | 75.6 FPS |
| Overall video throughput | 37.8 FPS |
| High-complexity video throughput | 20.2 FPS |
| High-complexity graphics preparation | 10.17 ms |
| Static memory footprint | 4,055,468 bytes |

The milestone highlighted the difference between software logic throughput and actual video frame presentation.

High logic throughput alone does not guarantee equivalent rendering performance.

## 11. NR60M Full-Frame Rendering Research

The NR60M milestone introduced an experimental full-frame rendering configuration with expanded memory support and persistent graphics caching.

### Experimental Configuration

| Parameter | Configuration |
|---|---:|
| Target system memory | 8 MiB |
| Persistent graphics cache | 256 KiB |
| Graphics tile storage | 1 MiB |
| Rendering mode | Full-frame |

### Reported Performance

| Metric | Result |
|---|---:|
| Overall video throughput | 52.2 FPS |
| High-complexity video throughput | 34.6 FPS |
| High-complexity graphics preparation | 14.95 ms |
| High-complexity native CPU execution | 10.00 ms |
| High-complexity total frame processing | 28.84 ms |

The NR60M configuration represents an important experimental milestone in full-frame rendering research.

Differences in rendering configuration prevent these results from being treated as a strictly controlled comparison with earlier milestones.

### 11.1. NR60P — Multi-Way Persistent Cache

The NR60P full-frame reference reports 8 MiB target memory, four cache ways and a 32-frame retention configuration. The late-demo preparation cost decreased descriptively from 14.95 ms in NR60M to 12.701 ms in NR60P. Cache capacity, associativity, retention and other implementation differences must be isolated before assigning causal gains.

### 11.2. NR61B and NR61C — Expanded Native Composition

NR61B extended tile inversion handling in the RSP and improved allocation. NR61C uses mixed-palette segmentation, bitmap allocation and preparation reuse. Cumulative RSP rows increased from 2.40 million in NR60P to 4.09 million in NR61C. The recorded mixed flip/palette fallback count reached zero in this workload, but 15,430 unsupported and 29,860 nonprepaid fallbacks remain. These are diagnostic counters, not isolated timings.

## 12. Current Graphics Bottleneck

| Component (NR61C late demo) | Time | Estimated share |
|---|---:|---:|
| Native CPU | 9.986 ms | 41.2% |
| Graphics preparation | 10.481 ms | 43.3% |
| Residual (calculated) | 3.763 ms | 15.5% |
| Total | 24.230 ms | 100% |

Assumes non-overlapping timing categories. The late-demo graphics preparation cost is approximately 17.5% lower than NR60P, while native CPU time is similar. NR61C has 81 reported pin conflicts (32 in NR61B), and peak persistent cache occupancy increased to 3,294 of 4,096 pages. The worst-window throughput regressed; investigate before attributing causes.

## 13. Real-Time Rendering Budget

The immediate 45 FPS target implies 22.22 ms per frame, requiring approximately 2.01 ms less than the measured NR61C late-demo time. The long-term 59.19 FPS cadence implies approximately 16.90 ms per frame.

Next experiments: horizontal zoom in the RSP, safe handling of nonprepaid columns, reduction of redundant descriptor work, pin and cache lifetime analysis, and reliable heavy-workload comparisons. Preserve full-frame rendering, successful benchmark presentation and the accepted audio behavior. These are proposed research directions, not completed features.

## 14. Visual Consistency

Graphics optimization must preserve expected rendering behavior.

Validation should consider:

- Sprite positioning.
- Texture consistency.
- Scaling behavior.
- Layer ordering.
- Frame presentation timing.
- Animation consistency.
- Visual stability.
- Audiovisual synchronization.

Performance improvements that introduce unacceptable visual regressions should not replace established development baselines.

## 15. Experimental Validation Methodology

Each graphics optimization should follow a controlled evaluation process:

1. Establish a reference configuration.
2. Identify a measurable graphics bottleneck.
3. Define an optimization hypothesis.
4. Implement the experimental change.
5. Evaluate memory consumption.
6. Measure rendering performance.
7. Investigate visual regressions.
8. Compare results against the reference configuration.
9. Document findings.
10. Accept, revise or reject the experiment.

## 16. Future Research

- Develop more efficient persistent caching strategies.
- Reduce per-frame texture preparation overhead.
- Investigate native hardware scaling capabilities.
- Improve rendering command batching.
- Optimize memory transfer patterns.
- Develop independent graphics benchmark workloads.
- Improve frame-time consistency.
- Validate performance on physical hardware.
- Establish reproducible visual regression tests.

## 17. Research Limitations

Reported benchmark results remain experimental.

Comprehensive visual equivalence has not been established.

The performance measurements have not yet been independently reproduced or comprehensively validated on physical target hardware.

The underlying benchmark reports and measurement definitions must be reviewed before definitive public performance claims are made.

## 18. Intellectual Property

This document contains independently written technical explanations, research observations and experimental performance measurements.

It does not distribute proprietary graphics code, commercial software binaries, copyrighted graphical assets, proprietary hardware documentation or extracted game resources.

All contributions must comply with the [Publication and Intellectual Property Policy](../PUBLICATION_POLICY.md).

---

**Project:** RetroPort64

**Maintainer:** Giovane Benetti

**Document version:** 1.2

**Last updated:** December 13, 2026
