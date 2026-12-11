<div align="center">

[🇺🇸 English](./contract_assert.md) | [🇮🇷 فارسی](../../fa/cpp26/contract_assert.md)

</div>

----

# `contract_assert` in C++26

Adopted into the **C++26** Working Draft under proposal **P2900R8** ("Contracts for C++") alongside **P2896R0** ("Contract Violation Handlers"), `contract_assert` is a context-sensitive keyword that establishes **first-class, language-level assertion statements** within function bodies.

While `pre` defines caller obligations at interface entry and `post` defines callee guarantees at interface exit, `contract_assert` formalizes **internal algorithmic invariants** during execution. It supersedes the 50-year-old C-preprocessor macro `assert()` from `<cassert>` by integrating directly into the C++ Abstract Syntax Tree (AST), adhering to standardized compiler build semantic modes (`ignore`, `observe`, `enforce`), and routing failures through standard contract violation handling without preprocessor collisions.

```cpp
#include <contract>
#include <vector>
#include <algorithm>

void partition_and_process(std::vector<int>& data, int pivot) {
    auto it = std::partition(data.begin(), data.end(), [pivot](int x) {
        return x < pivot;
    });

    // Invariant: All elements prior to 'it' must be strictly less than 'pivot'
    contract_assert(std::all_of(data.begin(), it, [pivot](int x) {
        return x < pivot;
    }));

    // Algorithmic processing continues under verified invariant state...
}
```

---

## Table of Contents

1. [Architectural Role: Invariants vs. Pre/Post Conditions](#1-architectural-role-invariants-vs-prepost-conditions)
2. [Syntax & Grammar Rules](#2-syntax--grammar-rules)
   - [Basic Statement Anatomy](#basic-statement-anatomy)
   - [Lexical & Macro Immunity](#lexical--macro-immunity)
   - [Scope & Variable Visibility](#scope--variable-visibility)
3. [Evaluation Semantics & Build Semantic Modes](#3-evaluation-semantics--build-semantic-modes)
   - [Enforce (Checked) Mode](#enforce-checked-mode)
   - [Ignore (Zero-Overhead) Mode](#ignore-zero-overhead-mode)
   - [Observe (Telemetry) Mode](#observe-telemetry-mode)
4. [Runtime Violation Mechanics & Diagnostic Telemetry](#4-runtime-violation-mechanics--diagnostic-telemetry)
5. [In-Depth Comparison: `contract_assert` vs. Legacy Verification](#5-in-depth-comparison-contract_assert-vs-legacy-verification)
   - [`contract_assert` vs. C-Style `assert()`](#contract_assert-vs-c-style-assert)
   - [`contract_assert` vs. `static_assert`](#contract_assert-vs-static_assert)
   - [`contract_assert` vs. Compiler Assumptions (`__builtin_assume` / `[[assume]]`)](#contract_assert-vs-compiler-assumptions-__builtin_assume--assume)
6. [Hardware & Low-Latency Systems Applications](#6-hardware--low-latency-systems-applications)
   - [A. SIMD Loop Remainder Vectorization Invariants](#a-simd-loop-remainder-vectorization-invariants)
   - [B. Lock-Free State Machine Consistency](#b-lock-free-state-machine-consistency)
7. [Compilation Traps, Invariants, and Diagnostics](#7-compilation-traps-invariants-and-diagnostics)
8. [Contributors](#8-contributors)

---

## 1. Architectural Role: Invariants vs. Pre/Post Conditions

Design-by-Contract divides program verification into three distinct architectural boundaries:

```text
+-----------------------------------------------------------------------------------------+
|                              Design-by-Contract Triad                                   |
+-----------------------------------------------------------------------------------------+
| 1. Interface Entry:    pre (condition)        --> Caller's Responsibility               |
|                                                                                         |
| 2. Execution Flow:     contract_assert(cond)  --> Internal Implementation Invariant     |
|                                                                                         |
| 3. Interface Exit:     post (condition)       --> Callee's Guaranteed Output            |
+-----------------------------------------------------------------------------------------+
```

Preconditions and postconditions belong strictly to **interface signatures**. In contrast, `contract_assert` resides exclusively within **statement blocks**. It verifies that:
- Intermediate algorithmic transformations did not corrupt state.
- Unreachable branches remain unreached.
- Complex loops preserve inductive invariants across iterations.
- Private class data members remain coherent across internal state mutations.

---

## 2. Syntax & Grammar Rules

### Basic Statement Anatomy
A `contract_assert` statement takes an arbitrary boolean contextual expression surrounded by parentheses, followed by a semicolon. It can appear anywhere a standard C++ statement is permitted:

```cpp
void execute_step(int* buffer, std::size_t count) {
    contract_assert(buffer != nullptr);
    
    for (std::size_t i = 0; i < count; ++i) {
        buffer[i] *= 2;
        contract_assert(buffer[i] % 2 == 0); // Loop invariant check
    }
}
```

### Lexical & Macro Immunity
Unlike the legacy `assert(...)` macro:
- `contract_assert` is not subject to macro text substitution rules.
- Expressions containing unparenthesized commas (such as template arguments) parse cleanly without macro parser confusion:

```cpp
#include <map>
#include <string>

void verify_lookup(const std::map<std::string, int>& registry) {
    // Legacy assert(std::is_same_v<decltype(registry)::mapped_type, int>) fails on commas!
    // contract_assert parses template arguments natively as part of the language:
    contract_assert(std::is_same_v<decltype(registry)::mapped_type, int>);
}
```

### Scope & Variable Visibility
`contract_assert` can inspect:
- Any local variable currently in scope up to that lexical point.
- Function arguments, object members (including `private` and `protected` fields when placed inside member methods), and global state.
- **Limitation**: The `old(...)` state-snapshotting operator is valid **only in `post` conditions** and cannot be used inside `contract_assert`.

```cpp
class WorkerNode {
    int active_tasks_ = 0;
public:
    void step() {
        --active_tasks_;
        // Legal: Can inspect private member variables inside the class body
        contract_assert(active_tasks_ >= 0);
    }
};
```

---

## 3. Evaluation Semantics & Build Semantic Modes

How `contract_assert` behaves is controlled uniformly by implementation build configurations:

```text
+-----------------------------------------------------------------------------------------+
|                              Build Semantic Modes Matrix                                |
+-----------------------------------------------------------------------------------------+
| Mode                | Predicate Evaluated? | On Failure (Predicate == false)            |
+---------------------+----------------------+--------------------------------------------+
| ignore              | No                   | Stripped from binary (Zero CPU/binary cost)|
| enforce             | Yes                  | Invokes contract violation handler; aborts |
| observe             | Yes                  | Invokes handler; resumes execution flow    |
+-----------------------------------------------------------------------------------------+
```

### Enforce (Checked) Mode
- Used for continuous integration, automated test runners, and defensive debugging builds.
- The predicate expression is evaluated at runtime.
- If it evaluates to `false`, the standardized contract violation handler is invoked, followed immediately by program termination (preventing execution on corrupt memory state).

### Ignore (Zero-Overhead) Mode
- Used for high-throughput production releases.
- The compiler emits **no machine instructions** for the `contract_assert` predicate.
- No register pressure, no stack frame allocation, no branch predictor consumption, and no cache pollution.

### Observe (Telemetry) Mode
- Ideal for staged rollouts, staging clusters, and live production profiling.
- Evaluates predicates and triggers the contract violation handler on failure, but control returns to the subsequent instruction instead of aborting the process.

---

## 4. Runtime Violation Mechanics & Diagnostic Telemetry

When an assertion predicate evaluates to `false` in `enforce` or `observe` mode, the runtime constructs a `std::contracts::contract_violation` payload and dispatches it to the application's registered violation handler:

```cpp
#include <contract>
#include <iostream>

// Standard C++26 Violation Handler
void handle_contract_violation(const std::contracts::contract_violation& violation) noexcept {
    std::cerr << "[CRITICAL] Contract Violation Detected!\n"
              << "  File:     " << violation.location().file_name() << '\n'
              << "  Line:     " << violation.location().line() << '\n'
              << "  Function: " << violation.location().function_name() << '\n'
              << "  Comment:  " << violation.comment() << '\n';

    if (violation.kind() == std::contracts::contract_kind::assert) {
        std::cerr << "  Type:     contract_assert failure\n";
    }
}
```

The `comment()` member function yields a string literal representing the exact unparsed text of the failing condition (e.g., `"data[i] >= 0"`).

---

## 5. In-Depth Comparison: `contract_assert` vs. Legacy Verification

```text
+-----------------------------------------------------------------------------------------+
|                               Assertion Paradigms in C++                                |
+-----------------------------------------------------------------------------------------+
| Feature              | assert() macro      | static_assert       | contract_assert      |
+----------------------+---------------------+---------------------+----------------------+
| Origin               | C Standard Library  | C++11               | C++26                |
| Nature               | Preprocessor Macro  | Language Keyword    | Language Keyword     |
| AST Integration      | None (Replaced early| First-Class AST node| First-Class AST node |
| Evaluation Phase     | Runtime             | Compile-Time        | Runtime / constexpr  |
| Mode Control         | -DNDEBUG macro hack | Always active       | Compiler build modes |
| Violation Handling   | abort() + stderr    | Compilation Error   | Standardized Handler |
| Comma In Expressions | Broken (macro args) | Safe                | Safe                 |
+----------------------+---------------------+---------------------+----------------------+
```

### `contract_assert` vs. C-Style `assert()`
- `assert()` is tied to the legacy macro `#include <cassert>` and the `-DNDEBUG` flag. Toggling `NDEBUG` often causes build discrepancies and interferes with header-only libraries.
- `contract_assert` is integrated with compiler build systems, sharing identical violation logging, telemetry, and configuration mechanics with `pre` and `post` contract specifications.

### `contract_assert` vs. `static_assert`
- `static_assert` checks **compile-time constants, template invariants, and type traits**. It has no presence in the compiled binary.
- `contract_assert` evaluates **dynamic runtime state**, pointer bounds, hardware registers, and variable values that cannot be known at compile time.

### `contract_assert` vs. Compiler Assumptions (`__builtin_assume` / `[[assume]]`)
- `[[assume(cond)]]` (introduced in C++23) tells the compiler optimizer that a condition is *mathematically guaranteed to be true*, emitting no runtime checks. If the condition is false, **immediate Undefined Behavior (UB)** is invoked.
- `contract_assert(cond)` in `ignore` mode **does not produce undefined behavior** by default. It simply skips evaluation, avoiding the catastrophic optimization hazards where the compiler deletes branches based on buggy code.

---

## 6. Hardware & Low-Latency Systems Applications

### A. SIMD Loop Remainder Vectorization Invariants
In numerical computation and digital signal processing, vectorized loops process chunks of data (e.g., 8 doubles via AVX-512) while scalar loops handle remainders:

```cpp
#include <cstddef>
#include <cstdint>

void process_signal_blocks(float* signal, std::size_t length) {
    constexpr std::size_t VectorWidth = 8;
    std::size_t vec_limit = length - (length % VectorWidth);

    std::size_t i = 0;
    for (; i < vec_limit; i += VectorWidth) {
        // SIMD batch execution...
    }

    // Algorithmic invariant: Remainder iteration must strictly be within [0, VectorWidth - 1]
    contract_assert((length - i) < VectorWidth);

    for (; i < length; ++i) {
        signal[i] = signal[i] * 0.5f; // Remainder processing
    }

    contract_assert(i == length);
}
```

---

### B. Lock-Free State Machine Consistency
In multi-threaded lock-free algorithms, state transitions verified after CAS (Compare-And-Swap) operations guard against memory model reordering bugs:

```cpp
#include <atomic>
#include <cstdint>

enum class NodeState : uint32_t {
    Free,
    Acquired,
    Committed,
    Aborted
};

struct LockFreeSlot {
    std::atomic<NodeState> state{NodeState::Free};

    void commit_transaction() {
        NodeState expected = NodeState::Acquired;
        bool success = state.compare_exchange_strong(
            expected, 
            NodeState::Committed, 
            std::memory_order_acq_rel
        );

        if (success) {
            // Post-CAS Internal Invariant Check
            contract_assert(state.load(std::memory_order_relaxed) == NodeState::Committed);
        }
    }
};
```

---

## 7. Compilation Traps, Invariants, and Diagnostics

### 1. The Side-Effect Trap
Just like `pre` and `post`, an assertion predicate **must never mutate visible program state**. Modifying state inside a predicate causes bugs that only manifest when compiling under different build semantic modes:

```cpp
// CRITICAL BUG: Mutating counter inside predicate
void process(Queue& q) {
    int debug_count = 0;
    
    // In ignore mode, debug_count is NEVER incremented!
    contract_assert(++debug_count == 1); 

    if (debug_count == 0) {
        // This branch will execute in production (ignore mode), causing divergent logic!
    }
}
```

### 2. Disallowed `old()` Usage
The `old()` operator is mathematically meaningless inside arbitrary function bodies because no implicit baseline snapshot is taken outside interface boundaries. Using `old()` inside `contract_assert` is a compile-time syntax error:

```cpp
void step(int& counter) {
    counter += 10;
    // contract_assert(counter == old(counter) + 10); // COMPILE ERROR: old() only allowed in 'post'
}
```

### 3. Exception-Safety Inside Predicates
Predicates inside `contract_assert` should be `noexcept` or non-throwing. If an evaluation throws an unhandled exception, the C++ runtime intercepts it and invokes `std::terminate()`, treating it as a failed contract evaluation.

---

## 8. Contributors

| GitHub | LinkedIn | Email | Site | Telegram |
|---|---|---|---|---|
| [Ordikhani](https://github.com/Ordikhani) | | [Ordikhani](mailto:ordikhanifateme@gmail.com) | | [Ordikhani](https://t.me/OrdikhaniFateme) |