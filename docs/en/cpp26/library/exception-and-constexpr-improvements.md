# Exception and constexpr Library Improvements

## Topics
- **Constexpr exception facilities**
  - Constexpr exception types such as `std::bad_alloc` and `std::bad_cast`
  - `std::exception_ptr_cast()`
  - Exception inspection and constexpr error reporting
- **Reflection error handling**
  - Constexpr exceptions as an error-handling mechanism in reflection
  - Diagnosing failed reflection queries
- **Constexpr library expansion**
  - Constexpr atomics and atomic references
  - Constexpr specialized memory algorithms
  - More constexpr containers and adaptors
  - Constexpr shared ownership facilities
- **Limitations and examples**
  - What exception operations can be constant-evaluated
  - Compile-time error propagation
  - Compiler evaluation limits

## Relevant WG21 Papers
- P3068R6
- P3378R2
- P3842R2
- P2927R3
- P3560R2
- P3309R3
- P3508R0
- P3372R3
- P3037R6
