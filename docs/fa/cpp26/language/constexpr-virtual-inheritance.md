# constexpr Virtual Inheritance in C++26

## Topics
- **Previous restriction**
  - Why virtual inheritance was restricted in constant expressions
  - Base-subobject layout and construction order
- **C++26 change**
  - Permitted constexpr operations involving virtual bases
  - Construction, destruction, and conversion rules
  - Interaction with constexpr constructors and destructors
- **Examples and boundaries**
  - Constant-evaluated class hierarchies
  - Diamond inheritance examples
  - Remaining restrictions and diagnostics
  - Design implications for constexpr polymorphic types

## Relevant WG21 Papers
- P3533R2
