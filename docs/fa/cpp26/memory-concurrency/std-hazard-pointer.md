<div align="center">

[🇺🇸 English](../../../en/cpp26/memory-concurrency/std-hazard-pointer.md) | [🇮🇷 فارسی](./std-hazard-pointer.md)

</div>



# std::hazard_pointer

## Topics
- **Problem and algorithm**
  - Safe memory reclamation in lock-free data structures
  - Use-after-free race in lock-free readers
  - Hazard pointer protection and retire/reclaim lifecycle
- **C++26 API**
  - `<hazard_pointer>` header and core types
  - Hazard pointer objects and protected pointers
  - Protecting and validating a pointer
  - Retiring objects and reclamation callbacks
- **Memory model**
  - Publication and ordering requirements
  - ABA problem: what hazard pointers do and do not solve
  - Thread registration, records, and reclamation scans
- **Design and performance**
  - Per-thread/per-object overhead
  - Reclamation latency and memory retention
  - Comparison with epoch-based reclamation, RCU, and reference counting
- **Examples and correctness**
  - Lock-free stack or linked structure
  - Correct protection loop
  - Exception safety and shutdown behavior

## Relevant WG21 Papers
- P2530R3


--- 
## 🤝 مشارکت کنندگان

<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](https://t.me/ad1mi2n) |

</div>