# Trivial Unions

## Topics
- **Union object model**
  - Triviality rules before C++26
  - Relaxed union special-member and lifetime rules
  - Implicit object creation and active-member considerations
- **Construction and destruction**
  - Default construction and destruction of union members
  - Trivial and non-trivial member types
  - Lifetime transitions and explicit member activation
- **Use cases and safety**
  - Tagged unions and variant-like storage
  - Low-level storage and ABI considerations
  - Correctly managing active members
  - Undefined, erroneous, and invalid lifetime operations
- **Examples**
  - Unions containing non-trivial members
  - Manual lifetime management
  - Comparison with `std::variant`

## Relevant WG21 Papers
- P3074R7
- P3726R2
