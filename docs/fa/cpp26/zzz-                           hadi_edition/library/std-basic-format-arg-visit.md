# std::basic_format_arg::visit

## Topics
- **Member visitation API**
  - New member `visit()` on `std::basic_format_arg`
  - Relationship to format-argument type erasure
  - Visitor and return-type requirements
- **Formatting internals**
  - Handling stored argument categories
  - Custom formatter and type-erasure interactions
  - Comparison with prior visitation mechanisms
- **Examples and constraints**
  - Custom formatting infrastructure
  - Lifetime and invalid argument considerations
  - Implementation and feature-test support

## Relevant WG21 Papers
- P2637R3
