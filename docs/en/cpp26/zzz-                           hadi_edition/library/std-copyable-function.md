# std::copyable_function

## Topics
- **Callable wrapper model**
  - Copyable type-erased callable wrapper
  - Comparison with `std::function` and `std::move_only_function`
  - Copyability and ownership
- **Type signature**
  - cv/ref-qualified call signatures
  - `noexcept` function types
  - Callable constraints and invocation
- **Semantics**
  - Empty state and invocation behavior
  - Target storage and exception guarantees
  - Const-correct invocation
- **API design and examples**
  - Callbacks stored in copyable objects
  - Const-callable and ref-qualified targets
  - Performance and small-object optimization considerations

## Relevant WG21 Papers
- P2548R6
