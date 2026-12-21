# std::optional Range Support and std::optional<T&>

## Topics
- **Range support**
  - Treating an optional as a zero-or-one-element range
  - Iteration and range concepts
  - Composing optional with views and range algorithms
- **Reference specialization**
  - `std::optional<T&>` semantics
  - Binding, rebinding, and lifetime rules
  - Comparison with `std::reference_wrapper` and pointers
- **Comparison and constraints**
  - Optional comparison constraint updates
  - Interaction with pair, tuple, and variant comparisons
- **Use cases and pitfalls**
  - Optional pipeline values
  - Non-owning optional references
  - Dangling-reference prevention and examples

## Relevant WG21 Papers
- P3168R2
- P3913R1
- P2988R12
- P3836R2
- P2944R3
