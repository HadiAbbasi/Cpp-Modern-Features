# Reflection

## Topics
- **Reflection model**
  - Compile-time reflection and the C++26 reflection model
  - Reflection values and `std::meta::info`
  - Splicing and reflection expressions
  - Relationship between source entities and reflected entities
- **Reflection queries**
  - Type and declaration reflection
  - Members, bases, enumerators, functions, and data members
  - Names, types, access properties, and source information
  - Filtering and traversing reflected declarations
- **Meta library**
  - `<meta>` header and `std::meta` namespace
  - Core reflection operations and query facilities
  - `meta::info` representation and comparisons
  - Reflection ranges and iteration
  - Reflection errors and constexpr exception-based handling
- **Code generation and metaprogramming**
  - Generating declarations and types from reflected information
  - `define_static_string`, `define_static_array`, and `define_static_object`
  - Splicing declarations and expressions
  - Serialization, registration, and binding-generation use cases
- **Constraints and pitfalls**
  - Access control and visibility
  - ODR, linkage, modules, and translation-unit boundaries
  - Compile-time cost and diagnostics
  - What reflection does not provide: unrestricted runtime reflection or arbitrary source rewriting
- **Practical examples**
  - Tuple/aggregate inspection
  - Enum metadata and string conversion
  - Generic serialization or validation metadata
  - Compile-time registration and generated APIs

## Relevant WG21 Papers
- P2996R13
- P3096R12
- P3293R3
- P3394R4
- P3795R2
- P3491R3
- P3560R2
