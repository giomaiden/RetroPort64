# RetroPort64 — Research and Development Roadmap

[Project Overview](README.md) | [Development History](docs/DEVELOPMENT_HISTORY.md) | [Performance Results](benchmarks/PERFORMANCE_RESULTS.md)

## 1. Project Vision

RetroPort64 aims to establish an independent technical research initiative dedicated to software portability, static recompilation, native hardware optimization and performance engineering on legacy computing architectures.

The long-term vision is to preserve technical knowledge and develop reusable engineering methodologies that may support future independent research projects.

## 2. Research Principles

- Evidence-based engineering.
- Reproducible experimentation.
- Incremental optimization.
- Preservation of development baselines.
- Regression prevention.
- Efficient hardware utilization.
- Responsible AI-assisted development.
- Respect for intellectual property.
- Knowledge preservation.
- Community collaboration.

## 3. Phase 1 — Research Foundation

Status: Initial milestones completed.

- [x] Investigate legacy computing architectures.
- [x] Evaluate instruction interpretation.
- [x] Investigate static recompilation.
- [x] Establish experimental native execution.
- [x] Develop diagnostic methodologies.
- [x] Establish development baselines.
- [x] Introduce standardized benchmarking.
- [x] Investigate audio synchronization.
- [x] Establish initial graphics optimization strategies.
- [x] Create the research documentation repository.
- [x] Establish publication and intellectual property policies.

These milestones represent initial research achievements rather than complete implementation or behavioral equivalence.

## 4. Phase 2 — Performance Optimization

Status: In progress.

### CPU Research

- [ ] Increase validated native execution coverage.
- [ ] Reduce instruction interpretation dependency.
- [ ] Reduce function dispatch overhead.
- [ ] Optimize frequently executed routines.
- [ ] Reduce redundant memory operations.
- [ ] Improve execution state management.
- [ ] Evaluate instrumentation overhead.

### Graphics Research

- [ ] Reduce per-frame graphics preparation costs.
- [ ] Improve persistent texture caching.
- [ ] Investigate hardware-assisted sprite processing.
- [ ] Improve rendering command batching.
- [ ] Optimize texture preparation.
- [ ] Reduce redundant graphics operations.
- [ ] Investigate parallel hardware processing.

### Memory Research

- [ ] Reduce unnecessary static memory consumption.
- [ ] Optimize runtime memory allocation.
- [ ] Improve cache efficiency.
- [ ] Reduce unnecessary memory transfers.
- [ ] Evaluate memory bandwidth limitations.
- [ ] Investigate resource lifetime optimization.

### Audio Research

- [x] Establish a manually accepted experimental audio baseline.
- [ ] Preserve audiovisual synchronization during subsequent optimizations.
- [ ] Establish automated synchronization validation.
- [ ] Evaluate audio performance on physical hardware.

## 5. Phase 3 — Real-Time Performance Targets

Status: In progress.

The research prioritizes sustained video rendering throughput under computationally demanding workloads.

| Milestone | Frame Budget | Status |
|---|---:|---|
| 30 FPS | 33.33 ms | Preliminary benchmark achieved |
| 40 FPS | 25.00 ms | Late-demo average achieved in NR61C; sustained minimum not established |
| 45 FPS | 22.22 ms | Target |
| 50 FPS | 20.00 ms | Target |
| 55 FPS | 18.18 ms | Target |
| 60 FPS | 16.67 ms | Long-term target |

### Current Experimental Reference — December 13, 2026

NR61B is the last explicitly accepted baseline. NR61C is the latest measured candidate: 53.351 general FPS, 41.271 late-demo FPS, 24.230 ms per late-demo frame. All 4,800 frames rendered. The final report was presented and the two graphics-state checkpoint hashes matched recorded NR60M values. Worst-window throughput decreased to 22.561 FPS.

### Immediate next milestones — NR61 native graphics research

- [x] Restore on-screen benchmark presentation.
- [x] Exceed 40 FPS on average in the original full-frame late-demo workload.
- [x] Extend RSP flip and mixed-palette processing.
- [ ] Reach 45 FPS average in that workload and improve worst-window consistency.
- [ ] Investigate horizontal zoom rejections, nonprepaid fallback and pin conflicts.
- [ ] Reduce redundant descriptor processing and evaluate safe batched rendering.
- [ ] Identify and validate alternative heavy demonstration scenes; alternate stress workloads only after identification.
- [ ] Profile manually controlled gameplay separately.
- [ ] Preserve full-frame rendering and accepted audio behavior without new pacing in the benchmark.
- [ ] Validate on physical hardware.

Produce one benchmark variant per iteration; playable variants are on request. Maintain comparable workloads when quantifying gains. The long-term target remains approximately 59.19 FPS. NR61A remains unaccepted; full equivalence and repeatability are open.

## 6. Phase 4 — Physical Hardware Validation

Status: Planned.

- [ ] Establish a physical hardware testing methodology.
- [ ] Validate runtime stability.
- [ ] Measure sustained rendering performance.
- [ ] Evaluate memory behavior.
- [ ] Investigate differences between simulated and physical execution.
- [ ] Validate visual consistency.
- [ ] Validate audiovisual synchronization.
- [ ] Conduct extended stability tests.
- [ ] Document hardware limitations.

Experimental results obtained in simulated environments must not be presented as confirmed physical hardware performance.

## 7. Phase 5 — Independent Research Framework

Status: Planned.

The long-term research direction includes the development of independently created tools and reusable engineering methodologies.

Potential research components:

- [ ] Generic performance profiling tools.
- [ ] Benchmark automation.
- [ ] Synthetic graphics workloads.
- [ ] Independent sprite rendering demonstrations.
- [ ] Memory and cache analysis tools.
- [ ] Hardware performance experiments.
- [ ] Automated regression testing.
- [ ] Performance visualization tools.
- [ ] Generic native execution research.
- [ ] AI-assisted diagnostic workflows.

Independent demonstrations should use original or appropriately licensed resources.

The objective is to enable technical experimentation without requiring the redistribution of proprietary commercial software.

## 8. Phase 6 — Documentation and Knowledge Preservation

Status: In progress.

- [x] English project overview.
- [x] Brazilian Portuguese project overview.
- [x] Publication and intellectual property policy.
- [x] Development history.
- [x] Conceptual system architecture.
- [x] CPU optimization research.
- [x] Graphics pipeline and memory research.
- [x] Preliminary performance results.
- [x] Research and development roadmap.
- [ ] Independent benchmark datasets.
- [ ] Detailed experimental reports.
- [ ] Technical glossary.
- [ ] Research references and bibliography.
- [ ] Contribution guidelines.
- [ ] Publication review.

## 9. Phase 7 — Community Collaboration

Status: Planned.

Following publication review, the repository may support:

- Technical discussions.
- Performance optimization proposals.
- Independent research contributions.
- Documentation improvements.
- Benchmark methodology improvements.
- Original diagnostic tools.
- Reproducible synthetic experiments.

All contributions must comply with the project's intellectual property policy and applicable third-party licenses.

## 10. Future Research Expansion

RetroPort64 may expand into additional independent research areas:

- Legacy processor architectures.
- Cross-architecture software execution.
- Two-dimensional rendering optimization.
- Three-dimensional graphics workloads.
- Hardware-assisted processing.
- Memory-constrained software engineering.
- Embedded systems optimization.
- AI-assisted reverse engineering methodologies.
- Automated performance analysis.

Future research projects will be evaluated independently according to technical feasibility and publication constraints.

## 11. Success Criteria

Research progress will be evaluated through:

- Measurable performance improvements.
- Execution consistency.
- Reproducibility.
- Efficient memory utilization.
- Documented engineering decisions.
- Regression prevention.
- Independent validation.
- Quality of technical documentation.
- Intellectual property compliance.

Performance targets must not override correctness, stability or responsible publication practices.

## 12. Publication Policy

The repository is intended to preserve and share original technical knowledge.

Commercial software binaries, proprietary source code, translated commercial code, copyrighted game resources and unauthorized proprietary documentation are outside the publication scope.

All materials must be reviewed in accordance with the [Publication and Intellectual Property Policy](PUBLICATION_POLICY.md).

## 13. Roadmap Limitations

This roadmap represents research objectives rather than guaranteed deliverables.

Technical feasibility, hardware limitations, validation requirements and intellectual property considerations may influence future development decisions.

No completion dates or performance guarantees are established.

---

**Project:** RetroPort64

**Maintainer:** Giovane Benetti

**Document version:** 1.2

**Last updated:** December 13, 2026
