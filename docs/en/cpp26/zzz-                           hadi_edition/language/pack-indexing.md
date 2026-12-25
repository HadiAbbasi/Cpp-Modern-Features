# Pack Indexing

## Topics
- **Syntax and semantics**
  - Pack indexing expression: `args...[I]`
  - Pack indexing specifier in template parameter contexts
  - Zero-based indexing and valid index requirements
  - Value category, type, and cv/ref preservation
- **Supported pack kinds**
  - Template parameter packs
  - Function parameter packs
  - Other permitted pack contexts
  - Type packs versus expression packs
- **Template programming**
  - Selecting a single type or value from a pack
  - Combining pack indexing with `decltype`, `sizeof...`, and constraints
  - Pack indexing versus recursive templates and `std::tuple`/`std::get`
- **Limitations and examples**
  - Out-of-range and dependent indices
  - Diagnostics and instantiation behavior
  - Examples with variadic functions, tuples, and type traits

## Relevant WG21 Papers
- P2662R3
