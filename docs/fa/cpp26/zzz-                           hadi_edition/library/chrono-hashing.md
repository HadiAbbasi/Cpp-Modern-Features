# Hashing Support for Chrono Value Classes

## Topics
- **Hashing model**
  - Hash support for chrono value classes
  - Equality and hash consistency requirements
- **Affected types**
  - Time points, durations, calendar types, and related chrono values
  - Hashability and unordered-container compatibility
- **Use cases**
  - Chrono values as unordered-map keys
  - Caching and indexing time-related data
- **Portability**
  - Feature-test macro
  - Custom hashers before C++26
  - Implementation support

## Relevant WG21 Papers
- P2592R3
