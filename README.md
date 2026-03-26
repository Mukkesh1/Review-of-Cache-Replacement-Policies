# Review of Cache Replacement Policies

**CIS 655 – Computer Architecture | Term Paper**  
Syracuse University – Department of Engineering & Computer Science

---

## Overview

This project reviews and compares cache replacement policies — algorithms that determine which data block should be evicted from cache when new data needs to be loaded. Cache replacement plays a critical role in reducing memory access latency and improving overall CPU performance.

---

## Contents

| File | Description |
|------|-------------|
| `Final_Report.pdf` | Full term paper with detailed analysis, simulations, and references |
| `Presentation.pdf` | Slide deck summarizing the paper for the class presentation |

---

## Topics Covered

- **Memory & Cache Hierarchy** – Levels of memory (L1, L2, L3, RAM, disk), locality of reference, cache configuration parameters
- **Cache Performance Metrics** – Hit rate, miss rate, miss penalty, and Average Memory Access Time (AMAT)
- **Cache Fetch Policies** – Demand fetch, pre-fetch, and selective-fetch
- **Cache Replacement Policies:**
  - Random
  - First In First Out (FIFO)
  - Least Frequently Used (LFU)
  - Least Recently Used (LRU)
  - Pseudo-LRU approximations: MRU-based (PLRUm) and Binary Tree-based (PLRUt)
- **Performance Simulations** – Results from SPEC CPU2000 benchmarks across varying cache sizes and associativity levels

---

## Key Findings

- LRU consistently outperforms FIFO and Random in most benchmark scenarios.
- Pseudo-LRU approximations (PLRUm and PLRUt) perform comparably to true LRU at lower hardware cost, and can outperform it in second-level unified caches.
- Increasing set associativity generally reduces cache misses, though with diminishing returns beyond a certain threshold.
- Emerging approaches such as Re-Reference Interval Prediction (RRIP) and Reinforcement Learning-based policies (RLR) show promise for further improvements.

---

## References

A full list of references is available at the end of `Final_Report.pdf`, including works from IEEE HPCA, ISCA, IISWC, and ACM conferences.
