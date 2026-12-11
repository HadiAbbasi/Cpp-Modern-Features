<div align="center">

[🇺🇸 English](./post.md) | [🇮🇷 فارسی](../../fa/cpp26/post.md)

</div>

----

# `post` (Postconditions) in C++26

Integrated into the **C++26** Working Draft through **P2900R8** ("Contracts for C++") alongside **P2896R0** ("Contract Violation Handlers"), `post` is a context-sensitive keyword used to declare **postconditions** directly on function interfaces.

In Design-by-Contract (DbC), a postcondition defines the callee's binding obligation: it specifies the predicate that the function **guarantees to satisfy** upon successful completion. If a function returns normally while its postcondition evaluates to `false`, a contract violation occurs immediately before control returns to the caller. C++26 introduces native syntax to bind return values (`post [r] (...)`) and capture pre-execution state using the companion `old()` operator (`post (state == old(state) + delta)`).

```cpp
#include <contract>
#include <vector>
#include <cstddef>

template <typename T>
class SafeVector {
    std::vector<T> data_;
public:
    // Postconditions verify state transitions and return value invariants
    void push_back(const T& value)
        post (size() == old(size()) + 1)
        post (!empty())
    {
        data_.push_back(value);
    }

    // Return value inspection via [result]
    T pop_back()
        pre (!empty())
        post [result] (size() == old(size()) - 1)
    {
        T item = std::move(data_.back());
        data_.pop_back();
        return item;
    }

    [[nodiscard]] std::size_t size() const noexcept { return data_.size(); }
    [[nodiscard]] bool empty() const noexcept { return data_.empty(); }
};
```

---

## Table of Contents

1. [Motivation: Callee Guarantees vs. Manual Return Inspection](#1-motivation-callee-guarantees-vs-manual-return-inspection)
2. [Syntax & Language Placement Rules](#2-syntax--language-placement-rules)
   - [Basic Clause Structure](#basic-clause-structure)
   - [Return Value Inspection: `post [identifier]`](#return-value-inspection-post-identifier)
   - [Chaining Multiple `post` Clauses](#chaining-multiple-post-clauses)
   - [Scope & Visibility of Variables in Postconditions](#scope--visibility-of-variables-in-postconditions)
3. [State Snapshotting: The `old()` Operator](#3-state-snapshotting-the-old-operator)
   - [Semantics of `old(expr)`](#semantics-of-oldexpr)
   - [Copy Costs and Storage Overhead](#copy-costs-and-storage-overhead)
   - [Reference Invalidation and Pointer Aliasing Hazards](#reference-invalidation-and-pointer-aliasing-hazards)
4. [Evaluation Timing & Execution Semantics](#4-evaluation-timing--execution-semantics)
   - [Normal Return vs. Exceptional Exit](#normal-return-vs-exceptional-exit)
   - [Order of Destruction and Evaluation Frames](#order-of-destruction-and-evaluation-frames)
5. [Inheritance, Polymorphism, and LSP (Postcondition Strengthening)](#5-inheritance-polymorphism-and-lsp-postcondition-strengthening)
6. [Comparative Analysis: `post` vs. Legacy Verification Patterns](#6-comparative-analysis-post-vs-legacy-verification-patterns)
   - [`post` vs. Manual Assertions Before Return](#post-vs-manual-assertions-before-return)
   - [`post` vs. RAII Scope Guards](#post-vs-raii-scope-guards)
7. [Hardware & Low-Latency Systems Applications](#7-hardware--low-latency-systems-applications)
   - [A. Hardware Descriptors & Non-Degrading Monotonic Counters](#a-hardware-descriptors--non-degrading-monotonic-counters)
   - [B. Bounded Mathematical Approximation & Normalization](#b-bounded-mathematical-approximation--normalization)
8. [Compilation Traps, Invariants, and Diagnostics](#8-compilation-traps-invariants-and-diagnostics)
9. [Contributors](#9-contributors)

---

## 1. Motivation: Callee Guarantees vs. Manual Return Inspection

Before C++26, verifying that a function produced a valid result and properly updated its state required verbose, intrusive boilerplate inside the function body:

```cpp
// Legacy approach: Fragile return-point checking
int process_packet_legacy(Packet& pkt) {
    size_t initial_bytes = pkt.processed_bytes();
    int result = -1;

    if (pkt.is_corrupt()) {
        result = 0;
        assert(result >= 0); // Must be copied to every single return site!
        assert(pkt.processed_bytes() == initial_bytes);
        return result;
    }

    result = pkt.parse();
    assert(result >= 0);     // Code duplication across all exit paths
    assert(pkt.processed_bytes() > initial_bytes);
    return result;
}
```

This legacy pattern introduces substantial engineering defects:
- **Maintenance Burden Across Multiple Exit Paths**: Every return path (early returns, error codes) requires identical verification code, or developers must rewrite functions with single-exit-point anti-patterns.
- **Inability to Declare Guarantees in Interfaces**: Callers reading the header file cannot see the functional guarantees guaranteed by the API contract.
- **Temporary Variable Pollution**: State snapshotting requires temporary local variables (`initial_bytes`) that clutter local scopes and cannot be eliminated by standard compiler tooling in release profiles without macro clutter.

C++26 `post` clauses elevate functional guarantees to **first-class declarations** on the function signature.

---

## 2. Syntax & Language Placement Rules

### Basic Clause Structure
A `post` condition appears after the parameter list and member qualifiers, typically following any `pre` conditions:

```cpp
// Free function with state postcondition
void clear_cache(Cache& cache)
    post (cache.size() == 0)
    post (cache.memory_used() == 0);

// Member function
class SensorStream {
public:
    void calibrate() noexcept
        post (is_calibrated());

    [[nodiscard]] bool is_calibrated() const noexcept;
};
```

### Return Value Inspection: `post [identifier]`
When a function returns a value (non-`void`), the return value can be inspected by binding it to an identifier enclosed in square brackets `[id]`:

```cpp
#include <cmath>

// Result binding via [res]
[[nodiscard]] double compute_magnitude(double x, double y)
    post [res] (res >= 0.0)
    post [res] (!std::isnan(res))
{
    return std::hypot(x, y);
}
```

The identifier `res` behaves as a `const` reference or value representation of the returned object within the scope of the predicate.

### Chaining Multiple `post` Clauses
Multiple `post` conditions can be attached to a declaration. They evaluate in source order:

```cpp
struct Matrix {
    [[nodiscard]] size_t rows() const noexcept;
    [[nodiscard]] size_t cols() const noexcept;
};

Matrix transpose(const Matrix& m)
    post [res] (res.rows() == m.cols())
    post [res] (res.cols() == m.rows());
```

Splitting conditions into distinct `post` clauses allows violation handlers to pinpoint the exact broken condition.

### Scope & Visibility of Variables in Postconditions
- **Function parameters**: Accessible inside `post` expressions.
- **Return value identifier**: Accessible only inside the `post [id]` clause where it is declared.
- **Object members**: Accessible according to standard access rules matching the declaration context (e.g., `public` functions can only inspect `public` members in contracts to prevent encapsulation leaks).

---

## 3. State Snapshotting: The `old()` Operator

One of the defining innovations of C++26 Contracts is the standardized `old()` expression, used to evaluate state as it existed immediately prior to the execution of the function body.

```text
+-----------------------------------------------------------------------------------------+
|                                  old() State Capture                                    |
+-----------------------------------------------------------------------------------------+
| Function Entry:                                                                         |
|   1. Compiler evaluates expr inside old(expr)                                           |
|   2. Result is copied into compiler-managed temporary storage on entry frame            |
|                                                                                         |
| Function Execution (Body modifies state):                                               |
|   data_.push_back(val);                                                                 |
|                                                                                         |
| Function Exit (postcondition evaluation):                                               |
|   post (size() == old(size()) + 1)                                                      |
|                   └──── Compares current size() against saved entry snapshot           |
+-----------------------------------------------------------------------------------------+
```

### Semantics of `old(expr)`
When an expression appears inside `old(expr)` within a `post` condition:
1. The compiler evaluates `expr` upon function entry (after preconditions have been verified).
2. The evaluated value is stored in an implementation-allocated temporary.
3. In the postcondition evaluation phase, `old(expr)` resolves to this preserved snapshot.

```cpp
class BankAccount {
    double balance_ = 0.0;
public:
    void deposit(double amount)
        pre (amount > 0.0)
        post (balance_ == old(balance_) + amount)
    {
        balance_ += amount;
    }
};
```

### Copy Costs and Storage Overhead
- `old(expr)` requires that the type returned by `expr` is **copy-constructible**.
- In **ignore mode**, the compiler completely omits code generation for both the entry evaluation of `old()` and the postcondition predicate.
- In **enforce / observe modes**, capture expressions should be chosen carefully: capturing an entire container `old(vec)` creates an $O(N)$ deep copy, whereas capturing a scalar `old(vec.size())` is $O(1)$.

```cpp
// EFFICIENT: Captures size_t scalar (O(1) copy)
void append_token(std::vector<std::string>& tokens, std::string tok)
    post (tokens.size() == old(tokens.size()) + 1);

// COSTLY IN CHECKED BUILDS: Captures deep copy of entire vector
// void append_token(std::vector<std::string>& tokens, std::string tok)
//     post (tokens == old(tokens)); // High allocation and copy overhead!
```

### Reference Invalidation and Pointer Aliasing Hazards
`old(expr)` snapshots the value of the expression itself, not pointer targets or indirect state unless explicitly dereferenced:

```cpp
void reset_ptr(int* ptr)
    post (*ptr == 0)
    post (ptr == old(ptr)); // Captures pointer value (address), not the integer value
```

---

## 4. Evaluation Timing & Execution Semantics

```text
+-----------------------------------------------------------------------------------------+
|                             Postcondition Execution Cycle                               |
+-----------------------------------------------------------------------------------------+
| Callee reaches return statement: return value_expr;                                     |
|   │                                                                                     |
|   ├── 1. Materialize return value (and bind to [result] if present)                     |
|   │                                                                                     |
|   ├── 2. Evaluate 'post' clauses (Sequentially top-to-bottom)                           |
|   │      ├── Read current state, parameter values, and old() snapshots                  |
|   │      ├── If predicate evaluates to true  ──> proceed to next clause                 |
|   │      └── If predicate evaluates to false ──> invoke contract violation handler      |
|   │                                                                                     |
|   ├── 3. Execute destructors of local variables in callee body                         |
|   │                                                                                     |
|   └── 4. Transfer control and return value to Caller frame                              |
+-----------------------------------------------------------------------------------------+
```

### Normal Return vs. Exceptional Exit
- **Normal return**: Postconditions are evaluated whenever the function returns control via `return` or by reaching the end of a `void` function.
- **Exceptional exit**: If a function exits by throwing an exception, postconditions are **not evaluated**. Postconditions define the contract of successful completion; failure modes under exceptions are governed by exception safety guarantees (basic, strong, or no-throw), not standard postcondition predicates.

### Order of Destruction and Evaluation Frames
Postconditions are evaluated **before** the function's local variables are destroyed, ensuring that postcondition predicates can still inspect local references or invariants before teardown occurs.

---

## 5. Inheritance, Polymorphism, and LSP (Postcondition Strengthening)

In polymorphic class hierarchies, postconditions follow the **Liskov Substitution Principle (LSP)** in the inverse direction of preconditions:
- Preconditions may only be **weakened** in derived classes.
- Postconditions may only be **strengthened** (conjoined) in derived classes:

$$\text{Effective Postcondition} = \text{Postcondition}_{\text{Base}} \land \text{Postcondition}_{\text{Derived}}$$

```cpp
class ResourcePool {
public:
    virtual ~ResourcePool() = default;

    virtual int allocate()
        post [id] (id >= 0); // Base guarantees non-negative ID
};

class ClusteredResourcePool : public ResourcePool {
public:
    // Derived strengthens the contract: must be non-negative AND even
    // Effective postcondition: (id >= 0) && (id % 2 == 0)
    int allocate() override
        post [id] (id % 2 == 0);
};
```

A caller relying on the base interface expects `id >= 0`. The derived class satisfies `id >= 0` and offers an even tighter guarantee, preserving behavioral subtyping.

---

## 6. Comparative Analysis: `post` vs. Legacy Verification Patterns

```text
+-----------------------------------------------------------------------------------------+
|                               Post-Execution Verification Patterns                      |
+-----------------------------------------------------------------------------------------+
| Dimension             | Manual assert()     | Scope Guards / RAII | C++26 'post'        |
+-----------------------+---------------------+---------------------+---------------------+
| Interface Visibility  | Hidden in .cpp      | Hidden in .cpp      | Public in Header    |
| Return Value Binding  | Manual temp var     | Lambda capture ref  | Native [identifier] |
| Pre-State Comparison  | Manual temp var     | Manual copy capture | Native old(expr)    |
| Multi-Exit Coverage   | Prone to omission   | Automatic at scope  | Automatic on return |
| Exceptional Exit      | Manually avoided    | Handled via flags   | Automatically bypassed |
| Build Mode Zero-Cost  | Requires #ifdef     | Complex optimizer   | Clean AST elimination |
+-----------------------------------------------------------------------------------------+
```

### `post` vs. Manual Assertions Before Return
Using `assert()` right before `return` requires saving return values to temporary variables and duplicating the assertion at every early `return` branch. If a developer adds an early `return` branch and forgets the assertion, validation is bypassed. `post` is applied automatically by the compiler to all normal returns.

### `post` vs. RAII Scope Guards
Scope guard idioms (such as `BOOST_SCOPE_EXIT` or custom RAII cleanup structures) can check conditions upon destruction, but they cannot declaratively bind return values before destruction begins, and their complex lambda wrappers inhibit compiler optimization passes.

---

## 7. Hardware & Low-Latency Systems Applications

### A. Hardware Descriptors & Non-Degrading Monotonic Counters
In firmware, real-time signal processing, and device drivers, functions that update DMA rings or hardware indices must guarantee monotonic forward progression:

```cpp
#include <cstdint>

struct DmaRingBuffer {
    volatile uint32_t head_index;
    volatile uint32_t tail_index;
    static constexpr uint32_t RingMask = 0x0FFF; // 4096 entries

    uint32_t advance_producer(uint32_t count)
        pre (count > 0 && count <= 64)
        post [new_head] (new_head == (old(head_index) + count) & RingMask)
    {
        uint32_t next = (head_index + count) & RingMask;
        head_index = next;
        return next;
    }
};
```

---

### B. Bounded Mathematical Approximation & Normalization
Digital signal processing algorithms (e.g., IIR filters, fast inverse square root, unit vector normalization) require output ranges bounded within strict numeric limits:

```cpp
#include <cmath>

struct Vector3D {
    float x, y, z;

    Vector3D normalize() const
        pre (x != 0.0f || y != 0.0f || z != 0.0f)
        post [res] (std::abs(res.length() - 1.0f) < 1e-4f)
    {
        float inv_len = 1.0f / std::sqrt(x * x + y * y + z * z);
        return { x * inv_len, y * inv_len, z * inv_len };
    }

    [[nodiscard]] float length() const noexcept {
        return std::sqrt(x * x + y * y + z * z);
    }
};
```

---

## 8. Compilation Traps, Invariants, and Diagnostics

### 1. Modifying State in Postcondition Predicates
Like preconditions, postconditions must be **side-effect free**. Mutating visible program state inside a `post` expression introduces critical behavioral divergence between build configurations:

```cpp
// DANGEROUS ANTI-PATTERN: Side effects inside postcondition
int sanitize(int value)
    post [r] (++global_counter > 0) // BUG: Diverges between enforce and ignore modes!
{
    return std::abs(value);
}
```

### 2. Deep Copies inside `old()`
Be vigilant when applying `old()` to non-trivial types. Passing a large object by reference and evaluating `old(obj)` triggers a full copy of `obj` upon function entry:

```cpp
// HEAVY PERFORMANCE HIT IN CHECKED MODE
void sort_large_buffer(std::vector<Record>& buffer)
    post (buffer.size() == old(buffer).size()) // BAD: Deep-copies the whole vector!
{
    // ...
}

// OPTIMAL PATTERN
void sort_large_buffer_optimized(std::vector<Record>& buffer)
    post (buffer.size() == old(buffer.size())) // GOOD: Copies only a single size_t!
{
    // ...
}
```

### 3. Destruction Invariants in Postconditions
A postcondition cannot inspect member variables of an object if the function itself destructs or moves out of that object into an invalid state:

```cpp
class ResourceHolder {
    int* data_;
public:
    // Move constructor
    ResourceHolder(ResourceHolder&& other) noexcept
        post (data_ != nullptr)
        post (other.data_ == nullptr) // Legal: inspects moved-from parameter state
    {
        data_ = other.data_;
        other.data_ = nullptr;
    }
};
```

---

## 9. Contributors

| GitHub | LinkedIn | Email | Site | Telegram |
|---|---|---|---|---|
| [Ordikhani](https://github.com/Ordikhani) | | [Ordikhani](mailto:ordikhanifateme@gmail.com) | | [Ordikhani](https://t.me/OrdikhaniFateme) |