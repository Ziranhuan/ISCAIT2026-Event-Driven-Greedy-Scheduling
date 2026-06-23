# An Event-Driven Greedy Scheduling Framework with Full-Surface Occlusion Certification for UAV-Deployed Obscurant Screening

> Paper published at **ISCAIT 2026** (5th International Symposium on Computer Applications and Information Technology)
>
> IEEE Xplore: [https://ieeexplore.ieee.org/document/11477337](https://ieeexplore.ieee.org/document/11477337)

## 基于全面遮蔽判定和事件驱动的贪心算法研究的无人机投弹问题

---

## Abstract

This paper addresses the problem of optimizing UAV-deployed smoke-screen grenades to maximize the occlusion time between incoming air-to-ground missiles and a protected cylindrical target. We propose a comprehensive framework combining **full-surface occlusion certification** with an **event-driven greedy scheduling algorithm**.

The full-surface occlusion criterion ensures that the target cylinder is entirely covered by the smoke cloud at any given moment by sampling the entire surface and applying a maximum-distance test, eliminating the bias inherent in traditional "target-center" approaches. The event-driven scanning method detects the exact time boundaries of occlusion intervals through binary search refinement, enabling precise computation of effective screening durations.

Five progressively complex sub-problems are solved:

| Problem | Scenario | Key Method | Result |
|---------|----------|------------|--------|
| 1 | Fixed parameters, single UAV vs. single missile | Full-surface certification + time scanning | ~1.38 s occlusion |
| 2 | Optimized UAV heading/speed/timing vs. single missile | Event-driven scanning + grid search | ~4.49 s occlusion |
| 3 | Single UAV, 3 grenades vs. single missile | Candidate generation + greedy beam-search | ~7.19 s total |
| 4 | 3 UAVs, 1 grenade each vs. single missile | Multi-source seeding + triple combination search | ~11.4 s total |
| 5 | 5 UAVs, up to 3 grenades each vs. 3 missiles | SUM-guided beam search + AND-convergence two-phase | Multi-missile cooperative shielding |

## Keywords

UAV, Smoke-screen Grenade, Full-Surface Occlusion, Greedy Algorithm, Beam Search

---

## 摘要

本文针对无人机投放烟幕干扰弹遮蔽来袭空地导弹与受保护圆柱形真目标之间视线的问题，提出了**全面遮蔽判定准则**与**事件驱动贪心调度算法**相结合的综合框架。

全面遮蔽判定准则通过对目标圆柱全表面采样并采用最大距离判定方法，确保目标在任意时刻均处于烟雾覆盖之内，避免了传统"目标中心"判据的偏差。事件驱动扫描方法通过二分搜索精确检测遮蔽时间区间的边界，实现了有效遮蔽时长的精确计算。

**关键词：** 无人机、烟幕弹、全面遮蔽、贪心算法、束搜索

---

## Project Structure

```
├── README.md                          # This file
├── paper/
│   └── ISCAIT2026_Published_Paper.pdf # Published English paper (IEEE)
└── chinese-source/
    ├── template.tex                   # Chinese LaTeX source (CUMCM format)
    ├── cumcmthesis.cls                # CUMCM LaTeX document class
    ├── ref.bib                        # Bibliography
    ├── gbt7714-numerical.bst          # GB/T 7714-2015 citation style
    ├── figures/                       # Figures used in the paper
    │   ├── output.png                 # Problem 1: occlusion status timeline
    │   ├── output2.png                # Problem 1: 3D spatial layout
    │   ├── output3.png                # Problem 1: cylinder model
    │   ├── problem3.png               # Problem 3: optimal occlusion intervals
    │   ├── problem3-1.png             # Problem 3: midpoint state snapshots
    │   └── problem4_timeline.png      # Problem 4: multi-UAV occlusion timeline
    └── code/                          # Code appendix stubs
```

## Methodology

### Full-Surface Occlusion Certification

Rather than checking only whether the center of the target cylinder is occluded, we sample the entire surface (lateral side and top face) of the cylindrical target using polar coordinates. For each sample point, the line-of-sight (LoS) from the missile to that point is tested against the smoke cloud sphere. The maximum distance from the smoke sphere center to all LoS segments is computed; when this distance is within the 10 m smoke radius, full occlusion is certified.

### Event-Driven Time Scanning

Time is discretized into coarse and fine intervals. Coarse scanning identifies candidate intervals where occlusion may occur; binary search then refines the interval boundaries to high precision. Combined with bounding-sphere and AABB fast rejection tests, this yields efficient and accurate occlusion duration computation.

### Greedy Beam-Search Scheduling (Problems 3-5)

For multi-grenade scenarios, we generate candidate (heading, speed, drop-time, detonation-time) tuples that individually produce occlusion intervals. Dominated candidates are pruned, and a beam-search procedure greedily selects combinations that maximize the union (or intersection for multi-missile scenarios) of occlusion intervals.

## Results Preview

**Problem 1** — Under fixed parameters (FY1 at 120 m/s toward decoy, grenade dropped at 1.5 s, detonated at 3.6 s), the effective occlusion of M1 is approximately **1.38 seconds** during the interval [8.065 s, 9.445 s].

![Occlusion Status Timeline](chinese-source/figures/output.png)

**Problem 3** — Single UAV deploying 3 grenades achieves approximately **7.19 seconds** of total occlusion through optimized scheduling.

![Optimal Occlusion Intervals](chinese-source/figures/problem3.png)

**Problem 4** — Three UAVs each deploying 1 grenade achieve approximately **11.4 seconds** of combined occlusion against a single missile.

![Multi-UAV Occlusion Timeline](chinese-source/figures/problem4_timeline.png)

## Conference Information

- **Conference:** ISCAIT 2026 — 5th International Symposium on Computer Applications and Information Technology (第五届计算机应用与信息技术国际研讨会)
- **Host:** City University of Hong Kong (Dongguan), with support from Greater Bay Area University and Northwestern Polytechnical University
- **Date:** January 23–25, 2026
- **Publication:** IEEE Conference Proceedings, indexed by EI Compendex, Scopus, and IEEE Xplore

## License

This project is for academic research purposes. Please refer to the IEEE copyright notice for the published paper.
