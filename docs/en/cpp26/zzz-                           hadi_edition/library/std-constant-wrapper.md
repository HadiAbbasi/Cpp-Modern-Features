# std::constant_wrapper

## Topics
- **Compile-time value wrapper**
  - Purpose and relationship to non-type template parameters
  - Representing values as types/structural constants
  - Template argument deduction and value semantics
- **API and semantics**
  - Construction and stored value
  - Conversions and comparisons
  - Structural-type requirements
  - Interaction with `std::function_ref`
- **Use cases**
  - Compile-time callable configuration
  - Value-based template customization
  - Bridging value and type-level programming
- **Limitations**
  - Structural type restrictions
  - Constant-expression requirements
  - Comparison with `std::integral_constant`

## Relevant WG21 Papers
- P2781R9
- P3978R3
- P3948R1
