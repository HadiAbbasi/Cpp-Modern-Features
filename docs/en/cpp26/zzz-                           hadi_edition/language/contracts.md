<div align="center">

[🇺🇸 English](./contracts.md) | [🇮🇷 فارسی](../../fa/cpp26/contracts.md)

</div>

---

# Contracts in C++26

Contracts are one of the most important and long-awaited language features in C++26, standardized based on proposal `P2900R14`. The primary goal of this feature is to provide a standard, expressive mechanism verifiable by compilers and at runtime for specifying API requirements and guarantees. Before this standard, C++ developers had to rely on comments, prose documentation, the `assert` macro, or exception-based defensive checks—each of which had serious limitations in optimization, readability, static analysis tooling, and runtime behavior.

The Contracts concept in C++26 allows programmers to explicitly specify what preconditions a function has before execution, what guarantees it provides after execution, and what conditions must hold at a specific point in code. This feature not only improves code clarity and self-documentation, but also enables static analysis tools, compilers, and testing systems to detect and handle contract violations more accurately.

## Types of Contract Assertions

In C++26 under `P2900R14`, three core constructs are defined for expressing contract assertions: preconditions (`pre`), postconditions (`post`), and assertion statements (`contract_assert`). These are part of the core C++ language and appear in function declaration syntax or function bodies.

### Preconditions with `pre`

A precondition (`pre`) is a condition that the caller must satisfy before entering the function. If this condition is violated, the fault lies with the caller, not the function implementation. The `pre` syntax is placed as part of the function declaration specifiers.

```cpp
#include <cstddef>

double safe_divide(double numerator, double denominator)
    pre (denominator != 0.0)
{
    return numerator / denominator;
}

```

Using a precondition in a function declaration makes the requirement part of the function's public interface. As a result, developers who only see the header or use static analysis tools immediately know that passing zero as the denominator is not allowed.

### Postconditions with `post`

A postcondition (`post`) guarantees that after normal completion of the function (not via throwing an exception), the specified condition holds. Responsibility for satisfying the postcondition lies with the function implementation (callee). An important feature of `post` is the ability to name and access the function's return value via an identifier in parentheses before the condition.

```cpp
#include <cmath>

double compute_square_root(double x)
    pre (x >= 0.0)
    post (r: r >= 0.0)
{
    return std::sqrt(x);
}

```

In the example above, the identifier `r` represents the function's return value. If the function returns a negative value for any reason, a postcondition violation occurs. Multiple preconditions and postconditions can also be placed on a function and are evaluated in declaration order.

### The `contract_assert` Statement

The `contract_assert` statement is a modern, standard, language-level replacement for the legacy `assert` macro, placed inside a function body wherever a statement is allowed. It is used to check intermediate conditions, algorithmic assumptions, and internal state during execution.

```cpp
#include <vector>

void process_sorted_data(const std::vector<int>& data)
    pre (!data.empty())
{
    int previous = data[0];
    for (std::size_t i = 1; i < data.size(); ++i) {
        // Verify that the sequence remains non-decreasing
        contract_assert(data[i] >= previous);
        previous = data[i];
    }
}

```

Unlike the `assert` macro—which depends on the `NDEBUG` preprocessor macro and is completely removed when disabled—`contract_assert` follows standard C++ syntax, obeys language scoping and name lookup rules, and integrates with the unified evaluation semantics of Contracts in C++26.

### Predicate Syntax, Evaluation Context, and Restrictions

The expression inside `pre`, `post`, and `contract_assert` is a predicate contextually convertible to `bool`. When evaluating predicates, there are several important technical details and restrictions:

* Parameter access in `pre` and `post`: All function parameters are accessible in preconditions and postconditions. In `post`, to prevent undefined or ambiguous behavior if a function modifies its parameter, access to non-`const` by-value parameters is automatically treated as `const`.
* Parameter modification restrictions: In `post`, you cannot rely on a parameter modified inside the function body without respecting `const` rules; for this reason, `P2900R14` ensures that in postconditions, parameters behave as if they were `const`.
* Evaluation context in `contract_assert`: This statement has access to all local variables in the current scope as well as the function's parameters.
* Absence of side effects: Although C++ cannot syntactically forbid side effects in predicates entirely, contracts should not mutate observable program state, because the compiler may omit evaluation or, in some implementations, evaluate it more than once.
* Restrictions on `pre` and `post` on functions: In C++26, preconditions and postconditions are allowed on normal function declarations, member functions, constructors, destructors, and lambdas, but they must be stated consistently on the first declaration (and any subsequent declaration that repeats them).

## Contract Semantics and Violation Handling

One of the smartest parts of the `P2900R14` design in C++26 is the complete separation between "expressing a contract" and "how it is evaluated at compile time or runtime." In source code, you only write `pre`, `post`, and `contract_assert`, without embedding importance levels such as `audit` or `axiom` (which existed in older C++20 proposals and were removed). Instead, how contracts are handled is determined by evaluation semantics at the build-configuration and compiler level.

### Evaluation Semantics

C++26 defines four standard evaluation semantics for contract assertions:

* `ignore`: The contract assertion is not evaluated at all, and no code is emitted for it in the binary. This mode is intended for environments where maximum execution speed is critical and correctness has been verified through extensive testing.
* `observe`: The assertion is evaluated. If the result is `false`, the contract violation handler is invoked, and after it returns, normal program execution continues. This mode is valuable for gradual rollout and log collection in production.
* `enforce`: The assertion is evaluated. If the result is `false`, the contract violation handler is invoked, and afterward the program is forcibly terminated (via `std::terminate()` or an implementation-defined termination mechanism). This mode is typically used in development, testing, and security-sensitive software.
* `quick_enforce`: The assertion is evaluated, and on violation the program terminates immediately without invoking the violation handler. This mode is designed for systems with strict memory constraints or where the overhead of calling a handler is unacceptable.

### Violation Detection and Handler Customization

When a contract assertion with `observe` or `enforce` semantics evaluates to `false`, or when evaluating the predicate itself throws an exception, a contract violation occurs. In such cases, C++ encapsulates the error details in an object of type `std::contracts::contract_violation` (defined in the `<contracts>` header) and passes it to the contract violation handler.

The `std::contracts::contract_violation` type provides useful information to developers:

* `location()`: Returns a `std::source_location` containing the file name, line number, and function name.
* `comment()`: Returns the string representation of the predicate that was violated.
* `kind()`: Identifies the assertion kind (precondition, postcondition, or `contract_assert`).
* `semantic()`: Identifies the active evaluation semantic (`observe` or `enforce`).
* `detection_mode()`: Indicates whether the violation occurred because the predicate evaluated to `false` or because an exception was thrown during evaluation.

The customization point in C++26 is defined as a replaceable function named `::handle_contract_violation(const std::contracts::contract_violation&)`. The standard library provides a default implementation that prints an error message to standard error, but you can define your own version in a project.

```cpp
#include <contracts>
#include <iostream>

// Custom global contract violation handler
void handle_contract_violation(const std::contracts::contract_violation& violation) {
    std::cerr << "Contract violation detected!\n"
              << "File: " << violation.location().file_name() << "\n"
              << "Line: " << violation.location().line() << "\n"
              << "Expression: " << violation.comment() << "\n";
}

```

### Interaction with Exceptions, Termination, and Side Effects

Understanding how contracts interact with exceptions is critical:

* Exceptions thrown inside the predicate: If a function called inside `pre`, `post`, or `contract_assert` throws an exception, under `observe` and `enforce` semantics this is detected as a contract violation and the exception does not leak out of the evaluation; instead, the handler is invoked with `detection_mode::evaluation_exception`.
* Exceptions thrown inside the function body: If the function body throws an exception and exits abnormally, the postcondition (`post`) is not evaluated, because a postcondition only guarantees normal function return.
* Exceptions thrown from the violation handler: If `handle_contract_violation()` throws an exception under `observe` semantics, behavior is implementation-defined (or the exception is allowed to propagate). Under `enforce` semantics, the program ultimately terminates.
* Interaction with `noexcept`: If a function is `noexcept` and the violation handler throws an exception, just like any other `noexcept` function in C++, `std::terminate()` is called.

## Design and Usage in Real-World Projects

Using contracts effectively requires understanding the difference between programming bugs and runtime errors. Contracts are designed exclusively for catching bugs and violated assumptions, not for validating untrusted user input.

### Expressing API Requirements and Class Invariants

Although `P2900R14` did not introduce a standalone `invariant` syntax at the class level, C++26 developers can easily implement class invariants by defining a `const noexcept` helper member function on the class and calling it in the `pre` and `post` clauses of member functions.

```cpp
class BankAccount {
private:
    double balance_;

    // Helper member function expressing the class invariant
    bool is_valid() const noexcept {
        return balance_ >= 0.0;
    }

public:
    explicit BankAccount(double initial_balance)
        pre (initial_balance >= 0.0)
        post (is_valid())
        : balance_(initial_balance)
    {}

    void withdraw(double amount)
        pre (is_valid())
        pre (amount > 0.0)
        pre (amount <= balance_)
        post (is_valid())
    {
        balance_ -= amount;
    }

    double balance() const noexcept
        pre (is_valid())
    {
        return balance_;
    }
};

```

In this pattern, `is_valid()` describes the valid state of the object. In the constructor, only `post` is present because the object has not yet been formed before construction completes. In member functions, checking `is_valid()` in `pre` and `post` ensures the object remains in a valid state.

### Comparing Contracts with `assert`, Exceptions, and Defensive Checks

Choosing the right error-handling mechanism in modern C++ is essential:

* Contracts (`pre`, `post`, `contract_assert`): Best suited for expressing API assumptions, catching logic bugs during development and testing, and providing machine-readable documentation. They should not be used to validate external inputs (such as files, network traffic, or user input).
* The `assert` macro (`<cassert>`): The older C++ mechanism that only works inside function bodies, lacks `pre` and `post`, is controlled by `NDEBUG`, and has no standard customization point. In new C++26 code, `contract_assert` is preferred over `assert`.
* Exceptions (or `std::expected` in C++23): Appropriate for predictable runtime errors outside the programmer's control (such as out-of-memory conditions, missing files, or invalid user input).
* Defensive checks: Used when a program must recover in a controlled manner even if an unexpected state occurs in production. Using contracts with `observe` semantics can complement defensive checks by reporting the error before defensive code runs.

### Contracts in Templates, Virtual Functions, and Library Interfaces

In generic programming (templates), contracts are instantiated along with the templates. If a predicate depends on specific operations on type `T`, no compile error occurs until the function is instantiated. Combining contracts with C++20 concepts is also powerful: a concept checks compile-time and type constraints, whereas `pre` and `post` check value and runtime constraints.

```cpp
#include <concepts>

template <std::floating_point T>
T clamp_positive(T value, T max_val)
    pre (max_val >= T{0})
    post (r: r >= T{0} && r <= max_val)
{
    if (value < T{0}) return T{0};
    if (value > max_val) return max_val;
    return value;
}

```

For virtual functions, C++26 defines specific rules. In a derived class that overrides a virtual function, contracts from the base class are inherited, and the derived class cannot simply impose stricter preconditions that violate the Liskov Substitution Principle. In fact, `P2900R14` focuses on preserving the integrity of the base interface so that calls through a base pointer or reference do not exhibit unexpected behavior.

### ABI, Optimization, and Build-Configuration Considerations

One of the main concerns in standardizing contracts was their impact on the ABI (Application Binary Interface). In the final C++26 design, contract assertions do not participate in function signatures or name mangling. This means adding or changing a `pre` or `post` in a header does not change the function's symbol name in the linker. However, if a library is compiled with `ignore` semantics and a caller expects `enforce`, preconditions placed on the callee side will not be checked.

From an optimization standpoint, in C++26 a predicate under `ignore` semantics is not assumed to be undefined behavior (UB) for the compiler to eliminate other code (unlike in older proposals). This decision was critical because it prevents subtle security bugs caused by aggressive compiler optimizations when contracts contain errors.

## Practical Concerns, Common Mistakes, and Deployment Strategies

Writing incorrect contracts can harm software reliability more than it helps.

### Dangerous and Incorrect Predicates

The most important mistakes when writing predicates include:

* Introducing side effects in predicates: If a predicate mutates program state, that mutation does not happen under `ignore`, making behavior in Debug and Release builds diverge completely.
* Floating-point comparisons without accounting for tolerances or `NaN`: Writing `pre (x > 0.0)` rejects `NaN`, but postconditions for mathematical computations may still need to check `std::isfinite(r)`.
* Accessing invalid memory or performing high-complexity operations: If a `pre` inside a hot loop sorts an array or performs a full `O(n)` scan, it can severely degrade performance under `enforce`.

```cpp
// Dangerous: Predicate mutates global state or parameter
int global_counter = 0;
void bad_example(int x)
    pre (++global_counter > 0 && x > 0) // Never do this!
{
    // Function body
}

```

### Testing and Deployment Strategies

For successful adoption of contracts in large projects, a multi-stage strategy is typically recommended:

* Local development and CI/CD: Compile all binaries and unit tests with `enforce` semantics so that any contract violation immediately fails the test.
* Staging and canary releases: Use `observe` semantics with a custom `handle_contract_violation()` that sends logs and stack traces to a monitoring system, helping catch overly strict contracts before they affect end users.
* Production: Depending on system criticality, use `enforce` or `quick_enforce` for critical modules, and `ignore` for ultra-high-performance paths.

### Feature-Test Macros and Implementation Support

To check compiler and standard library support for contracts in C++ code, C++26 introduces feature-test macros:

* The language macro `__cpp_contracts`: Its presence and numeric value indicate whether the compiler supports `pre`, `post`, and `contract_assert` according to C++26.
* The `<contracts>` header: Include this header to access `std::contracts::contract_violation` and related types for evaluation semantics and detection modes.

```cpp
#if defined(__cpp_contracts) && __cpp_contracts >= 202502L
    #include <contracts>
    #define HAS_CPP26_CONTRACTS 1
#else
    #define HAS_CPP26_CONTRACTS 0
#endif

```

As contracts are finalized in C++26, support in major compilers (GCC, Clang, and MSVC) becomes available gradually via experimental flags or newer releases supporting `-std=c++26`. Using feature-test macros is the best way to write portable code during the transition to C++26.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>