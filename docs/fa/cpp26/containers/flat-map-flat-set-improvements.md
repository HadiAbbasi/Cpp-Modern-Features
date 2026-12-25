# std::flat_map and std::flat_set Improvements

## Topics
- **Container model**
  - Flat associative containers and underlying sequence storage
  - Comparison with `std::map` and `std::set`
  - Key ordering, uniqueness, and lookup complexity
- **C++26 updates**
  - Flat-container defect fixes and API adjustments
  - Iterator and proxy/reference behavior
  - Initializer-list and range construction considerations
- **Performance and invalidation**
  - Cache locality and binary-search behavior
  - Insertion/erasure costs
  - Iterator/reference invalidation and storage movement
- **Practical selection**
  - Read-heavy versus mutation-heavy workloads
  - Choosing between node-based and flat associative containers
  - Examples and edge cases

## Relevant WG21 Papers
- P3567R2
