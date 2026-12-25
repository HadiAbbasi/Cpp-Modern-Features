# std::span and std::bitset Improvements

## Topics
- **Checked span access**
  - `std::span::at()`
  - Bounds checking and exception behavior
  - Comparison with unchecked `operator[]`
- **Span deduction**
  - CTAD for `std::span` with integral constants
  - Extent deduction and static versus dynamic extent
- **Bitset interoperability**
  - Interfacing `std::bitset` with `std::string_view`
  - String representation and parsing
- **Examples**
  - Safe access to array views
  - Compile-time extents
  - String-view-based bitset processing

## Relevant WG21 Papers
- P2821R5
- P3029R1
- P2697R1
