# RetroPort64
## Test with Kof94 MVS --› N64 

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

Ares rendered all 4,800 frames at **56.006 FPS** overall. The worst window improved from 26.794 to 26.926 FPS. These measurements cover the original demo in the emulator. Performance may vary by stage, and physical console testing remains pending. NR64G was an audio-disabled diagnostic. See [detailed results](benchmarks/PERFORMANCE_RESULTS.md).

### Historical Milestone — NR61C NATIVE CACHE

December 13, 2026 — Ares, full-frame rendering, 8 MiB target memory.

| Indicator | NR60P | NR61B | NR61C |
|---|---:|---:|---:|
| General video FPS (frames 1–3600) | 53.460 | 53.692 | 53.351 |
| Late-demo video FPS (frames 3601–4800) | 37.726 | 39.029 | **41.271** |
| Late-demo frame time | 26.507 ms | 25.622 ms | 24.230 ms |
| Late-demo native CPU | 10.020 ms | 10.040 ms | 9.986 ms |
| Late-demo graphics preparation | 12.701 ms | 11.861 ms | 10.481 ms |
| Worst 120-frame window | 24.155 FPS | 24.153 FPS | 22.561 FPS |

The NR61C experiment renders all 4,800 frames, restores the final on-screen report and reproduces both recorded NR60M graphics-state hashes at the two checkpoints. The late-demo average exceeds 40 FPS for the first time in this full-frame research line, while general throughput and the worst window regress slightly relative to NR61B. The 45 FPS late-demo target remains unmet (22.22 ms budget); the long-term cadence target is approximately 59.19 FPS.

NR61B expanded RSP tile-flip processing and improved allocation; NR61C extends palette segmentation and cache preparation. NR61A remains an unaccepted direct-memory bypass experiment. At that point, NR61B was the accepted baseline and NR61C was the latest candidate.

Relative to NR60M (34.6 late-demo FPS), NR61C's observed late-demo throughput increased by approximately 19.3%. These are descriptive measurements across configurations, not isolated optimization gains. All three recent reports use the original demonstration workload; alternative heavier scenes and manually controlled gameplay remain untested. Physical hardware validation, repeated runs and comprehensive behavioral equivalence remain pending.

See [Performance Results](benchmarks/PERFORMANCE_RESULTS.md) for detailed measurements and limitations.

## Video demonstration — PlayerNetti Games

Watch the KOF94 for N64 project demonstration on the PlayerNetti Games channel.

[![KOF94 N64 — PlayerNetti Games](https://img.youtube.com/vi/fW-5Ddp-Dvw/hqdefault.jpg)](https://www.youtube.com/watch?v=fW-5Ddp-Dvw)

[Watch on YouTube](https://www.youtube.com/watch?v=fW-5Ddp-Dvw)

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
