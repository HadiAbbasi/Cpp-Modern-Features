# Expansion Statements in  C++26

## Topics
- **Core syntax**
  - `template for` syntax
  - Compile-time iteration over a pack or tuple-like entity
  - Expansion scope and declaration behavior
- **Expansion semantics**
  - How each expansion produces declarations/statements
  - Interaction with structured bindings and pack elements
  - Supported expansion sources and constraints
- **Integration**
  - Use with `std::meta` reflection results
  - Use with `std::integer_sequence`
  - Use with tuple-like types and parameter packs
  - Relationship to fold expressions, `if constexpr`, and recursive templates
- **Practical use**
  - Generating repetitive member operations
  - Compile-time visitation of heterogeneous elements
  - Building serializers, formatters, and validators
- **Limitations**
  - Expansion ordering and scope
  - Error reporting and ill-formed expansions
  - Compile-time cost and code-size considerations

## Relevant WG21 Papers
- P1306R5
- P1789R3
