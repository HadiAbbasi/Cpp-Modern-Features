<div align="center">

[🇺🇸 English](./exception-and-constexpr-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/exception-and-constexpr-improvements.md)

</div>

---

# **Exception and constexpr Library Improvements in C++26**

## **Introduction**

One of the major directions in C++26 is the expansion of `constexpr` capabilities across the language and standard library. The goal of these changes is to allow more operations to execute at compile time without requiring developers to implement custom or more limited alternatives to standard library facilities.

In earlier C++ versions, `constexpr` usage was primarily restricted to operations that satisfied the limitations of constant evaluation. For example, dynamic memory operations, certain standard data structures, and error-handling mechanisms could prevent an expression from being evaluated at compile time.

Several WG21 standardization proposals have reduced these limitations in C++26. The most important areas affected by these changes include:

- The ability to use exceptions during compile-time evaluation.
- Expanded `constexpr` support for standard exception types.
- Improved facilities for inspecting and identifying exceptions.
- Using exceptions as an error-reporting mechanism in Reflection.
- Extending `constexpr` support to atomic operations and atomic references.
- Expanding the number of memory management algorithms and containers available during constant evaluation.
- Extending `constexpr` support to smart pointers and shared ownership.

An important distinction is that making a function `constexpr` does not mean that it will always execute at compile time. It means that, when the necessary conditions are satisfied, the function can be used during constant evaluation.

It is also important to distinguish between language features (Core Language) and standard library features (Standard Library). For example, allowing exceptions to be thrown during constant evaluation requires language changes, whereas making `std::vector` or `std::atomic` `constexpr` requires changes to the standard library.

## **Understanding Constant Evaluation and the Role of constexpr**

### **Compile-Time Execution vs. Runtime Execution**

To understand the changes introduced in C++26, we first need to understand Constant Evaluation.

In C++, expressions that must be evaluated at compile time under specific conditions are known as Constant Expressions. For example, a `constexpr` variable must be initialized with a value that can be evaluated at compile time.

```cpp
constexpr int square(int value) {
    return value * value;
}

constexpr int result = square(5);
```

In this example, the compiler can calculate the value of `result` during compilation.

However, in earlier C++ versions, even when a function was declared with `constexpr`, not every language feature and standard library facility was available during constant evaluation.

For example, C++20 introduced capabilities such as Dynamic Memory Allocation and the use of `std::vector` during constant evaluation, but exception handling remained an important limitation.

### **constexpr vs. consteval**

In this context, two important concepts must be distinguished:

- `constexpr`: A function can be called at compile time or runtime. Compile-time execution depends on the invocation context and whether the expression satisfies the requirements of a Constant Expression.
- `consteval`: A function must be evaluated at compile time when invoked through an Immediate Invocation. If this requirement is not satisfied, the program is ill-formed.

```cpp
constexpr int add(int a, int b) {
    return a + b;
}

consteval int multiply(int a, int b) {
    return a * b;
}

int main() {
    constexpr int a = add(10, 20);

    int x = 10;
    int b = add(x, 20); // Valid: Runtime evaluation

    constexpr int c = multiply(10, 20);

    // Invalid: Runtime value cannot be used here.
    // int d = multiply(x, 20);
}
```

This distinction becomes particularly important when working with exception handling because we can write functions that execute at compile time and throw exceptions when an error occurs.

## **New Exception Handling Capabilities in C++26**

### **Exception Handling Limitations Before C++26**

Before C++26, one of the major limitations of Constant Evaluation was that `throw` and `try/catch` could not be used in a constant-evaluated execution path.

For example, consider a function that performs division:

```cpp
#include <stdexcept>
#include <optional>

constexpr int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Division by zero");
    }

    return numerator / denominator;
}
```

At runtime, this function has well-defined behavior:

- If the denominator is not zero, the division result is returned.
- If the denominator is zero, an exception of type `std::invalid_argument` is thrown.

However, in earlier C++ versions, if the `throw` statement was executed during constant evaluation, the evaluation would fail, even if we intended to handle the exception within the same execution path.

As a result, developers had to use alternative approaches to handle compile-time errors, such as:

- `std::optional`
- `std::expected`
- Sentinel values
- Custom error-reporting mechanisms
- Indirect compilation errors using `static_assert` and Template Instantiation

These approaches are still useful, but they are not always the best choice, particularly when we want to use the same error-handling logic at compile time and runtime.

### **Using throw and try/catch During Constant Evaluation**

The proposal **P3068R6 – Allowing exception throwing in constant-evaluation** introduces one of the fundamental changes in C++26.

It allows exceptions to be thrown and handled during Constant Evaluation.

We can now use our previous function as follows:

```cpp
#include <stdexcept>
#include <optional>

constexpr int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Division by zero");
    }

    return numerator / denominator;
}

constexpr std::optional<int> checked_divide(
    int numerator,
    int denominator
) {
    try {
        return divide(numerator, denominator);
    }
    catch (const std::invalid_argument&) {
        return std::nullopt;
    }
}

constexpr auto result1 = checked_divide(20, 5);
constexpr auto result2 = checked_divide(20, 0);
```

In this example:

- `result1` contains the value `4`.
- `result2` is equal to `std::nullopt`.

The important point is that the exception is thrown during compile-time evaluation and handled within the same Constant Evaluation.

In other words, the compiler can follow the program's execution path, throw the exception, locate the appropriate Handler, and continue executing the function.

### **Handled vs. Unhandled Exceptions**

An important aspect of P3068R6 is that allowing exceptions to be thrown does not mean that an unhandled exception can escape Constant Evaluation.

Consider the following example:

```cpp
constexpr int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Division by zero");
    }

    return numerator / denominator;
}

constexpr int result = divide(10, 0);
```

This program is still invalid.

The reason is that the thrown exception has no suitable Handler to handle it.

Therefore, the compiler must report a Constant Expression failure.

However, if the exception is caught within the same Constant Evaluation, evaluation can continue successfully.

```cpp
constexpr int safe_divide(int numerator, int denominator) {
    try {
        return divide(numerator, denominator);
    }
    catch (...) {
        return -1;
    }
}

constexpr int result = safe_divide(10, 0);
```

Here, the value of `result` is `-1`.

This capability is particularly important when designing APIs that should work at both compile time and runtime.

### **An Important Limitation: Exceptions Do Not Replace All Constant Evaluation Errors**

We should not assume that introducing exception handling makes every compile-time error recoverable.

P3068R6 only enables the use of explicitly thrown exceptions.

For example:

```cpp
constexpr int read_value(const int* ptr) {
    try {
        return *ptr;
    }
    catch (...) {
        return 0;
    }
}

constexpr int result = read_value(nullptr);
```

This program is still invalid.

Dereferencing a Null Pointer results in Undefined Behavior, and this is not an exception.

Consequently, `catch (...)` cannot convert every Constant Evaluation error into a manageable exception.

This distinction is important from a design perspective:

- `throw`: Explicitly creates an exception that can be handled.
- Undefined Behavior: Creates an invalid language-level situation that cannot be recovered from through exception handling.
- Constant Evaluation Failure: Can occur for other reasons, such as violating language restrictions or performing an operation that is not permitted.

Therefore, compile-time exception handling should not be confused with a general-purpose mechanism for recovering from every compilation error.

## **constexpr Support for Standard Exception Types**

### **The Problem with Exception Types During Constant Evaluation**

Once throwing and handling exceptions became possible during compile-time evaluation, another problem emerged.

Suppose a standard container such as `std::vector` can be used during compile time and throws `std::out_of_range` when an invalid element is accessed.

If the exception type itself is not compatible with Constant Evaluation, using this error-handling mechanism becomes problematic.

To address this issue, the proposal **P3378R2 – constexpr exception types** was introduced.

Its goal is to make standard exception types compatible with Constant Evaluation so they can be used by `constexpr` facilities.

### **Exception Types Covered**

These changes cover various standard exception types, including:

| Exception Type              | Purpose                                                         |
| --------------------------- | --------------------------------------------------------------- |
| `std::exception`            | Base class for many standard exceptions                         |
| `std::bad_alloc`            | Memory allocation failure                                       |
| `std::bad_array_new_length` | Invalid array length during memory allocation                   |
| `std::bad_cast`             | Failed reference `dynamic_cast`                                 |
| `std::bad_typeid`           | Invalid situation involving `typeid`                            |
| `std::bad_weak_ptr`         | Attempt to create a Shared Pointer from an invalid Weak Pointer |
| `std::logic_error`          | Logical errors                                                  |
| `std::invalid_argument`     | Invalid argument                                                |
| `std::out_of_range`         | Out-of-range access                                             |
| `std::runtime_error`        | Runtime errors                                                  |
| `std::length_error`         | Exceeding a length limit                                        |

Other standard library exception types used by `constexpr` facilities are also covered by these changes.

### **Examining std::bad_alloc and std::bad_cast**

To better understand these changes, let's examine two important exception types.

**The std::bad_alloc type**

This exception occurs when a memory allocation operation cannot provide the required memory.

```cpp
#include <new>

constexpr const char* get_error_message() {
    std::bad_alloc error;

    return error.what();
}
```

In C++26, operations related to constructing and using this exception can be permitted during Constant Evaluation.

**The std::bad_cast type**

This exception typically occurs when a reference `dynamic_cast` cannot perform the requested conversion.

```cpp
#include <typeinfo>

struct Base {
    virtual ~Base() = default;
};

struct Derived : Base {};

constexpr bool check_exception() {
    std::bad_cast error;

    return error.what() != nullptr;
}
```

This example only demonstrates the compatibility of operations involving the exception type itself. We should not conclude that all RTTI operations or all uses of `dynamic_cast` are now permitted during compile-time evaluation.

### **constexpr Support for the what Member Function**

One important change is making the `what` member function compatible with Constant Evaluation.

```cpp
#include <stdexcept>

constexpr bool check_error_message() {
    std::invalid_argument error("Invalid argument");

    return error.what() != nullptr;
}

static_assert(check_error_message());
```

However, the contents of the string returned by `what` are Implementation-defined for many exception types.

Therefore, we should not depend on the exact error message being identical across different implementations.

It is also important to understand that this capability does not mean every custom exception can be used in Constant Evaluation without restrictions. A custom type must still satisfy the requirements for Constant Evaluation.

## **Inspecting Exceptions with std::exception_ptr_cast**

### **The Problem of Identifying Exception Types in std::exception_ptr**

One of the standard library's existing facilities is `std::exception_ptr`, which has been available since C++11.

This type is used to store and transfer exceptions between different parts of a program.

For example, in an asynchronous application, a Task might encounter an error in another Thread, and its exception must be transferred to another part of the application.

```cpp
#include <exception>
#include <stdexcept>

std::exception_ptr error;

void perform_operation() {
    try {
        throw std::runtime_error("Operation failed");
    }
    catch (...) {
        error = std::current_exception();
    }
}
```

In this example, `std::exception_ptr` refers to the thrown exception.

However, there is a problem: `std::exception_ptr` is an Opaque type, so we cannot directly inspect the type of the stored exception.

Before C++26, identifying the exception type required rethrowing it and catching it with an appropriate Handler:

```cpp
#include <exception>
#include <stdexcept>
#include <system_error>

bool should_retry(const std::exception_ptr& error) {
    try {
        std::rethrow_exception(error);
    }
    catch (const std::system_error& e) {
        return e.code() == std::errc::device_or_resource_busy;
    }
    catch (...) {
        return false;
    }
}
```

This approach is perfectly valid, but repeatedly inspecting stored exceptions can introduce unnecessary overhead and complexity.

### **Introducing std::exception_ptr_cast**

The proposal **P2927R3 – Inspecting exception_ptr** introduces a new capability for directly inspecting the exception type stored in a `std::exception_ptr`.

This allows us to check whether the stored exception matches a particular type without using `rethrow_exception` and `try/catch`.

In C++26, the function has the following signature:

```cpp
#include <exception>
#include <optional>

template<class E>
constexpr std::optional<const E&>
exception_ptr_cast(const std::exception_ptr& ptr) noexcept;
```

The important point is that the function returns `std::optional<const E&>`, not a raw Pointer.

Its behavior is as follows:

- If the stored exception matches the requested type, an `optional` containing a Reference to the exception is returned.
- If the exception type does not match, `std::nullopt` is returned.
- If the `std::exception_ptr` is empty, the result is `std::nullopt`.

### **Using std::exception_ptr_cast**

```cpp
#include <exception>
#include <iostream>
#include <stdexcept>
#include <string>

int main() {
    std::exception_ptr error;

    try {
        throw std::runtime_error("Connection failed");
    }
    catch (...) {
        error = std::current_exception();
    }

    if (auto result =
            std::exception_ptr_cast<std::runtime_error>(error)) {
        std::cout << result->what() << '\n';
    }
    else {
        std::cout << "Unexpected exception type\n";
    }
}
```

In this example, the function directly inspects the type of the stored exception.

If the exception is of type `std::runtime_error`, a Reference to that exception is contained in the `optional`.

### **Inspecting Base Classes and Inheritance**

One important capability of `std::exception_ptr_cast` is its support for the Matching rules used by exception Handlers.

Therefore, if an exception of a derived class is thrown, we can also inspect it using its base class type.

```cpp
#include <exception>
#include <stdexcept>
#include <iostream>

struct CustomError : std::runtime_error {
    using std::runtime_error::runtime_error;
};

int main() {
    std::exception_ptr error =
        std::make_exception_ptr(
            CustomError("Custom failure")
        );

    if (auto result =
            std::exception_ptr_cast<CustomError>(error)) {
        std::cout << "CustomError detected\n";
    }

    if (auto result =
            std::exception_ptr_cast<std::runtime_error>(error)) {
        std::cout << result->what() << '\n';
    }
}
```

In this example, both inspections succeed.

The reason is that `CustomError` inherits from `std::runtime_error`.

### **Important Limitations of exception_ptr_cast**

This function has several important limitations:

- The Template parameter must be a valid Object Type for this operation.
- Pointer types and Pointer-to-member types are not permitted for `E`.
- The function returns a const Reference to the exception, so it is not designed for directly modifying the exception.
- The lifetime of the returned Reference depends on the lifetime of the exception stored in the `exception_ptr`.
- The function does not throw a new exception; it only inspects the type of an existing exception.

Another important point is that P2927R3 originally introduced the exception inspection capability, but using it during Constant Evaluation required an additional proposal.

The proposal **P3748R0 – Inspecting exception_ptr should be constexpr** addressed this issue by adding `constexpr` support to this functionality.

As a result, `std::exception_ptr_cast` is also available during Constant Evaluation in the C++26 feature set.

## **constexpr Exception Handling Limitations**

### **Exception Object Lifetime Restrictions**

One of the most important limitations of P3068R6 concerns the lifetime of Exception Objects.

During Constant Evaluation, an Exception Object must be destroyed before the relevant evaluation ends.

In simple terms, an Exception Object created during compile-time evaluation cannot be retained in a way that makes it accessible at runtime after Constant Evaluation has finished.

This restriction is similar to the limitations of Dynamic Memory Allocation during Constant Evaluation.

In C++20, dynamic memory allocation became possible during compile-time evaluation, but allocated memory must be released before evaluation ends.

The same principle applies to Exception Objects.

For example:

```cpp
#include <exception>
#include <stdexcept>

consteval std::exception_ptr create_error() {
    try {
        throw std::runtime_error("Failure");
    }
    catch (...) {
        return std::current_exception();
    }
}

// Invalid: Exception state cannot escape constant evaluation.
constexpr auto error = create_error();
```

This example demonstrates that catching an exception and converting it into a `std::exception_ptr` does not mean that its state can be transferred into a permanent Constant Expression.

Therefore, exception handling must take place within the scope of the same Constant Evaluation.

### **Differences Between current_exception and make_exception_ptr**

In this context, we must understand the difference between two functions:

- `std::current_exception`: Retrieves the currently handled exception as a `std::exception_ptr`.
- `std::make_exception_ptr`: Creates an Exception Object from the supplied argument and returns a `std::exception_ptr` referring to it.

In C++26, `std::make_exception_ptr` supports Constant Evaluation.

However, the situation with `std::current_exception` is more complicated.

The proposal P3842R2, titled **A conservative fix for constexpr uncaught_exceptions() and current_exception()**, introduced an important change in this area.

Due to compatibility problems and unintended consequences of earlier changes, this proposal removed `constexpr` from `std::current_exception` and `std::uncaught_exceptions`.

Therefore, we should not assume that every function related to `exception_ptr` supports Constant Evaluation in C++26.

For implementation purposes, it is useful to keep the following distinctions in mind:

| Capability                                                | C++26 Status    |
| --------------------------------------------------------- | --------------- |
| Throwing exceptions with `throw`                          | Supported       |
| Handling exceptions with `try/catch`                      | Supported       |
| `std::make_exception_ptr`                                 | `constexpr`     |
| `std::exception_ptr_cast`                                 | `constexpr`     |
| `std::current_exception`                                  | Non-`constexpr` |
| `std::uncaught_exceptions`                                | Non-`constexpr` |
| Retaining an Exception Object outside Constant Evaluation | Not permitted   |

This distinction is particularly important when designing Generic and Compile-Time libraries.

### **Compiler Evaluation Limitations**

Even when all the required operations are permitted by the standard, compilers still impose limits on Constant Evaluation.

For example:

- The maximum number of evaluated operations may be limited.
- Function recursion depth may be limited.
- The amount of memory used during Constant Evaluation may be limited.
- Algorithmic complexity can increase compilation time.

Therefore, allowing exceptions during compile-time evaluation does not mean that extremely expensive algorithms can be executed without considering compiler resources.

When designing Compile-Time Algorithms, we must also consider Complexity, the number of memory allocations, and the number of evaluated operations.

## **Error Handling in Reflection**

### **Why Does Reflection Need Exception Handling?**

One of the most important applications of exceptions during Constant Evaluation is error handling in Reflection.

The Static Reflection capability designed for C++26 allows programs to inspect their structure at compile time.

For example, we can use Reflection during compilation to:

- Extract the members of a Class.
- Inspect member names.
- Identify the data types of members.
- Extract Inheritance information.
- Inspect the structure of a Type.
- Generate new code based on extracted information.

However, a Reflection Query may fail during this process.

For example, suppose we want to extract the name of a member that does not exist.

Or we attempt to perform an operation on a Reflection Object that does not satisfy the required conditions.

In these situations, the Reflection API needs an appropriate mechanism for reporting errors.

### **Different Approaches to Reflection Error Handling**

The proposal **P3560R2 – Error Handling in Reflection** examines different approaches to handling Reflection errors.

Four main approaches are considered:

- Returning an invalid Reflection value, similar to the behavior of `NaN` in Floating-Point calculations.
- Using `std::expected` to return either a result or an error.
- Directly failing Constant Evaluation.
- Throwing a dedicated exception to report the error.

Each approach has its own advantages and disadvantages.

For example, using `std::expected` requires developers to check the result after each Query.

On the other hand, directly failing Constant Evaluation does not provide an opportunity to recover from the error.

Ultimately, using exceptions as the error-reporting mechanism was considered a suitable choice for Reflection.

The reason is that exceptions can be used independently of the return type of a function.

For example, one Reflection Function might return `std::meta::info`, another might return `std::vector`, and another might produce a `std::string_view`.

Using exceptions allows all these functions to share a common error-reporting mechanism without changing their return types.

### **Introducing std::meta::exception**

A dedicated type named `std::meta::exception` is introduced for handling Reflection errors.

This type is located in the Reflection namespace:

```cpp
namespace std::meta {

    class exception : public std::exception {
    public:
        consteval exception(
            std::u8string_view what,
            info from,
            std::source_location where =
                std::source_location::current()
        );

        consteval exception(
            std::string_view what,
            info from,
            std::source_location where =
                std::source_location::current()
        );

        constexpr const char* what() const noexcept override;

        consteval std::u8string_view u8what() const noexcept;

        consteval info from() const noexcept;

        consteval std::source_location where() const noexcept;
    };

}
```

This type stores important information about the error that occurred.

| Member     | Purpose                                                     |
| ---------- | ----------------------------------------------------------- |
| `what()`   | Retrieves the error message                                 |
| `u8what()` | Retrieves the error message using UTF-8 encoding            |
| `from()`   | Retrieves the Reflection Object associated with the error   |
| `where()`  | Retrieves the error location through `std::source_location` |

An important detail is that the constructors of this type are `consteval`.

Therefore, constructing this exception takes place within Immediate Evaluation.

Also, `std::meta::exception` is specifically designed for Reflection errors and should not be confused with ordinary runtime exceptions.

### **Reporting Reflection Errors**

Within the Reflection API, functions that cannot perform the requested operation can throw `std::meta::exception`.

For example, imagine a Query that attempts to extract information from a Reflection Object, but the object does not satisfy the required conditions.

In such situations, the Reflection API can report an error containing:

- The reason the Query failed.
- The Reflection Object associated with the error.
- The location in the source code where the operation was requested.

This information is particularly useful when developing Metaprogramming libraries.

Instead of receiving a long and ambiguous compiler error, developers can obtain more precise information about why an operation failed.

### **Recovering from Reflection Errors**

One important advantage of using exceptions in Reflection is that some errors can be recovered from.

For example, suppose a Metaprogramming tool attempts to extract information from several Types.

If the Query for one Type fails, we might want to handle that error and continue processing the remaining Types.

The general structure of such an operation looks like this:

```cpp
try {
    // Perform a reflection query.
    // Process the returned reflection information.
}
catch (const std::meta::exception& error) {
    // Handle the reflection error.
}
```

This example only demonstrates the conceptual structure of Reflection error handling.

Whether recovery is possible depends on the type of Query and its conditions. Not every Reflection operation is necessarily recoverable.

For example, P3560R2 discusses special considerations for certain operations such as `define_aggregate`, because an operation may fail after some of its intended effects have already occurred, without guaranteeing a complete Rollback.

Therefore, using exceptions in Reflection does not guarantee Transactional Behavior for every operation.

## **constexpr Expansion for Atomic Operations**

### **Atomic Limitations During Constant Evaluation**

One of the interesting changes in C++26 concerns `std::atomic` and `std::atomic_ref`.

This capability is introduced by the proposal **P3309R3 – constexpr atomic and atomic_ref**.

In earlier C++ versions, many Atomic operations could not be used during Constant Evaluation.

This limitation forced developers to create two separate implementations when writing an algorithm that needed to work both at runtime and compile time.

For example, an algorithm might use `std::atomic` at runtime but require an ordinary variable and a different implementation in its Compile-Time version.

The goal of P3309R3 is to reduce this difference.

### **Introducing constexpr Support for std::atomic**

In C++26, many `std::atomic` operations have gained `constexpr` support.

For example:

```cpp
#include <atomic>

constexpr int calculate() {
    std::atomic<int> counter{10};

    counter.fetch_add(5);

    return counter.load();
}

static_assert(calculate() == 15);
```

In this example:

- An Atomic Variable is created.
- Its value is increased using `fetch_add`.
- The final value is retrieved using `load`.
- The entire operation is performed during Constant Evaluation.

This capability allows us to design an algorithm without requiring separate implementations for compile time and runtime.

### **constexpr Support for std::atomic_ref**

The `std::atomic_ref` type, introduced in C++20, allows Atomic operations to be performed on an existing Object.

Its main difference from `std::atomic` is that instead of independently storing a value, it performs Atomic operations on the specified Object.

For example:

```cpp
#include <atomic>

constexpr int calculate() {
    int value = 10;

    std::atomic_ref<int> atomic_value(value);

    atomic_value.fetch_add(5);

    return value;
}

static_assert(calculate() == 15);
```

In this example, `std::atomic_ref` is attached to the `value` variable.

Atomic operations are then performed on that same variable.

It is important to note that the general restrictions of `std::atomic_ref` still apply, including the requirements related to the Lifetime and Alignment of the referenced object.

### **Atomic Behavior During Constant Evaluation**

One interesting aspect of P3309R3 is that Constant Evaluation takes place in a single-threaded environment.

Therefore, Atomic operations during compile-time evaluation do not have the same meaning as real concurrent operations at runtime.

For example, Memory Order does not need to establish synchronization between actual Threads during Constant Evaluation.

The `wait` and `notify` operations also have behavior appropriate to single-threaded evaluation:

- A `notify` operation can execute without performing real synchronization work.
- A `wait` operation may cause Constant Evaluation to fail if the expected value does not change.

In other words, indefinite waiting during compile-time evaluation cannot continue as a successful evaluated operation.

### **constexpr Atomic Limitations**

We should not assume that every Atomic capability can be used without restrictions during compile-time evaluation.

For example:

- Overloads involving `volatile` have not gained `constexpr` support through these changes.
- `is_lock_free` remains a non-`constexpr` function.
- Real Thread Synchronization capabilities do not exist during compile-time evaluation.
- Executing multiple real Threads during Constant Evaluation is not possible.

The reason `is_lock_free` is not `constexpr` is that its result can depend on the execution environment and hardware characteristics.

Therefore, we cannot expect the compiler to determine the actual lock-free behavior of an Atomic operation in the runtime environment during compilation.

### **Practical Applications of constexpr Atomic Operations**

This change can be useful when designing data structures and algorithms that use Atomic operations to manage state.

For example:

- Persistent Data Structures
- Data-processing algorithms using Counters
- Structures based on Atomic Pointers
- Generic libraries that need to work during both compile time and runtime

However, executing an algorithm with Atomic operations during Constant Evaluation does not mean that real parallel execution is possible.

## **constexpr Expansion for Memory Management Algorithms**

### **Introducing Specialized Memory Algorithms**

The C++ standard library provides a collection of algorithms for memory management and Object construction in raw memory.

These algorithms are available in the `<memory>` header.

For example:

- `std::uninitialized_copy`
- `std::uninitialized_move`
- `std::uninitialized_fill`
- `std::uninitialized_value_construct`
- `std::uninitialized_default_construct`
- `std::destroy`
- `std::destroy_at`
- `std::destroy_n`

These algorithms are used to construct or destroy Objects in memory that has already been provided for them but does not necessarily contain constructed Objects yet.

The proposal **P3508R0 – Wording for constexpr for specialized memory algorithms** provides the standard wording for expanding `constexpr` support to this category of algorithms.

This proposal builds upon the earlier work in P2283R2.

### **Understanding Raw Memory and Object Lifetime**

To understand the purpose of these algorithms, we need to distinguish between memory allocation and Object construction.

Suppose we have raw memory available to hold five Objects of type `int`.

Simply allocating memory does not mean that the required Objects have been constructed within it.

```cpp
#include <memory>
#include <cstddef>

constexpr int calculate() {
    alignas(int) std::byte storage[sizeof(int) * 3];

    int* ptr = reinterpret_cast<int*>(storage);

    std::uninitialized_value_construct_n(ptr, 3);

    int result = ptr[0] + ptr[1] + ptr[2];

    std::destroy_n(ptr, 3);

    return result;
}
```

This example illustrates the intended concept, but it should not independently be considered a guarantee that the entire operation can execute during Constant Evaluation on every C++26 implementation. Pointer Conversion, Lifetime rules, and evaluation restrictions must also be satisfied.

The main point is that Object construction and destruction are two separate stages from memory allocation.

### **Why constexpr Support Matters for These Algorithms**

With the expansion of `constexpr`, algorithms that were previously limited to runtime execution can now also be used during Constant Evaluation.

This capability is important for implementing:

- Custom Containers
- Memory Pools
- Custom Allocators
- Data structures based on Raw Storage
- Compile-Time libraries

Additionally, with the introduction of `constexpr` placement new in C++26, more capabilities for managing Object Lifetime during Constant Evaluation become available.

P3508R0 updates the standard wording for these algorithms to account for these language capabilities.

### **Differences from std::construct_at**

The `std::construct_at` function has been available since C++20 and allows an Object to be constructed at a specified memory location.

```cpp
#include <memory>

constexpr int calculate() {
    alignas(int) unsigned char storage[sizeof(int)];

    int* ptr = reinterpret_cast<int*>(storage);

    std::construct_at(ptr, 42);

    int result = *ptr;

    std::destroy_at(ptr);

    return result;
}
```

This example is also intended to explain the concept. Its validity during Constant Evaluation depends on the validity of the Pointer conversion and other Core Language requirements.

The main difference between these two levels of API is:

- `std::construct_at`: Constructs a single Object at a specific memory location.
- Specialized Memory Algorithms: Perform group operations such as constructing, copying, moving, and destroying multiple Objects.

These capabilities complement each other and are important when designing professional Containers.

## **constexpr Expansion for Containers and Adaptors**

### **Standard Container Limitations Before C++26**

In C++20, `constexpr` support for `std::vector` and `std::string` was expanded.

This was an important change because it enabled Dynamic Memory Allocation during Constant Evaluation.

However, many other Containers still did not support full use during compile-time evaluation.

The proposal **P3372R3 – constexpr containers and adaptors** was introduced to expand this capability to other Containers and Adaptors.

Its main goal is to bring the Compile-Time programming experience closer to runtime programming.

### **Containers Covered**

According to P3372R3, the following Containers and Adaptors are included in the `constexpr` expansion:

| Container / Adaptor       | Previous Version | New Capability    |
| ------------------------- | ---------------- | ----------------- |
| `std::array`              | C++11 / C++14    | Already supported |
| `std::vector`             | C++20            | Already supported |
| `std::string`             | C++20            | Already supported |
| `std::deque`              | No full support  | C++26             |
| `std::list`               | No full support  | C++26             |
| `std::forward_list`       | No full support  | C++26             |
| `std::map`                | No full support  | C++26             |
| `std::multimap`           | No full support  | C++26             |
| `std::set`                | No full support  | C++26             |
| `std::multiset`           | No full support  | C++26             |
| `std::unordered_map`      | No full support  | C++26             |
| `std::unordered_multimap` | No full support  | C++26             |
| `std::unordered_set`      | No full support  | C++26             |
| `std::unordered_multiset` | No full support  | C++26             |
| `std::stack`              | No full support  | C++26             |
| `std::queue`              | No full support  | C++26             |
| `std::priority_queue`     | No full support  | C++26             |
| `std::flat_map`           | No full support  | C++26             |
| `std::flat_multimap`      | No full support  | C++26             |
| `std::flat_set`           | No full support  | C++26             |
| `std::flat_multiset`      | No full support  | C++26             |

Note that the goal of these changes does not include `std::hive`, which is outside the scope of P3372R3.

### **Using std::map During Compile Time**

One interesting application of this change is using Associative Containers during Constant Evaluation.

```cpp
#include <map>
#include <string_view>

constexpr int calculate() {
    std::map<std::string_view, int> scores;

    scores["Alice"] = 90;
    scores["Bob"] = 85;
    scores["Charlie"] = 95;

    return scores["Alice"] +
           scores["Bob"] +
           scores["Charlie"];
}

static_assert(calculate() == 270);
```

In this example, a `std::map` is created and its values are initialized during compile time.

The Insert and Lookup operations are also performed during Constant Evaluation.

### **Using std::unordered_map**

`std::unordered_map` can also be used during Constant Evaluation.

However, there is an important limitation.

Under P3372R3, `std::hash` has not been made universally `constexpr`.

The reason is related to the standard's requirements for Hash Functions.

For example, implementations may use Hash Salting to protect against Hash Collision attacks.

This behavior is not straightforwardly compatible with computing a fixed Hash value during compile time.

As a result, using Unordered Containers during Constant Evaluation generally requires providing a suitable `constexpr` Hash Function.

```cpp
#include <unordered_map>
#include <string_view>

struct StringHash {
    constexpr std::size_t operator()(
        std::string_view value
    ) const noexcept {
        std::size_t hash = 14695981039346656037ull;

        for (char ch : value) {
            hash ^= static_cast<unsigned char>(ch);
            hash *= 1099511628211ull;
        }

        return hash;
    }
};

constexpr int calculate() {
    std::unordered_map<
        std::string_view,
        int,
        StringHash
    > values;

    values["A"] = 10;
    values["B"] = 20;

    return values["A"] + values["B"];
}

static_assert(calculate() == 30);
```

In this example, the Hash Function is implemented as `constexpr`.

This algorithm belongs to the FNV-1a family and is provided only to demonstrate how a custom Hash Function can be used during compile-time evaluation.

### **Important Limitation: Dynamic Allocation and Non-transient Allocation**

One important point about making Containers `constexpr` is that this change does not mean dynamically allocated memory can be retained indefinitely within a Constant Expression.

For example:

```cpp
#include <vector>

constexpr int calculate() {
    std::vector<int> values;

    values.push_back(10);
    values.push_back(20);
    values.push_back(30);

    return values[0] + values[1] + values[2];
}

static_assert(calculate() == 60);
```

This example is valid because the memory allocated by `std::vector` is released before Constant Evaluation ends.

However, constructing a Container that owns dynamic memory and retaining it directly in a `constexpr` Variable still encounters the restrictions of Constant Evaluation.

```cpp
#include <vector>

// Invalid: The dynamic allocation cannot escape evaluation.
constexpr std::vector<int> values{10, 20, 30};
```

Therefore, there is an important distinction between these two situations:

- Temporarily using a Dynamic Container during Constant Evaluation and releasing its memory before evaluation ends.
- Attempting to retain dynamically allocated memory as part of a permanent Constant Expression.

P3372R3 does not change this limitation.

### **Practical Applications of constexpr Containers**

This expansion can have many applications in software development:

- Building complex Lookup Tables during compile time.
- Implementing Compile-Time Parsers.
- Creating Symbol Tables for Metaprogramming tools.
- Processing constant data using Associative Containers.
- Implementing Graph and Search algorithms during compile time.
- Designing Generic data structures that can be used in both runtime and compile-time environments.

An important consideration is that using complex Containers during compile time should take algorithmic Complexity and compiler limitations into account.

## **constexpr Expansion for Shared Ownership**

### **Smart Pointer Limitations Before C++26**

Since C++11, Smart Pointers have been an important part of memory management in C++.

Two important types are:

- `std::unique_ptr`
- `std::shared_ptr`

In C++20, Dynamic Allocation capabilities were expanded during Constant Evaluation.

Then, in C++23, many of the capabilities of `std::unique_ptr` also became `constexpr`.

However, `std::shared_ptr` still had limitations.

This made using Shared Ownership in data structures that needed to work both at runtime and during Constant Evaluation more difficult.

The proposal **P3037R6 – constexpr std::shared_ptr and friends** was introduced to address this limitation.

### **Introducing constexpr Support for std::shared_ptr**

In C++26, more capabilities of `std::shared_ptr` and its related components can be used during Constant Evaluation.

For example:

```cpp
#include <memory>

constexpr int calculate() {
    auto value = std::make_shared<int>(42);

    return *value;
}

static_assert(calculate() == 42);
```

In this example:

- A `std::shared_ptr` is created.
- Memory is allocated to hold the Object.
- The Object's value is read.
- When the function ends, the Shared Pointer is destroyed.
- The Reference Count reaches zero, and the memory is released.

Therefore, this operation can be performed during Constant Evaluation.

### **Examining Shared Ownership at Compile Time**

The importance of this capability is not limited to creating a single `shared_ptr`.

For example, in complex data structures, multiple Objects may share ownership of the same Resource.

```cpp
#include <memory>

struct Data {
    int value;
};

constexpr int calculate() {
    auto first = std::make_shared<Data>();
    first->value = 100;

    auto second = first;

    second->value += 50;

    return first->value;
}

static_assert(calculate() == 150);
```

In this example, two `shared_ptr` instances point to the same Object.

A modification through `second` is also visible through `first` because both Pointers share ownership of the same Object.

This example demonstrates how Shared Ownership can also be useful when designing Compile-Time data structures.

### **constexpr Support for std::weak_ptr**

The `std::weak_ptr` type is used to maintain a non-owning Reference to an Object managed by `std::shared_ptr`.

In C++26, the capabilities related to `std::weak_ptr` have also been expanded.

For example:

```cpp
#include <memory>

struct Data {
    int value;
};

constexpr int calculate() {
    auto owner = std::make_shared<Data>();
    owner->value = 42;

    std::weak_ptr<Data> observer = owner;

    auto locked = observer.lock();

    return locked ? locked->value : 0;
}

static_assert(calculate() == 42);
```

In this example:

- `owner` owns the Object.
- `observer` only maintains a non-owning Reference.
- `lock` can be used to obtain a new Shared Pointer.
- If ownership is still valid, the Object can be accessed.

### **Relationship Between constexpr shared_ptr and Atomic Shared Ownership**

P3037R6 also considers the related Atomic specializations.

This is closely related to the proposal P3309R3.

As a result, expanding `constexpr` support for Atomic operations and Smart Pointers together enables the design of more advanced data structures.

However, we must distinguish between the capabilities of `std::atomic<std::shared_ptr<T>>` and `std::atomic<std::weak_ptr<T>>` and the general capabilities of `std::atomic`.

### **Shared Ownership Limitations During Constant Evaluation**

Despite this expanded support, several points remain important:

- Allocated memory must be released before Constant Evaluation ends.
- Remaining References must not point to Objects whose Lifetime has ended.
- Custom Deleters must satisfy the requirements of Constant Evaluation.
- Permanent Shared Ownership within a Constant Expression is still subject to Dynamic Allocation restrictions.
- Using `shared_ptr` during Constant Evaluation does not enable real Thread Synchronization.

Therefore, `constexpr std::shared_ptr` is a tool for simplifying memory management at compile time, not a way to eliminate the fundamental limitations of Constant Evaluation.

## **Overview of Standardization Proposals**

The changes discussed in this article are not the result of a single proposal. Several WG21 proposals work together to complete these capabilities.

The following table shows the relationship between each proposal and its corresponding feature.

| Proposal | Subject                                            | Role in C++26                                                      |
| -------- | -------------------------------------------------- | ------------------------------------------------------------------ |
| P3068R6  | Exception Throwing in Constant Evaluation          | Allows exceptions to be thrown and handled during compile time     |
| P3378R2  | constexpr Exception Types                          | Makes standard exception types compatible with Constant Evaluation |
| P2927R3  | Inspecting exception_ptr                           | Enables inspection of stored exception types                       |
| P3560R2  | Error Handling in Reflection                       | Uses exceptions to report Reflection errors                        |
| P3309R3  | constexpr atomic and atomic_ref                    | Extends Constant Evaluation to Atomic operations                   |
| P3508R0  | constexpr Specialized Memory Algorithms            | Expands memory management capabilities during compile time         |
| P3372R3  | constexpr Containers and Adaptors                  | Expands Constant Evaluation support for Containers and Adaptors    |
| P3037R6  | constexpr shared_ptr and friends                   | Enables Shared Ownership during Constant Evaluation                |
| P3842R2  | Conservative fix for constexpr exception functions | Corrects limitations involving certain exception-related functions |

An important detail about P3842R2 is that, following the investigation of compatibility issues, this proposal decided to remove `constexpr` from certain functions such as `std::current_exception` and `std::uncaught_exceptions`. Therefore, we should not confuse earlier versions of exception-related proposals with the final state of the standard.

Additionally, P2927R3 introduced the `std::exception_ptr_cast` inspection capability, while P3748R0 made it available during Constant Evaluation.

The following links provide suitable sources for studying the original proposals:

- [P3068R6 – Allowing exception throwing in constant-evaluation](https://wg21.link/P3068R6?utm_source=chatgpt.com)
- [P3378R2 – constexpr exception types](https://wg21.link/P3378R2?utm_source=chatgpt.com)
- [P2927R3 – Inspecting exception_ptr](https://wg21.link/P2927R3?utm_source=chatgpt.com)
- [P3560R2 – Error Handling in Reflection](https://wg21.link/P3560R2?utm_source=chatgpt.com)
- [P3309R3 – constexpr atomic and atomic_ref](https://wg21.link/P3309R3?utm_source=chatgpt.com)
- [P3508R0 – constexpr specialized memory algorithms](https://wg21.link/P3508R0?utm_source=chatgpt.com)
- [P3372R3 – constexpr containers and adaptors](https://wg21.link/P3372R3?utm_source=chatgpt.com)
- [P3037R6 – constexpr std::shared_ptr and friends](https://wg21.link/P3037R6?utm_source=chatgpt.com)
- [P3842R2 – A conservative fix for constexpr exception functions](https://wg21.link/P3842R2?utm_source=chatgpt.com)

## **Important Considerations for Professional Developers**

### **Unifying Runtime and Compile-Time Code**

One of the most important achievements of these changes is reducing the gap between Runtime and Compile-Time programming.

In earlier C++ versions, developers sometimes had to write simpler or different implementations of an algorithm to make it usable during compile time.

Now, more facilities can be used in a shared implementation, including:

- Exception Handling
- Dynamic Containers
- Atomic Operations
- Shared Ownership
- Specialized Memory Algorithms

This helps reduce code duplication and simplifies the design of Generic libraries.

### **constexpr Does Not Guarantee Compile-Time Execution**

One common mistake is assuming that if a function is declared `constexpr`, the compiler must execute it during compilation.

In reality, `constexpr` only makes Constant Evaluation possible.

If a function is called with Runtime arguments, it can also execute at runtime.

Therefore, when designing an API, we must determine whether compile-time execution is mandatory or simply an optional capability.

### **The Importance of Feature-Test Macros**

When writing libraries that must remain compatible with multiple compiler and Standard Library versions, it is preferable to use Feature-Test Macros.

For example:

```cpp
#include <version>

#ifdef __cpp_lib_constexpr_exceptions
    // Constexpr exception support is available.
#endif
```

However, the existence of a Macro alone does not guarantee that every exception-related capability is fully available in a particular implementation.

For specific capabilities, we must also check the Feature-Test Macro associated with that functionality.

It is also important to remember that compiler support for a language feature and Standard Library support for that feature are separate matters.

Therefore, when using C++26 capabilities in practice, we should check the support status of both components.

### **Considering Compilation Costs**

Expanding Constant Evaluation means moving more computations from Runtime to Compile Time.

This can provide significant advantages, but it can also increase compilation time and compiler memory consumption.

For example, using `std::map` or `std::unordered_map` in a complex Compile-Time algorithm may be more expensive than using a simple Array.

Therefore:

- Choose data structures according to the problem.
- Avoid unnecessary Dynamic Allocation.
- Consider algorithmic Complexity.
- Avoid deep Recursion and unnecessary compile-time computations.
- Use Constant Evaluation capabilities for operations that can genuinely benefit from precomputation.

## **Summary**

The Exception and `constexpr` improvements introduced in C++26 represent an important step in the evolution of Compile-Time Programming.

In earlier versions, despite the progress made in C++20 and C++23 regarding Dynamic Allocation, Containers, and Smart Pointers, important limitations remained in error handling and the use of certain standard library facilities.

C++26 addresses many of these limitations.

The most important achievements of this collection of changes include:

- The ability to use `throw` and `try/catch` during Constant Evaluation.
- Making standard exception types compatible with `constexpr`.
- Directly inspecting stored exceptions using `std::exception_ptr_cast`.
- Using exceptions to handle Static Reflection errors.
- Extending `constexpr` support to `std::atomic` and `std::atomic_ref`.
- Expanding the number of memory management algorithms available during compile time.
- Extending `constexpr` support to standard Containers and Adaptors.
- Enabling `std::shared_ptr` and `std::weak_ptr` during Constant Evaluation.

However, limitations involving Lifetime, Dynamic Allocation, the absence of real Thread Synchronization during Constant Evaluation, and compiler resource limits must still be considered when designing software.

Ultimately, the main direction of C++26 is to allow developers to use the same code and standard library facilities, as much as possible, both during compile time and runtime, without requiring a separate implementation for each environment.

*Additional resources for examining feature support:*

- [cppreference – C++26 features](https://en.cppreference.com/w/cpp/26?utm_source=chatgpt.com)
- [cppreference – std::exception_ptr_cast](https://en.cppreference.com/w/cpp/error/exception_ptr_cast?utm_source=chatgpt.com)
- [cppreference – Standard Library constexpr support](https://en.cppreference.com/w/cpp/feature_test?utm_source=chatgpt.com)
- [WG21 – Error Handling in Reflection](https://wg21.link/P3560R2?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>