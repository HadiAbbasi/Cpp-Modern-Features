# Memory Management and Polymorphism Library Improvements

## Topics
- **Allocator and memory facilities**
  - Undeprecating `std::polymorphic_allocator::destroy`
  - Constexpr specialized memory algorithms
  - More constexpr containers and adaptors
- **Smart pointers**
  - Enabling `std::weak_ptr` as unordered associative-container keys
  - Constexpr `std::shared_ptr` and related facilities
- **Polymorphic value types**
  - `std::indirect`
  - `std::polymorphic`
  - Value-like ownership and polymorphic object semantics
- **Type-erased allocation**
  - Consistent type-erased allocator use in `std::promise` and `std::packaged_task`
- **Examples and design**
  - Choosing between `unique_ptr`, `shared_ptr`, `indirect`, and `polymorphic`
  - Allocator-aware generic code
  - Lifetime and exception-safety considerations

## Relevant WG21 Papers
- P2875R4
- P3508R0
- P3372R3
- P1901R2
- P3037R6
- P3019R14
- P3503R3
