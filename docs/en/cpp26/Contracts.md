<div align="center">

[🇺🇸 English](./contracts.md) | [🇮🇷 فارسی](../../fa/cpp26/contracts.md)

</div>

----

# Contracts in C++26

Formally adopted into the **C++26** Working Draft via proposal **P2900R8** ("Contracts for C++") and supported by the operational semantic framework in **P2896R0** ("Contract Violation Handlers"), **Contracts** introduce standardized, first-class language support for Design-by-Contract (DbC) software engineering.

For decades, C++ developers relied on crude preprocessor macros like `assert()`, vendor-specific intrinsics (such as `__builtin_assume` or `__assume`), or custom exception-throwing guard clauses. These legacy techniques suffer from severe limitations: they lack uniform build-time observability, introduce inconsistent runtime evaluation modes, cannot formalize function postconditions observing return values without boilerplate, and cannot safely communicate optimization invariants across compilation boundaries.

Contracts in C++26 provide a declarative, syntax-level specification for **preconditions**, **postconditions**, and **assertions**, backed by deterministic runtime violation handling and implementation-defined build modes.

```cpp
#include <contract>
#include <vector>
#include <span>

// Declarative contract specifications on function interfaces
template <typename T>
class RingBuffer {
public:
    // Preconditions checking parameters and class invariants
    void push(const T& item)
        pre (size() < capacity())
        post (size() == old(size()) + 1);

    // Postconditions can capture return values via [r] and compare against entry state
    T pop()
        pre (!empty())
        post [result] (size() == old(size()) - 1);

    [[nodiscard]] size_t size() const noexcept;
    [[nodiscard]] size_t capacity() const noexcept;
    [[nodiscard]] bool empty() const noexcept;
};
```

---

## Table of Contents

1. [Historical Context: From C++20 Withdrawal to C++26 Consensus](#1-historical-context-from-c20-withdrawal-to-c26-consensus)
2. [The Core Syntax: Contracts Specifications](#2-the-core-syntax-contracts-specifications)
   - [A. Preconditions: `pre`](#a-preconditions-pre)
   - [B. Postconditions: `post` & Return Value Inspection](#b-postconditions-post--return-value-inspection)
   - [C. Contract Assertions: `contract_assert`](#c-contract-assertions-contract_assert)
   - [D. Entry-State Snapshotting: The `old()` Operator](#d-entry-state-snapshotting-the-old-operator)
3. [Evaluation Semantics & Build Semantic Modes](#3-evaluation-semantics--build-semantic-modes)
   - [Enforce (Checked) Mode](#enforce-checked-mode)
   - [Ignore (Unchecked) Mode](#ignore-unchecked-mode)
   - [Observe / Audit Semantics](#observe--audit-semantics)
4. [Contract Violation Mechanics: Handling & Termination](#4-contract-violation-mechanics-handling--termination)
5. [Contracts vs. Legacy Idioms: Technical Comparison](#5-contracts-vs-legacy-idioms-technical-comparison)
   - [`assert()` vs. Contracts](#assert-vs-contracts)
   - [Exceptions vs. Contracts](#exceptions-vs-contracts)
   - [Optimizer Assumptions & Undefined Behavior (UB)](#optimizer-assumptions--undefined-behavior-ub)
6. [Advanced Systems Patterns](#6-advanced-systems-patterns)
   - [A. Zero-Copy Span Slice Validation](#a-zero-copy-span-slice-validation)
   - [B. Hardware Register & Real-Time Constraints](#b-hardware-register--real-time-constraints)
7. [Constraints, Limitations, and Traps](#7-constraints-limitations-and-traps)
8. [Contributors](#8-contributors)

---

## 1. Historical Context: From C++20 Withdrawal to C++26 Consensus

Contracts were initially voted into the C++20 working draft (via P0542R5). However, deep divisions within the ISO committee—specifically concerning how compiler optimization passes treat unchecked contract violations, macro collision issues, and undefined behavior hazards—led to their complete removal from C++20 at the Cologne meeting (2019).

Between 2019 and 2024, the Contracts Study Group (**SG21**) designed a clean, ground-up proposal with unified consensus:
- **P2900R8** established an unambiguous, keyword-based syntax (`pre`, `post`, `contract_assert`) replacing bracket-style attributes (`[[expects]]`, `[[ensures]]`, `[[assert]]`).
- Clear separation between **language syntax** and **evaluation semantics**, allowing build systems to define checking behavior without vendor lock-in.
- Elimination of automatic, silent undefined behavior conversions from unchecked contracts unless explicitly configured via optimizer-assumption build profiles.

---

## 2. The Core Syntax: Contracts Specifications

Contracts attach declaratively to the function declaration and within function bodies.

```text
+-----------------------------------------------------------------------------------------+
|                                C++26 Contract Anatomy                                   |
+-----------------------------------------------------------------------------------------+
|   ReturnType FunctionName(Args...)                                                      |
|       pre (precondition_expression)                                                     |
|       post [identifier] (postcondition_expression_referencing_identifier_or_old)        |
|   {                                                                                     |
|       // Function body                                                                  |
|       contract_assert(internal_invariant_expression);                                   |
|   }                                                                                     |
+-----------------------------------------------------------------------------------------+
```

### A. Preconditions: `pre`
Preconditions dictate what conditions callers must satisfy prior to function invocation. They can inspect function parameters and accessible object state:

```cpp
#include <span>
#include <cstdint>

// Preconditions ensure callers do not invoke the function with invalid state
void process_packet(std::span<const uint8_t> payload, uint16_t checksum)
    pre (!payload.empty())
    pre (payload.size() <= 1500)
{
    // Implementation assumes payload is within [1, 1500] bytes
}
```

Multiple preconditions are evaluated sequentially from top to bottom.

---

### B. Postconditions: `post` & Return Value Inspection
Postconditions define the safety contract the function promises upon successful completion. Postconditions introduce an optional return value identifier enclosed in square brackets `[id]`:

```cpp
#include <cmath>

// Postcondition binds the return value to identifier 'res'
double safe_sqrt(double x)
    pre (x >= 0.0)
    post [res] (res >= 0.0 && !std::isnan(res))
{
    return std::sqrt(x);
}
```

If the function exits via an exception, postconditions are **not** evaluated.

---

### C. Contract Assertions: `contract_assert`
Inside statement bodies, `contract_assert` acts as a first-class replacement for `assert()`:

```cpp
void execute_transaction(Account& src, Account& dst, uint64_t amount)
    pre (src.balance() >= amount)
{
    src.debit(amount);
    dst.credit(amount);

    // Internal invariant check: total system state consistency
    contract_assert(src.id() != dst.id());
}
```

---

### D. Entry-State Snapshotting: The `old()` Operator
A recurring challenge in postconditions is comparing the final output against values as they existed upon function entry. C++26 addresses this with the `old()` operator:

```cpp
class Counter {
    int count = 0;
public:
    int increment(int step)
        pre (step > 0)
        post [ret] (ret == old(count) + step && count == ret)
    {
        count += step;
        return count;
    }
};
```

When evaluated, `old(expression)` copies the result of `expression` upon function entry so the postcondition expression can compute relative state differences.

---

## 3. Evaluation Semantics & Build Semantic Modes

The C++26 standard decouples contract syntax from build configurations. The implementation provides distinct evaluation semantics selectable via compiler build flags:

```text
+-----------------------------------------------------------------------------------------+
|                               Build Semantic Modes Matrix                               |
+-----------------------------------------------------------------------------------------+
| Mode                | Predicate Evaluated? | On Failure                                 |
+---------------------+----------------------+--------------------------------------------+
| ignore              | No                   | Execution proceeds (Zero overhead)         |
| enforce             | Yes                  | Invokes contract violation handler; aborts |
| observe             | Yes                  | Invokes handler; resumes execution         |
+-----------------------------------------------------------------------------------------+
```

### Enforce (Checked) Mode
- Standard defensive debug / test profile.
- All active contract predicates are evaluated at runtime.
- If a predicate evaluates to `false`, the implementation invokes the **contract violation handler** and terminates execution (typically via `std::terminate` or `std::abort`).

### Ignore (Unchecked) Mode
- Production / maximum throughput profile.
- The compiler emits no instructions for evaluating contract checks.
- Zero runtime overhead: no branching, no stack preservation, and no cache pollution.

### Observe / Audit Semantics
- Allows runtime telemetry gathering.
- The violation handler is invoked to log or emit diagnostics without immediately aborting the process.

---

## 4. Contract Violation Mechanics: Handling & Termination

When a checked contract fails, the runtime invokes a standardized violation handler conforming to `<contract>`:

```cpp
#include <contract>
#include <iostream>

// Standard C++26 Contract Violation Handler Signature
void handle_contract_violation(const std::contracts::contract_violation& violation) noexcept {
    std::cerr << "CONTRACT VIOLATION:\n"
              << "  File:       " << violation.location().file_name() << '\n'
              << "  Line:       " << violation.location().line() << '\n'
              << "  Function:   " << violation.location().function_name() << '\n'
              << "  Comment:    " << violation.comment() << '\n'
              << "  Kind:       " << static_cast<int>(violation.kind()) << '\n';
    
    // Default enforce semantic aborts here
}
```

The `std::contracts::contract_violation` object exposes standard source location information (`std::source_location`), the stringified failed predicate (`comment()`), and the contract kind (`pre`, `post`, or `contract_assert`).

---

## 5. Contracts vs. Legacy Idioms: Technical Comparison

```text
+-----------------------------------------------------------------------------------------+
|                               Contracts vs Legacy Mechanisms                            |
+-----------------------------------------------------------------------------------------+
| Metric                 | assert()              | Exceptions          | C++26 Contracts  |
+------------------------+-----------------------+---------------------+------------------+
| Language Level         | Preprocessor Macro    | Language Keyword    | Interface Syntax |
| Usable in Declarations | No (Body only)        | No (Body only)      | Yes (Headers)    |
| Return Value Trapping  | No                    | No                  | Yes (post [r])   |
| Entry State Capture    | Manual copy temp vars | Manual boilerplate  | Native old(...)  |
| Production Cost        | Controlled by NDEBUG  | Unwinding tables    | Configurable     |
+-----------------------------------------------------------------------------------------+
```

### `assert()` vs. Contracts
- `assert()` is purely localized to function bodies. Callers inspecting library headers cannot programmatically deduce caller obligations.
- Contracts appear directly in the **function interface declaration**. Static analyzers, documentation tools, and IDEs can read contracts without access to internal implementation source code.

### Exceptions vs. Contracts
- **Exceptions** represent **operational runtime errors** (e.g., file not found, disk full, network timeout). The system is designed to recover from them.
- **Contracts** represent **programmer logic bugs** (invariants broken, preconditions violated). A contract violation signifies defective code that should not proceed execution in a corrupt state.

### Optimizer Assumptions & Undefined Behavior (UB)
In earlier proposals, compilers were permitted to treat unchecked contracts as guaranteed optimization assumptions (`__builtin_assume`), causing subtle and dangerous undefined behavior when code contained latent bugs. 

**C++26 eliminates this hazard by default**: in `ignore` mode, contracts are simply ignored and do not introduce UB assumptions unless the build configuration explicitly instructs the toolchain to treat ignored contracts as optimization assumptions.

---

## 6. Advanced Systems Patterns

### A. Zero-Copy Span Slice Validation
In network protocols or low-latency stream processing, validating sub-spans avoids out-of-bounds pointer arithmetic:

```cpp
#include <span>
#include <cstddef>

template <typename T>
[[nodiscard]] constexpr std::span<T> slice(std::span<T> source, size_t offset, size_t count)
    pre (offset <= source.size())
    pre (count <= source.size() - offset)
    post [sub] (sub.data() == source.data() + offset && sub.size() == count)
{
    return source.subspan(offset, count);
}
```

---

### B. Hardware Register & Real-Time Constraints
In embedded and real-time firmware, contracts enforce register alignments and boundary limits without runtime branch divergence in production:

```cpp
struct DmaController {
    volatile uint32_t* base_register;

    void configure_buffer(uintptr_t physical_address, size_t length)
        pre (physical_address != 0)
        pre ((physical_address % 64) == 0) // Cache-line alignment precondition
        pre (length > 0 && length <= 65536)
    {
        // Program hardware DMA descriptors directly without redundant checks
        base_register[0] = static_cast<uint32_t>(physical_address);
        base_register[1] = static_cast<uint32_t>(length);
    }
};
```

---

## 7. Constraints, Limitations, and Traps

### 1. No Side Effects in Contract Predicates
Contract expressions **must not modify visible state**. A predicate that produces side effects changes program semantics depending on whether contracts are enabled or disabled:

```cpp
// DANGEROUS ANTI-PATTERN: Side effects inside predicate
int counter = 0;

void bad_function()
    pre (++counter < 10) // BUG: 'counter' value diverges between debug and release builds!
{
    // ...
}
```

### 2. Virtual Function Overriding Rules
When a derived class overrides a virtual member function:
- Preconditions **cannot be tightened** (Liskov Substitution Principle).
- Postconditions **cannot be weakened**.
- Standardized subtyping rules prevent derived classes from introducing arbitrary, conflicting preconditions.

### 3. Infinite Recursion Hazards
If a function called inside a contract predicate itself declares a contract that invokes the first function, an infinite evaluation loop can occur. Predicates should rely on pure, trivial, non-throwing inspection functions.

---

## 8. Contributors

| GitHub | LinkedIn | Email | Site | Telegram |
|---|---|---|---|---|
| [Ordikhani](https://github.com/Ordikhani) | | [Ordikhani](mailto:ordikhanifateme@gmail.com) | | [Ordikhani](https://t.me/OrdikhaniFateme) |