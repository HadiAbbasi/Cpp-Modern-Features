# Placeholder Variables Without Names in C++26

## Topics
- **Syntax and intent**
  - Declaration of a variable without an identifier
  - Difference from omitting a declaration entirely
  - Use in scopes requiring a declaration
- **Semantics**
  - Initialization and lifetime
  - Type deduction and declaration specifiers
  - Warnings and unused-variable diagnostics
- **Use cases**
  - Structured bindings where only selected elements matter
  - RAII objects whose destructor has side effects
  - Generic code and intentionally ignored values
- **Limitations**
  - When an actual named variable is still required
  - Readability and style considerations
  - Compiler support

## Relevant WG21 Papers
- P2169R4
