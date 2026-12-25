# constexpr Improvements in C++26

## Topics
- **Expanded constant evaluation**
  - `constexpr` cast from `void*`
  - `constexpr` placement `new`
  - `constexpr` exceptions and exception handling
  - Additional constexpr support across the standard library
- **Object construction and lifetime**
  - Storage and object creation during constant evaluation
  - Lifetime start and destruction constraints
  - Interaction with unions, allocation, and placement construction
- **Virtual and polymorphic behavior**
  - Relationship to constexpr virtual functions
  - Cross-reference to constexpr virtual inheritance
  - Dynamic dispatch constraints during constant evaluation
- **Library constexpr expansion**
  - `<cmath>` and `<complex>` constexpr support
  - Constexpr containers and adaptors
  - Constexpr memory algorithms and smart-pointer facilities
  - Constexpr atomic facilities where supported by the standard
- **Practical boundaries**
  - What remains forbidden in constant evaluation
  - Compile-time resource limits
  - Compile-time versus runtime performance
  - Examples that distinguish `constexpr`, `consteval`, and runtime evaluation

## Relevant WG21 Papers
- P2738R1
- P2747R2
- P3068R6
- P1383R2
- P3372R3
- P3508R0
- P3309R3
- P3037R6
