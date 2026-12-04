# Contracts

## Topics
- **Contract assertions**
  - Preconditions: `pre`
  - Postconditions: `post`
  - Assertion statements: `contract_assert`
  - Predicate syntax, evaluation context, and restrictions
- **Contract semantics**
  - Contract assertion levels and evaluation semantics
  - Evaluation modes and their consequences
  - Contract violation detection and handling
  - Violation handler and customization points
  - Interaction with exceptions, termination, and side effects
- **Design and usage**
  - Expressing API requirements and guarantees
  - Class invariants and function contracts
  - Contracts versus `assert`, exceptions, and defensive checks
  - Contracts in templates, virtual functions, and library interfaces
  - ABI, optimization, and build-configuration considerations
- **Practical concerns**
  - Examples for preconditions, postconditions, and assertions
  - Incorrect and dangerous contract predicates
  - Testing and deployment strategies
  - Feature-test macros and implementation support

## Relevant WG21 Papers
- P2900R14
