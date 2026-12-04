# Type Traits and Utility Improvements

## Topics
- **New type traits**
  - `std::is_virtual_base_of`
  - `std::is_sufficiently_aligned`
  - `std::is_within_lifetime`
- **Structural and constant-evaluation utilities**
  - `std::is_structural`
  - Standardized constexpr type ordering
  - `std::constant_wrapper`
- **Utility changes**
  - `std::apply_result`, `std::is_applicable`, and `std::is_nothrow_applicable`
  - `std::monostate` in `<utility>`
  - Comparison constraints for pair, tuple, optional, and variant
- **Examples and caveats**
  - Detecting virtual inheritance
  - Checking alignment preconditions
  - Type-level ordering and compile-time dispatch

## Relevant WG21 Papers
- P2985R0
- P2897R7
- P2641R4
- P3856R8
- P2830R10
- P2781R9
- P1317R2
- P0472R3
- P2944R3
