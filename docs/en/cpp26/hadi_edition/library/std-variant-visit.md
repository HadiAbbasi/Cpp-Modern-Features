# std::variant::visit

## Topics
- **Member visitation**
  - New member `std::variant::visit()` interface
  - Relationship to `std::visit` free function
  - Visitor invocation and return-type rules
- **Semantics**
  - Valueless-by-exception behavior
  - Overload resolution and cv/ref categories
  - Exhaustiveness and visitation across alternatives
- **Design and examples**
  - Encapsulating visitation in variant-oriented APIs
  - Comparison with free-function visitation
  - Error handling and performance

## Relevant WG21 Papers
- P2637R3
