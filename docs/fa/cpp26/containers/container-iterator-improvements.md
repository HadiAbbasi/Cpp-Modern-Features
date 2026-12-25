# Container, Iterator, and Range Improvements

## Topics
- **Associative containers**
  - Remaining heterogeneous lookup and erasure overloads
  - Transparent comparators and hash/equality requirements
  - Using `std::weak_ptr` as an unordered-container key
- **Iterator and range concepts**
  - `std::basic_const_iterator` convertibility corrections
  - Common-reference requirement changes for indirectly-invocable concepts
  - Contiguous iterator conversion to pointers
  - Safer `filter_view` extensions
- **Container and range utilities**
  - `std::optional` range support
  - `std::span::at()`
  - `std::ignore` type specification
  - Flat-container fixes
- **Practical consequences**
  - Generic algorithm compatibility
  - Invalidation and const-correctness
  - Migration and implementation support

## Relevant WG21 Papers
- P2363R5
- P1901R2
- P2836R1
- P2997R1
- P3349R0
- P3725R3
- P3168R2
- P2821R5
- P2968R2
- P3567R2
