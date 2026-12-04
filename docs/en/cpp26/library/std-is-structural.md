# std::is_structural

## Topics
- **Structural types**
  - Definition and role of structural types
  - Structural class type requirements
  - Public members, bases, and structural subobjects
- **Trait interface**
  - `std::is_structural` and variable template
  - Supported type categories and cv handling
  - Relationship to NTTP eligibility
- **Metaprogramming use**
  - Constraining non-type template parameters
  - Diagnostics and concepts
  - Interaction with `std::constant_wrapper` and reflection
- **Examples and caveats**
  - Positive and negative structural-type examples
  - Why private or mutable state matters
  - Differences from triviality and standard-layout traits

## Relevant WG21 Papers
- P3856R8
- P3861R1
