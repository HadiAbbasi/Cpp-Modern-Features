# Saturation Arithmetic

## Topics
- **Arithmetic problem**
  - Overflow in bounded integer domains
  - Saturating versus wrapping and checked arithmetic
- **C++26 API**
  - Saturating add, subtract, multiply, divide, and related operations
  - Type requirements and result types
  - Header and feature-test macro
- **Semantics**
  - Upper and lower bound saturation
  - Signed and unsigned behavior
  - Promotion and conversion rules
  - Division edge cases
- **Use cases**
  - Counters and quotas
  - Fixed-point and embedded arithmetic
  - Image and signal processing
- **Comparison and testing**
  - Saturation versus `std::ckd_*` checked arithmetic
  - Saturation versus compiler intrinsics
  - Boundary-value tests

## Relevant WG21 Papers
- P0543R3
