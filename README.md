# Principles of Modern Computing: From Semiconductor Physics to Software Architecture

An engineering-grade, practical guide tracing the thread from solid-state physics to low-level hardware design, instruction set architectures, and high-performance software engineering. 

This book is written for developers, software engineers, and systems architects who want to stop treating hardware as an idealistic abstraction layer and learn how to write hyper-optimized code by understanding the physical metal it runs on.

## 🗺️ The Architecture Roadmap

The book is structured into three comprehensive operational phases:

### Phase 1: The Silicon Bedrock
Demystifying the transition from physical crystalline chemistry to deterministic logic.
* **1.1 The Semiconductor Physics of CMOS:** Doping (N-type/P-type), MOSFET dynamics, parasitic capacitance, and the fundamental CMOS energy equation ($P = C \cdot V^2 \cdot f$).
* **1.2 Combinational Logic & Mathematical Hardware:** The universality of the NAND gate, propagation delays, and scaling from Ripple-Carry to Carry-Lookahead Adders ($O(n)$ to $O(\log n)$).
* **1.3 Complete ALU Structure & Control Flags:** Hardware multipliers (Wallace Tree), barrel shifters, and the status flags ($Z, N, C, V$) that power conditional branching.

### Phase 2: The Architecture Divide (In Progress)
Analyzing processor instruction execution, memory bottlenecks, and the divergent design philosophies of modern compute engines.
* **2.1 The CPU Execution Engine:** Instruction pipelines, structural/data/control hazards, Out-of-Order (OoO) processing, and speculative execution.
* **2.2 The Memory Wall & Cache Lines:** 6T SRAM vs. 1T1C DRAM mechanics, spatial/temporal data locality, and cache line eviction policies.
* **2.3 Massive Parallelism:** CPU latency minimization vs. GPU throughput maximization, SIMT (Single Instruction, Multiple Threads) execution, and warp divergence bottlenecks.

### Phase 3: The Economics of Code (In Progress)
Navigating the death of hardware scaling laws and the mandatory return to hardware-aware software development.
* **3.1 The Breakdown of Physical Scaling:** The node name marketing illusion, quantum tunneling at atomic scales, and the breakdown of Dennard scaling.
* **3.2 The Evolution of Software Abstraction and Bloat:** The architectural cost of managed runtimes, garbage collection pauses, and the tax of web-tech application wrappers.
* **3.3 The New Era of Performance Engineering:** Data-Oriented Design (DOD) layouts, SIMD vectorization (AVX-512, NEON), and offloading computation to dedicated hardware accelerators (NPUs/Tensor Cores).

---

## 🚀 Purpose & Philosophy

Modern software abstraction layers have allowed rapid development velocity at the cost of execution efficiency. With the plateauing of CPU clock speeds and the physical limits of silicon approaching, the "free lunch" of automatic performance gains is officially over. 

This book breaks down the entire computing stack so you can build software that respects, and fully exploits, the underlying hardware.

---

## 🛠️ Contributing & Evolution

This project is an open, evolving educational resource. If you find technical inaccuracies, layout bottlenecks, or want to contribute implementations of hardware simulations (Go/Rust/Python), feel free to open an Issue or submit a Pull Request.

*Copyright © 2026. Built for the learning sake of systems engineers.*
