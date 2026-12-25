# Language Safety and Error-Handling Improvements in c++26

## Topics
- **Erroneous behavior**
  - Distinction between undefined behavior and erroneous behavior
  - Erroneous values and erroneous reads
  - Implementation latitude and diagnostic expectations
- **Uninitialized reads**
  - C++26 rules for uninitialized automatic storage
  - `[[indeterminate]]` attribute and its semantics
  - Indeterminate versus erroneous values
  - Initialization strategies and safety implications
- **Dangling reference prevention**
  - Disallowing returned references bound to temporaries
  - Affected return statements and deduction cases
  - Lifetime extension rules and safe alternatives
- **Related core-language safety changes**
  - Deleting pointers to incomplete types
  - Trivial infinite loops and their defined behavior
  - Making non-encodable string literals ill-formed
- **Practical guidance**
  - Sanitizers and compiler diagnostics
  - RAII and initialization discipline
  - Migration of legacy code

## Relevant WG21 Papers
- P2795R5
- P3684R1
- P2748R5
- P3144R2
- P2809R3
- P1854R4
