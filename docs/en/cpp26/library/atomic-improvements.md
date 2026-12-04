# Atomic and Concurrency Library Improvements

## Topics
- **Atomic operations**
  - Atomic minimum and maximum
  - Atomic floating-point min/max
  - Atomic reduction operations
- **Atomic references**
  - `std::atomic_ref::address()`
  - Constexpr support for `std::atomic` and `std::atomic_ref`
  - cv-qualified atomic and atomic_ref types
- **Memory ordering**
  - Deprecating and defanging `memory_order::consume`
  - Memory-ordering implications and migration
- **Other concurrency utilities**
  - `std::monostate` moved to `<utility>`
  - Interaction with execution control and parallel algorithms
- **Correctness and performance**
  - Lock-free versus lock-based implementations
  - Contention and cache-line effects
  - Data-race and memory-order reasoning

## Relevant WG21 Papers
- P0493R5
- P3008R6
- P3111R8
- P2835R7
- P3309R3
- P3323R1
- P3475R1
- P0472R3
