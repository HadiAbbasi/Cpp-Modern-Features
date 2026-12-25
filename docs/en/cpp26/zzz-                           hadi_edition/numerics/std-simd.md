# std::simd and Data-Parallel Types

## Topics
- **SIMD fundamentals**
  - Data parallelism versus task/thread parallelism
  - Hardware vector registers and SIMD lanes
  - Scalar fallback and portability goals
- **C++26 API**
  - `<simd>` header and namespaces
  - SIMD value types and masks
  - Fixed-size and ABI/native SIMD types
  - Loads, stores, element access, and conversions
- **Operations**
  - Arithmetic, comparisons, and mask operations
  - Reductions and horizontal operations
  - Permutations and shuffles
  - Bit operations and SIMD math functions
  - Interleaved `std::complex` support
- **Ranges and integration**
  - SIMD vectors and masks as range types
  - `std::simd::chunk`
  - Interoperation with spans, arrays, and algorithms
- **Performance and correctness**
  - Alignment and unaligned access
  - Tail handling and partial vectors
  - Aliasing, vectorization, and compiler optimization
  - Floating-point differences and reproducibility
- **Practical examples**
  - Image/audio processing
  - Numerical loops and data transforms
  - Benchmarking against scalar and auto-vectorized code

## Relevant WG21 Papers
- P1928R15
- P3430R3
- P2876R3
- P3691R1
- P3922R1
- P2933R4
- P2664R11
- P3844R4
