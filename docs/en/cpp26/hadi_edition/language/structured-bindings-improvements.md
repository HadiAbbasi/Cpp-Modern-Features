# Structured Bindings Improvements

## Topics
- **Structured bindings as conditions**
  - Declaration as an `if`/`switch` condition
  - Lifetime and scope of the hidden entity
  - Testing whether the decomposition succeeded
- **Structured-binding packs**
  - Introducing a pack in a structured binding
  - Pack expansion and decomposition of tuple-like objects
  - Using the pack with pack indexing and expansion statements
- **Attributes and constexpr**
  - Attributes on structured bindings
  - `constexpr` structured bindings and references to constexpr variables
- **Semantics and compatibility**
  - Decomposition rules for arrays, tuple-like types, and classes
  - Reference and value behavior
  - Interactions with existing structured-binding rules
- **Examples and limitations**
  - Map lookup and optional-like results
  - Tuple and aggregate decomposition
  - Template metaprogramming examples
  - Compiler support and feature-test macros

## Relevant WG21 Papers
- P0963R3
- P1061R10
- P0609R3
- P2686R5
