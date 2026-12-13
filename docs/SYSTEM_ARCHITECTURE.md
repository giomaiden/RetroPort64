# RetroPort64 — System Architecture

[Back to Project Overview](../README.md) | [Development History](DEVELOPMENT_HISTORY.md)

## 1. Architecture Overview

RetroPort64 investigates software execution and performance optimization across legacy computing architectures.

The research combines static recompilation, native execution, compatibility mechanisms, hardware-assisted graphics processing, memory management and performance telemetry.

The primary objective is to reduce computational overhead while maintaining execution consistency within strict hardware constraints.

This document describes the conceptual research architecture rather than a complete implementation specification.

## 2. High-Level Architecture

```mermaid
flowchart TD
    A[Static Recompilation Research] --> B[Native Runtime]
    B --> C[Execution Control]
    B --> D[Compatibility Layer]
    C --> E[Memory Management]
    D --> E
    E --> F[Graphics Pipeline]
    E --> G[Audio Pipeline]
    E --> H[Performance Telemetry]
    F --> I[Performance Validation]
    G --> I
    H --> I
```

## 3. Static Recompilation

Static recompilation research investigates the translation of instructions between different processor architectures.

Research objectives include:

- Reducing instruction interpretation overhead.
- Increasing native execution coverage.
- Preserving processor state consistency.
- Identifying frequently executed routines.
- Reducing execution dispatch overhead.
- Improving native function efficiency.

The target execution architecture is MIPS.

Commercial translated code is outside the publication scope of this repository.

## 4. Native Execution Runtime

The native runtime research focuses on efficient execution of translated or independently implemented software routines.

Key research areas:

- CPU register management.
- Instruction execution efficiency.
- Function dispatch.
- Memory access optimization.
- Execution state preservation.
- Timing consistency.
- Native execution coverage.

Performance measurements guide the selection of optimization candidates.

## 5. Compatibility Layer

A compatibility mechanism supports experimental execution paths that are not yet covered by native routines.

Research priorities include:

- Reducing fallback frequency.
- Measuring native execution coverage.
- Identifying unsupported execution paths.
- Preserving behavioral consistency.
- Detecting unexpected execution differences.

The long-term objective is to minimize dependence on instruction interpretation wherever technically feasible.

Complete removal of the compatibility layer has not yet been established.

## 6. Graphics Architecture

The graphics research investigates the use of native hardware capabilities to reduce CPU workload.

The conceptual graphics pipeline includes:

1. Graphics state preparation.
2. Visibility and resource evaluation.
3. Graphics cache lookup.
4. Texture preparation.
5. Rendering command preparation.
6. Hardware-assisted rendering.
7. Frame presentation.

Research priorities:

- Reducing per-frame graphics preparation overhead.
- Improving persistent texture cache utilization.
- Minimizing redundant memory transfers.
- Reducing CPU involvement in graphics operations.
- Improving sprite processing efficiency.
- Maintaining consistent frame presentation.

### Hardware-Assisted Processing

Research explores specialized processing units for graphics-related workloads, including geometry processing, texture operations and rasterization.

The objective is to distribute workloads according to hardware capabilities rather than relying exclusively on the general-purpose CPU.

## 7. Memory Architecture

Legacy hardware imposes strict memory limitations.

The research evaluates:

- Static memory footprint.
- Runtime memory allocation.
- Persistent caches.
- Graphics buffers.
- Resource lifetime management.
- Memory transfer overhead.
- Cache hit and miss behavior.

### Historical NR60M Experimental Configuration

| Parameter | Configuration |
|---|---:|
| Target memory | 8 MiB |
| Persistent graphics cache | 256 KiB |
| Graphics tile storage | 1 MiB |
| Rendering configuration | Full-frame |

These values describe the reported NR60M experimental baseline.

They are not a universal hardware requirement or a complete memory allocation map.

### NR60P and NR61 Research Direction

NR60P is a historical performance reference: 8 MiB target memory, full-frame rendering, four cache ways and 32-frame retention. The isolated NR61A memory-write bypass was not accepted because no meaningful performance gain was shown and final graphics-state equivalence was unresolved.

The proposed direction is a specialized native graphics interface that reduces unnecessary compatibility work while retaining required state and timing semantics. The CPU should manage logic and state changes, the RSP should handle suitable batched preparation, the RDP should execute rendering commands, and RDRAM should provide shared storage. Compatibility paths remain available for operations not yet validated. This is a proposed architecture, not a completed replacement.

```mermaid
flowchart TD
    A[Native execution] --> B[Specialized graphics interface]
    B --> C[Persistent descriptors in RDRAM]
    C --> D[RSP batched preparation]
    D --> E[RDP rendering]
    B --> F[Required compatibility semantics]
    F --> C
```

The acceptance process requires cache-coherent state checks, frame-throughput comparisons and eventual physical hardware validation.

NR61B and NR61C extend the existing composition path with tile-flip handling, mixed-palette segmentation and cache allocation improvements. NR61C achieved 41.271 FPS on average in the original late-demo workload and restored the benchmark display through the existing framebuffer. This is the latest measured candidate; NR61B remains the explicitly accepted baseline. Horizontal zoom and nonprepaid paths remain candidates for further research, and complete native replacement is not established.

## 8. Audio Architecture

Audio research focuses on reducing computational overhead while preserving playback timing and audiovisual synchronization.

Research areas include:

- Audio resource management.
- Playback scheduling.
- Sound event processing.
- Audio buffering.
- Memory and storage optimization.
- Synchronization between audio and visual execution.

A manually accepted experimental audio configuration is preserved as a reference during subsequent CPU and graphics optimization.

## 9. Execution Timing

Execution timing is treated as a critical system requirement.

The research distinguishes between:

- Logic execution throughput.
- Actual video frame throughput.
- Audio playback timing.
- Frame preparation time.
- Native CPU execution time.
- Graphics processing time.

Increased CPU throughput does not necessarily produce an equivalent increase in displayed frames.

Optimization experiments must therefore evaluate system timing as a whole.

## 10. Performance Telemetry

The research uses diagnostic tools and benchmark workloads to investigate computational bottlenecks.

Relevant metrics include:

- Logic frames per second.
- Video frames per second.
- CPU processing time.
- Graphics preparation time.
- Cache efficiency.
- Memory footprint.
- Frame processing duration.
- Execution coverage.
- Regression indicators.

Diagnostic results support evidence-based engineering decisions.

## 11. AI-Assisted Engineering

Artificial intelligence supports selected development activities, including:

- Technical investigation.
- Experimental implementation.
- Diagnostic tool development.
- Code review assistance.
- Performance hypothesis generation.
- Benchmark interpretation.
- Technical documentation.

AI-generated proposals are treated as experimental contributions requiring compilation, testing and validation.

Human evaluation remains responsible for selecting development baselines and approving research results.

## 12. Development and Validation Cycle

```mermaid
flowchart TD
    A[Identify Bottleneck] --> B[Collect Baseline Metrics]
    B --> C[Formulate Optimization Hypothesis]
    C --> D[Implement Experimental Change]
    D --> E[Compile and Test]
    E --> F[Compare Benchmark Results]
    F --> G{Acceptance Criteria Met?}
    G -->|Yes| H[Preserve Accepted Baseline]
    G -->|No| I[Reject or Revise Experiment]
    I --> C
    H --> A
```

The development cycle prioritizes measurable improvements, reproducibility and regression prevention.

## 13. Current Architectural Challenges

- Reduce graphics preparation overhead.
- Increase native execution efficiency.
- Reduce compatibility layer dependency.
- Improve memory transfer efficiency.
- Preserve audiovisual synchronization.
- Establish independent behavioral validation and physical hardware testing.

## 14. Intellectual Property and Publication Scope

This document describes conceptual engineering approaches and reported experimental configurations. It does not provide proprietary binaries, translated commercial instructions, extracted assets or proprietary hardware documentation.

All contributions must comply with the [Publication and Intellectual Property Policy](../PUBLICATION_POLICY.md).

## 15. Research Status

Active experimental research. The architecture described here is conceptual and has not been independently verified against a complete implementation.

---

**Project:** RetroPort64

**Maintainer:** Giovane Benetti

**Document version:** 1.2

**Last updated:** December 13, 2026
