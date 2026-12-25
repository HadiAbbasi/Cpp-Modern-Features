# std::function_ref

## Topics
- **Non-owning callable reference**
  - Type-erased callable reference model
  - Lifetime and non-ownership contract
  - Comparison with function pointers, templates, and `std::function`
- **Type and invocation**
  - Signature, cv/ref, and noexcept properties
  - Callable compatibility and invocation
  - Storage and representation guarantees
- **API design**
  - Using `function_ref` in callback parameters
  - Avoiding dangling references
  - Overload and template design
- **Examples and performance**
  - Synchronous callback APIs
  - Algorithm customization
  - Cost versus `std::function` and templates

## Relevant WG21 Papers
- P0792R14
- P3961R1
