# std::mdspan Improvements

## Topics
- **Subviews**
  - `std::submdspan` interface
  - Slice specifiers and subview extents
  - Subview mapping, layout, and accessor behavior
- **Layout and padding**
  - Padded mdspan layouts
  - Stride and padding semantics
  - Alignment and performance considerations
- **Dimensions and deduction**
  - `std::dims`
  - CTAD with integral constants
  - `std::mdspan::at()` checked access
- **Accessors**
  - `std::aligned_accessor`
  - Accessor policy and pointer over-alignment
- **Examples**
  - Matrix blocks and tensor slices
  - Interoperation with `std::linalg`
  - Bounds checking and layout pitfalls

## Relevant WG21 Papers
- P2630R4
- P3355R1
- P3663R3
- P3982R2
- P2642R6
- P2389R2
- P3383R3
- P3029R1
- P2897R7
