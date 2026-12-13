# RetroPort64

### Independent Research in Retro Computing, Static Recompilation & Performance Engineering

[English](README.md) | [Português do Brasil](README.pt-BR.md)

![Status](https://img.shields.io/badge/Status-Active_Research-brightgreen)
![Architecture](https://img.shields.io/badge/Architecture-MIPS-blue)
![Language](https://img.shields.io/badge/Language-C%20%2F%20C%2B%2B-blue)
![Python](https://img.shields.io/badge/Tools-Python-yellow)
![Platform](https://img.shields.io/badge/Environment-Linux%20%2F%20WSL-orange)
![Focus](https://img.shields.io/badge/Focus-Performance_Engineering-purple)

---

## About RetroPort64

RetroPort64 is an independent technical research initiative established in November 2026.

The project investigates software portability, static recompilation, native execution and hardware optimization on legacy computing architectures.

Its primary objective is to explore how modern software engineering methodologies, performance analysis and artificial intelligence can contribute to efficient execution on resource-constrained hardware.

## Research Areas

- Static recompilation and native execution.
- CPU architecture and optimization.
- Hardware-assisted graphics rendering.
- Sprite and texture processing.
- Persistent cache optimization.
- Memory management and data transfers.
- Audio processing and synchronization.
- Performance profiling and telemetry.
- Experimental validation and regression testing.
- AI-assisted software engineering.

## Experimental Performance

### Latest Documented Performance Reference — NR60P FOURWAY

Updated December 13, 2026. Full-frame rendering, 8 MiB target memory, measured in Ares.

| Performance indicator | Reported result |
|---|---:|
| General video throughput (frames 1–3600) | 53.460 FPS |
| High-complexity late demo (frames 3601–4800) | 37.726 FPS |
| Whole 4,800-frame throughput | 48.413 FPS |
| Native CPU time in late demo | 10.020 ms |
| Graphics preparation in late demo | 12.701 ms |
| Late-demo frame processing time | 26.507 ms |
| Target cadence | Approximately 59.19 FPS |
| Target frame processing budget | Approximately 16.90 ms |

### Experimental Evolution

| Full-frame workload | NR60M | NR60P | Observed change |
|---|---:|---:|---:|
| General video FPS | 52.2 | 53.46 | +2.4% |
| High-complexity video FPS | 34.6 | 37.73 | +9.0% |
| High-complexity graphics preparation | 14.95 ms | 12.70 ms | -15.0% |
| High-complexity frame time | 28.84 ms | 26.51 ms | -8.1% |

These are descriptive comparisons across configurations, not isolated optimization gains. Earlier NR49B used partial rendering (37.8 general video FPS; 20.2 high-complexity video FPS) and is not directly equivalent.

### NR61A — Direct Graphics Memory Access Experiment

A targeted compatibility-layer bypass completed the 4,800-frame test but produced no meaningful throughput improvement (37.687 versus 37.726 late-demo FPS). The intermediate graphics-state hash matched; final debugger-read hashes differed, with cache coherency unresolved. Both builds also failed to display the final on-screen benchmark report. Measurements were recovered through debugger telemetry.

NR61A is retained as an unaccepted experiment; NR60P remains the performance reference for the next research step. The next focus is persistent native sprite descriptors, reduced redundant preparation and batched hardware-assisted processing.

See [Performance Results](benchmarks/PERFORMANCE_RESULTS.md) for methodology and limitations. These are emulator measurements, not manually controlled gameplay or verified physical hardware performance.

## Research Architecture

```mermaid
flowchart TD
    A[Static Recompilation Research] --> B[Native Execution]
    B --> C[CPU Optimization]
    B --> D[Graphics Processing]
    B --> E[Audio Synchronization]
    C --> F[Memory Management]
    D --> F
    E --> F
    F --> G[Performance Telemetry]
    G --> H[Benchmark Validation]
    H --> I[Development Baseline]
```

Conceptual research architecture.

## Technical Documentation

| Document | Description |
|---|---|
| [Development History](docs/DEVELOPMENT_HISTORY.md) | Research evolution and engineering milestones |
| [System Architecture](docs/SYSTEM_ARCHITECTURE.md) | Conceptual execution architecture |
| [CPU Optimization](docs/CPU_OPTIMIZATION.md) | Native execution and static recompilation research |
| [Graphics Pipeline](docs/GRAPHICS_PIPELINE.md) | Rendering, caching and memory optimization |
| [Performance Results](benchmarks/PERFORMANCE_RESULTS.md) | Experimental benchmarks and validation methodology |
| [Development Roadmap](ROADMAP.md) | Current objectives and future research |
| [Publication Policy](PUBLICATION_POLICY.md) | Intellectual property and publication rules |
| [Portuguese Overview](README.pt-BR.md) | Brazilian Portuguese documentation |
| [Contribution Guidelines](CONTRIBUTING.md) | Responsible technical collaboration |

## Engineering Methodology

RetroPort64 follows an iterative, evidence-based development process.

```mermaid
flowchart LR
    A[Measure] --> B[Analyze]
    B --> C[Optimize]
    C --> D[Test]
    D --> E[Validate]
    E --> F[Document]
    F --> A
```

The methodology prioritizes measurable improvements, resource efficiency, execution consistency and regression prevention.

## Technology Stack

| Technology | Application |
|---|---|
| C / C++ | Low-level software engineering |
| Python | Diagnostics, automation and data analysis |
| MIPS | Native execution research |
| Linux / WSL | Development environment |
| Git | Version control and documentation |
| Artificial Intelligence | Research and development assistance |
| Performance Analytics | Profiling, benchmarking and decision support |

## Development Status

- [x] Initial architecture research.
- [x] Static recompilation experiments.
- [x] Experimental native execution.
- [x] Audio synchronization research.
- [x] Graphics optimization experiments.
- [x] Persistent caching experiments.
- [x] Preliminary performance measurements.
- [x] Initial technical documentation.
- [ ] Sustained 60 FPS under high-complexity workloads.
- [ ] Comprehensive behavioral validation.
- [ ] Physical hardware validation.
- [ ] Independent synthetic benchmarks.
- [ ] Reusable independent research tools.

## Artificial Intelligence in Software Engineering

Artificial intelligence is used to assist technical investigation, implementation proposals, diagnostic development, performance analysis and documentation.

AI-generated contributions are subject to human evaluation, compilation, testing and review.

## Repository Scope

This repository currently serves as a technical research and documentation archive.

It does not provide a downloadable commercial game, an executable commercial game port or a complete build environment for commercial software.

Future independent tools and synthetic experiments may be published following technical and intellectual property review.

## Intellectual Property

RetroPort64 is an independent research initiative.

This repository does not distribute:

- Commercial ROM images.
- Proprietary BIOS or firmware.
- Commercial source code.
- Translated or recompiled commercial game code.
- Copyrighted game assets.
- Proprietary SDKs.
- Unauthorized commercial audio or graphical materials.

The project is not affiliated with, endorsed by or sponsored by any commercial game publisher or hardware manufacturer.

All materials must comply with the [Publication and Intellectual Property Policy](PUBLICATION_POLICY.md).

## Project Maintainer

**Giovane Benetti**

Brazil

Senior Data Analyst | Independent Technology Researcher | Retro Computing Enthusiast

Professional interests:

- Data analytics.
- Software engineering.
- Performance optimization.
- Python and automation.
- Computer architecture.
- Applied artificial intelligence.

---

**RetroPort64**

Independent Research. Engineering. Knowledge Preservation.

Established in November 2026.
