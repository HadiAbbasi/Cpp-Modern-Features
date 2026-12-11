<div align="center">

[🇺🇸 English](./pre.md) | [🇮🇷 فارسی](../../fa/cpp26/pre.md)

</div>

----

# `pre` (Preconditions) in C++26

Formally incorporated into the **C++26** Working Draft through **P2900R8** ("Contracts for C++") alongside **P2896R0** ("Contract Violation Handlers"), `pre` is a context-sensitive keyword used to declare **preconditions** directly on function interfaces.

In the Design-by-Contract (DbC) formalism, a precondition establishes a binding operational contract: it specifies the exact predicate that the caller **must satisfy** before control transfers to the callee. If the caller invokes the function when the predicate evaluates to `false`, a contract violation occurs immediately at the interface boundary before the callee's implementation executes.

```cpp
#include <contract>
#include <span>
#include <cstddef>

// Preconditions explicitly specify input domain constraints in the declaration
double calculate_sample_variance(std::span<const double> samples, std::size_t degrees_of_freedom)
    pre (!samples.empty())
    pre (degrees_of_freedom < samples.size())
{
    // Implementation proceeds knowing bounds and arithmetic constraints are satisfied
    double mean = compute_mean(samples);
    double accum = 0.0;
    for (double val : samples) {
        double diff = val - mean;
        accum += diff * diff;
    }
    return accum / static_cast<double>(samples.size() - degrees_of_freedom);
}
```

---

## Table of Contents

1. [Motivation: Caller Obligations vs. Internal Defensive Checks](#1-motivation-caller-obligations-vs-internal-defensive-checks)
2. [Syntax & Language Placement Rules](#2-syntax--language-placement-rules)
   - [Basic Clause Structure](#basic-clause-structure)
   - [Chaining Multiple `pre` Conditions](#chaining-multiple-pre-conditions)
   - [Scope & Access Control of Predicate Parameters](#scope--access-control-of-predicate-parameters)
3. [Evaluation Order & Execution Semantics](#3-evaluation-order--execution-semantics)
   - [Evaluation Boundary: Caller vs. Callee Frame](#evaluation-boundary-caller-vs-callee-frame)
   - [Short-Circuiting Behavior](#short-circuiting-behavior)
4. [Inheritance, Polymorphism, and the Liskov Substitution Principle (LSP)](#4-inheritance-polymorphism-and-the-liskov-substitution-principle-lsp)
5. [Comparative Analysis: `pre` vs. Legacy Verification Patterns](#5-comparative-analysis-pre-vs-legacy-verification-patterns)
   - [`pre` vs. `assert()` Macro](#pre-vs-assert-macro)
   - [`pre` vs. Exception Throws (`std::invalid_argument`)](#pre-vs-exception-throws-stdinvalid_argument)
   - [`pre` vs. C++20 Concepts Constraints](#pre-vs-c20-concepts-constraints)
6. [Hardware & Low-Latency Systems Applications](#6-hardware--low-latency-systems-applications)
   - [A. Pointer Alignment & Cache-Line Alignment](#a-pointer-alignment--cache-line-alignment)
   - [B. Circular Ring Buffer Descriptors](#b-circular-ring-buffer-descriptors)
7. [Compilation Traps, Invariants, and Diagnostics](#7-compilation-traps-invariants-and-diagnostics)
8. [Contributors](#8-contributors)

---

## 1. Motivation: Caller Obligations vs. Internal Defensive Checks

Prior to C++26, differentiating between an interface contract violation (a bug in the calling code) and an internal computation failure required compromise:

```cpp
// Legacy approach: Ambiguous boundary
void transmit_frame(const uint8_t* buffer, size_t len) {
    assert(buffer != nullptr); // 1. assert() is invisible to header readers and stripped in release builds
    if (len > 1500) {          // 2. Exception throws introduce runtime branch penalties and unwind tables
        throw std::invalid_argument("MTU exceeded");
    }
    // Execution...
}
```

This pattern suffers from fundamental architectural flaws:
- **Opacity**: Callers inspecting the header interface cannot programmatically extract the valid parameter domain without reverse-engineering the function body or reading potentially stale comments.
- **Microarchitectural Penalties**: Runtime defensive branches (`if (!valid) throw ...`) disrupt branch predictors and prevent vectorization in tight internal loops.
- **Diagnostic Drift**: Macros like `assert()` evaluate inside the function body, creating ambiguous backtraces where the violation appears to be the fault of the callee rather than the caller.

The `pre` keyword shifts verification to the **function interface declaration**, providing unambiguous caller obligations that static analyzers, IDEs, and compilers can observe across translation units.

---

## 2. Syntax & Language Placement Rules

### Basic Clause Structure
A precondition clause is declared after the function parameter list and any member qualifiers (`const`, `noexcept`, `&`, `&&`), preceding the function body or semicolon:

```cpp
// Free function
int divide(int numerator, int denominator)
    pre (denominator != 0);

// Member function with qualifiers
class Socket {
public:
    void send_sync(const void* data, size_t bytes) const noexcept
        pre (data != nullptr)
        pre (bytes > 0);
};
```

### Chaining Multiple `pre` Conditions
Multiple `pre` conditions may be attached to a single declaration. They evaluate in source order:

```cpp
void update_lookup_table(int* table, size_t index, int value)
    pre (table != nullptr)
    pre (index < 1024)
    pre (value >= 0 && value <= 255)
{
    table[index] = value;
}
```

Breaking compound expressions into separate `pre` statements allows the runtime contract handler to report the exact failing clause rather than an opaque boolean expression.

### Scope & Access Control of Predicate Parameters
A `pre` predicate can access:
- Any parameter declared in the function's parameter list.
- All member variables and methods that have matching access permissions at the site of the declaration (e.g., `public` functions can only inspect `public` members in their contracts, preventing encapsulation leaks in public headers).

```cpp
class Account {
public:
    [[nodiscard]] double balance() const noexcept;

    // Legal: balance() is public and accessible to callers
    void withdraw(double amount)
        pre (amount > 0.0)
        pre (amount <= balance());

private:
    uint64_t internal_id_;
    // ILLEGAL in public member function contract:
    // void bad_func() pre (internal_id_ != 0); // Error: private member leak
};
```

---

## 3. Evaluation Order & Execution Semantics

```text
+-----------------------------------------------------------------------------------------+
|                                Precondition Execution Cycle                             |
+-----------------------------------------------------------------------------------------+
| Caller invokes target_function(arg1, arg2)                                              |
|   │                                                                                     |
|   ├── 1. Evaluate Arguments (arg1, arg2 bound to parameter names)                       |
|   │                                                                                     |
|   ├── 2. Evaluate 'pre' Clauses (Sequentially top-to-bottom)                            |
|   │      ├── Expression evaluates to true  ──> Evaluate next 'pre'                      |
|   │      │                                                                              |
|   │      └── Expression evaluates to false ──> Invoke Contract Violation Handler        |
|   │                                            └── Terminate / Observe (Per build mode) |
|   │                                                                                     |
|   └── 3. All 'pre' conditions satisfied: Enter Target Function Body                     |
+-----------------------------------------------------------------------------------------+
```

### Evaluation Boundary: Caller vs. Callee Frame
Under P2900R8, preconditions evaluate logically at the boundary between the caller and the callee. Function arguments are fully evaluated and bound to their parameter names before the first `pre` expression executes. 

### Short-Circuiting Behavior
If a function declares multiple `pre` clauses:
```cpp
void access_node(Node* ptr)
    pre (ptr != nullptr)
    pre (ptr->is_valid()) // Safe: will never execute if ptr == nullptr
{
    // ...
}
```
If the first `pre` condition fails, execution halts immediately; subsequent `pre` conditions are **not evaluated**, preventing segmentation faults or null dereferences inside the contract predicates themselves.

---

## 4. Inheritance, Polymorphism, and the Liskov Substitution Principle (LSP)

In class hierarchies, preconditions must respect the **Liskov Substitution Principle**: a derived class must be substitutable for its base class without the caller having to alter expectations.

Under C++26 contract inheritance rules:
1. **No Tightening of Preconditions**: An overriding virtual function in a derived class cannot impose *stricter* preconditions than the base class.
2. **Precondition Weakening (Disjunction)**: If a derived class specifies a precondition, it is logically combined with the base class precondition using a logical OR (`||`):

$$\text{Effective Precondition} = \text{Precondition}_{\text{Base}} \lor \text{Precondition}_{\text{Derived}}$$

```cpp
class BaseReader {
public:
    virtual ~BaseReader() = default;
    
    // Base accepts lengths between 1 and 1024
    virtual void read_chunk(size_t len)
        pre (len > 0 && len <= 1024);
};

class JumboReader : public BaseReader {
public:
    // Derived relaxes the limit: accepts up to 4096 bytes
    // Effective precondition: (len <= 1024) || (len <= 4096) -> len <= 4096
    void read_chunk(size_t len) override
        pre (len > 0 && len <= 4096);
};
```

---

## 5. Comparative Analysis: `pre` vs. Legacy Verification Patterns

```text
+-----------------------------------------------------------------------------------------+
|                               Verification Mechanics Comparison                         |
+-----------------------------------------------------------------------------------------+
| Dimension             | assert()            | Exceptions          | C++26 'pre'         |
+-----------------------+---------------------+---------------------+---------------------+
| Intended Scope        | Debugging check     | Dynamic error       | Interface contract  |
| Semantic Role         | Implementation bug  | External condition  | Caller defect       |
| Declaration Location  | Function body only  | Function body only  | Interface signature |
| Static Analysis Check | Poor (Local only)   | None                | First-Class AST node|
| Release Overhead      | Zero (with -DNDEBUG)| Stack frame setup   | Configurable (mode) |
| Optimizer Assumption  | Non-standard hacks  | Not applicable      | Explicit build rule |
+-----------------------------------------------------------------------------------------+
```

### `pre` vs. `assert()` Macro
- `assert()` is an untyped preprocessor macro residing exclusively inside implementation blocks (`.cpp`). Callers compiling against a header file cannot observe an `assert()`.
- `pre` is an integral part of the C++ grammar and function type declaration, allowing automated tools, linters, and compilers to verify caller compliance at the call site.

### `pre` vs. Exception Throws (`std::invalid_argument`)
- **Exceptions** represent recoverable runtime errors triggered by unpredictable runtime inputs (e.g., parsing untrusted user input, dynamic hardware timeouts).
- **`pre` violations** represent unrecoverable programmer errors. If a caller calls `sqrt(-1.0)` on a function declared with `pre(x >= 0.0)`, the caller contains a programming bug that should be addressed during development rather than handled through runtime exception catch blocks.

### `pre` vs. C++20 Concepts Constraints
- **Concepts** enforce **type-level and syntactic constraints** at compile time (e.g., `std::integral<T>`, presence of `.size()`, equality comparability).
- **`pre` contracts** enforce **value-level and state constraints** at runtime or compile-time evaluation (e.g., `index < size()`, `pointer != nullptr`, `is_active() == true`).

---

## 6. Hardware & Low-Latency Systems Applications

### A. Pointer Alignment & Cache-Line Alignment
High-performance DSP, SIMD vectorization, and direct-memory-access (DMA) operations require memory addresses aligned to hardware architectural boundaries (e.g., 64-byte AVX-512 boundaries):

```cpp
#include <cstdint>
#include <cstddef>

void process_simd_stream(const float* __restrict__ input, float* __restrict__ output, size_t count)
    pre (input != nullptr)
    pre (output != nullptr)
    pre (reinterpret_cast<uintptr_t>(input) % 64 == 0)   // Cache-line aligned input
    pre (reinterpret_cast<uintptr_t>(output) % 64 == 0)  // Cache-line aligned output
    pre (count % 16 == 0)                                // Multiples of 512-bit registers
{
    // Compiler can emit aligned streaming load/store instructions (e.g., _mm512_load_ps)
    // without runtime alignment masking or fallback remainder loops
    #pragma GCC unroll 4
    for (size_t i = 0; i < count; i += 16) {
        // SIMD vector processing
    }
}
```

---

### B. Circular Ring Buffer Descriptors
Lock-free audio streaming and network packet rings require invariant indices:

```cpp
template <typename T, size_t Capacity>
class LockFreeQueue {
    static_assert((Capacity & (Capacity - 1)) == 0, "Capacity must be power-of-two");
public:
    void commit_write(size_t write_idx, size_t count)
        pre (count > 0)
        pre (count <= Capacity)
        pre (write_idx < Capacity)
    {
        // Safe lock-free pointer advance
        head_.store((write_idx + count) & (Capacity - 1), std::memory_order_release);
    }

private:
    std::atomic<size_t> head_{0};
};
```

---

## 7. Compilation Traps, Invariants, and Diagnostics

### 1. The Side-Effect Invariant Trap
Contract predicates must remain mathematically pure. Modifying observable state inside a `pre` condition produces dangerous bugs when toggling build modes:

```cpp
// CRITICAL BUG: Side-effects in precondition
void process_item(Queue& q)
    pre (q.pop_element() != nullptr) // BUG: State modified! In 'ignore' mode, pop never occurs!
{
    // ...
}
```
**Guideline**: Ensure all methods called within a `pre` clause are qualified as `const`, return non-void, and perform no mutating operations.

### 2. Redeclarations Must Match Exactly
If a function is declared across multiple translation units or forward-declared, the `pre` conditions must appear on the **first declaration** and cannot be redefined with conflicting expressions:

```cpp
// math_utils.h
int compute(int x) pre (x > 0);

// math_utils.cpp
int compute(int x) pre (x >= 0) // COMPILER ERROR: Precondition mismatch on redeclaration!
{
    return x * 2;
}
```

### 3. Evaluating Dependent Class Invariants
Preconditions cannot inspect uninitialized memory during construction. Therefore, constructors may only place `pre` conditions on their **incoming arguments**, not on member variables:

```cpp
class DeviceSession {
    int handle_;
public:
    // LEGAL: Validates input parameter
    explicit DeviceSession(int port)
        pre (port > 1024 && port <= 65535)
        : handle_(open_port(port)) {}

    // ILLEGAL: Member variable handle_ is not yet initialized when pre is evaluated
    // explicit DeviceSession(int port) pre (handle_ != -1);
};
```

---

## 8. Contributors

| GitHub | LinkedIn | Email | Site | Telegram |
|---|---|---|---|---|
| [Ordikhani](https://github.com/Ordikhani) | | [Ordikhani](mailto:ordikhanifateme@gmail.com) | | [Ordikhani](https://t.me/OrdikhaniFateme) |