# std::linalg and Linear Algebra

## Topics
- **Library design**
  - `<linalg>` header and free-function interface
  - Relationship to BLAS and established numerical libraries
  - Execution policies and customization points
- **Data representation**
  - Matrices, vectors, and multidimensional views
  - Interoperation with `std::mdspan`
  - Layouts, strides, accessors, and storage order
- **Operations**
  - Matrix-vector and matrix-matrix products
  - Rank updates and factorizations
  - Triangular solves and related routines
  - Numerical algorithms included in the standardized interface
- **Customization and performance**
  - Backend selection and implementation strategies
  - Execution and parallelization considerations
  - Temporary storage and workspace management
  - Numerical stability and precision
- **Practical use**
  - Dense linear algebra examples
  - Integration with existing arrays and views
  - Comparison with Eigen, BLAS, and handwritten loops
  - Limitations of the standardized interface

## Relevant WG21 Papers
- P1673R13
- P3050R2
- P3222R0
- P3371R5
