# Adaptive Universal Binary Search (AUBS)

> A Production-Grade, Hardware-Aware, Extensible Search Framework for Modern C++

![C++20](https://img.shields.io/badge/C%2B%2B-20-blue)
![Header Only](https://img.shields.io/badge/Header-Only-green)
![Cross Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Overview

Adaptive Universal Binary Search (AUBS) is a modern C++20 search framework designed to unify classical binary search variants, advanced search strategies, hardware-aware optimizations, and future intelligent search systems under a single architecture.

Traditional libraries provide individual search algorithms. AUBS provides a complete search ecosystem.

The goal is simple:

> One framework. Every binary-search family. Every search scenario.

AUBS combines:

* Classical Binary Search Variants
* Policy-Based Design
* Generic Iterator Support
* Hardware-Aware Optimizations
* Cache-Aware Search Structures
* SIMD Accelerated Searching
* Branchless Searching
* Predictive Searching
* Benchmark Infrastructure
* Testing Infrastructure
* Extensible Search Architecture

---

# Why AUBS?

Most search implementations suffer from one or more limitations:

* Single algorithm implementation
* Limited extensibility
* No performance analytics
* No hardware awareness
* No adaptive strategy selection
* No benchmarking support
* No production-oriented architecture

AUBS solves these problems through a unified framework.

---

# Features

## Core Search Algorithms

### Binary Search Family

* Exact Search
* Lower Bound Search
* Upper Bound Search
* First Occurrence Search
* Last Occurrence Search
* Search Insert Position
* Peak Element Search
* Rotated Array Search
* Binary Search on Answer
* Exponential Search

---

## Generic Programming

AUBS supports:

* Any Random Access Iterator
* STL Containers
* Raw Arrays
* Custom Data Types
* Custom Comparators
* Custom Predicates

Example:

```cpp
std::vector<Person> people;

auto result =
    aubs::exactSearch(
        people.begin(),
        people.end(),
        target,
        PersonComparator{}
    );
```

---

# Architecture

AUBS follows a Policy-Based Design architecture.

```text
User
 │
 ▼
Search Optimizer
 │
 ▼
Selected Search Policy
 │
 ▼
Search Execution
 │
 ▼
Search Result + Statistics
```

Core Components:

```text
AUBS
│
├── Core Engine
├── Search Policies
├── Statistics Engine
├── Benchmark Framework
├── Testing Framework
├── SIMD Layer
├── Cache-Aware Layer
├── Branchless Layer
└── Predictive Layer
```

---

# Search Policies

Every search strategy is implemented as a reusable policy.

```cpp
ExactSearchPolicy

LowerBoundPolicy

UpperBoundPolicy

FirstOccurrencePolicy

LastOccurrencePolicy

SearchInsertPolicy

PeakSearchPolicy

RotatedSearchPolicy

ExponentialSearchPolicy

BinarySearchAnswerPolicy
```

This architecture enables:

* Extensibility
* Reusability
* Maintainability
* Testing Isolation

---

# Search Statistics

Every search operation can collect execution metrics.

```cpp
result.statistics.iterations

result.statistics.comparisons

result.statistics.branchCount
```

Useful for:

* Benchmarking
* Performance Analysis
* Research
* Algorithm Comparison

---

# Hardware-Aware Search

AUBS includes experimental hardware-optimized search modules.

---

## SIMD Search

Supported Instruction Sets:

* SSE2
* AVX2
* AVX512
* ARM NEON

Purpose:

```text
Multiple comparisons per instruction
```

Use Cases:

* Large sorted arrays
* Databases
* Analytics engines
* Search-heavy workloads

---

## Cache-Aware Search

Traditional binary search often suffers from poor cache locality.

AUBS includes:

* Eytzinger Layout
* Blocked Layout
* Prefetch Search

Benefits:

* Reduced cache misses
* Improved memory locality
* Better large-dataset performance

---

## Branchless Search

Traditional binary search contains branches:

```cpp
if(value < target)
```

Branches may cause:

* Branch mispredictions
* Pipeline flushes
* Latency spikes

AUBS includes branchless implementations that reduce branch prediction penalties.

---

## Predictive Search

Predictive Search attempts to estimate the likely target position before binary refinement.

Concept:

```text
Prediction
     ↓
Local Search Window
     ↓
Binary Search
```

Future versions may support:

* Learned Index Structures
* Adaptive Models
* Search Cost Optimization

---

# Complexity

| Algorithm               | Time Complexity | Space Complexity |
| ----------------------- | --------------- | ---------------- |
| Exact Search            | O(log n)        | O(1)             |
| Lower Bound             | O(log n)        | O(1)             |
| Upper Bound             | O(log n)        | O(1)             |
| First Occurrence        | O(log n)        | O(1)             |
| Last Occurrence         | O(log n)        | O(1)             |
| Search Insert Position  | O(log n)        | O(1)             |
| Peak Search             | O(log n)        | O(1)             |
| Rotated Search          | O(log n)        | O(1)             |
| Exponential Search      | O(log n)        | O(1)             |
| Binary Search on Answer | O(log n)        | O(1)             |

---

# Installation

## Clone Repository

```bash
git clone https://github.com/yourname/AUBS.git

cd AUBS
```

---

## Build

Linux / macOS

```bash
mkdir build

cd build

cmake ..

cmake --build .

ctest
```

Windows

```powershell
mkdir build

cd build

cmake ..

cmake --build . --config Release

ctest -C Release
```

---

# Quick Example

```cpp
#include <vector>

#include "aubs.hpp"

int main()
{
    std::vector<int> data =
    {
        10,
        20,
        30,
        40,
        50
    };

    auto result =
        aubs::exactSearch(
            data.begin(),
            data.end(),
            30
        );

    if(result.found())
    {
        std::cout
            << result.index;
    }
}
```

---

# Benchmark Framework

AUBS contains a built-in benchmark infrastructure.

Features:

* Nanosecond Timing
* Throughput Analysis
* Algorithm Comparison
* CSV Export
* Automated Benchmark Reports

Example:

```cpp
BenchmarkRunner::run(...)
```

---

# Testing

AUBS includes a complete testing suite.

Coverage includes:

* Exact Search
* Lower Bound
* Upper Bound
* First Occurrence
* Last Occurrence
* Search Insert Position
* Peak Search
* Rotated Search
* Exponential Search
* Binary Search on Answer

Testing Goals:

* Correctness
* Regression Detection
* Edge Cases
* Performance Validation

---

# Supported Platforms

### Operating Systems

* Windows
* Linux
* macOS

### Compilers

* GCC
* Clang
* MSVC

### Architectures

* x86_64
* ARM64
* AVX2
* AVX512
* NEON

---

# Project Structure

```text
AUBS
│
├── include/
│   ├── core/
│   ├── policies/
│   ├── advanced/
│   │   ├── simd/
│   │   ├── cache/
│   │   ├── branchless/
│   │   └── predictive/
│
├── tests/
├── benchmarks/
├── examples/
├── docs/
│
└── .github/
```

---

# Roadmap

## Version 1.x

* Core Search Policies
* Statistics Framework
* Benchmark Framework
* Test Framework

## Version 2.x

* SIMD Search Engine
* Cache-Aware Search
* Branchless Search

## Version 3.x

* Predictive Search
* Learned Index Structures
* Adaptive Search Optimizer

## Version 4.x

* Distributed Search Structures
* GPU Search Acceleration
* Persistent Search Engines

---

# Contributing

Contributions are welcome.

Areas of interest:

* Search Algorithms
* Hardware Optimization
* SIMD Development
* Benchmarking
* Testing
* Documentation

---

# License

MIT License

---

# Vision

Adaptive Universal Binary Search is not intended to be merely another binary-search implementation.

Its long-term vision is to become a unified search framework that bridges:

* Classical Algorithms
* Systems Programming
* Hardware Optimization
* Modern CPU Architectures
* Intelligent Search Systems

while maintaining the simplicity, predictability, and reliability that made binary search one of the most important algorithms in computer science.
