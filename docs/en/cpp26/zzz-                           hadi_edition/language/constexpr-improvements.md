<div align="center">

[🇺🇸 English](./constexpr-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/constexpr-improvements.md)

</div>

---

# **constexpr Improvements in C++26**

## **Introduction**

`constexpr` is one of the most important features of C++ for moving computations from runtime to compile time. Since its introduction in C++11, it has evolved significantly, with successive standard revisions removing many of its original restrictions.

In C++11, `constexpr` was primarily limited to simple expressions and functions. With the introduction of features such as `constexpr` loops, mutable local variables in `constexpr` functions, `constexpr` lambdas, and dynamic allocation during constant evaluation, increasingly complex compile-time computations became possible.

However, before C++26, several fundamental language capabilities still had restrictions during constant evaluation, including:

- Certain pointer conversions, particularly conversions from `void*` to typed pointers.
- Creating objects in previously allocated storage using placement `new`.
- Throwing and handling exceptions at compile time.
- Using a broader range of mathematical functions and standard library facilities during constant evaluation.
- Executing certain memory-management algorithms and object-lifetime operations at compile time.

C++26 removes several of these restrictions and makes it possible to use programming patterns much closer to ordinary runtime C++ during constant evaluation.

An important distinction is that `constexpr` does not mean that a function must execute at compile time. It indicates that a function or variable can participate in constant evaluation under the appropriate conditions. Whether evaluation actually occurs at compile time still depends on the surrounding context and the requirements of the standard.

This document examines the major `constexpr` improvements in C++26, their interaction with object lifetime, polymorphism, and the standard library, and the practical limitations that remain.

## **Fundamentals of Constant Evaluation**

### **Understanding Constant Expressions**

In C++, an expression is a constant expression when its evaluation satisfies the standard's requirements and its result can be used in the relevant compile-time context.

For example:

```cpp
constexpr int square(int value) {
    return value * value;
}

static_assert(square(5) == 25);
```

In this example, `square(5)` is evaluated at compile time because the function supports constant evaluation and all operations inside it are permitted.

However, declaring a function `constexpr` does not guarantee that every invocation will execute at compile time:

```cpp
constexpr int square(int value) {
    return value * value;
}

int main() {
    int value = 10;
    int result = square(value);
}
```

Here, the function call can execute at runtime because its argument comes from a runtime variable.

### **Constant Evaluation vs. Constant Initialization**

These concepts are closely related but are not interchangeable.

- **Constant Evaluation:** The process of evaluating an expression during compilation.
- **Constant Initialization:** The initialization of a variable using constant initialization as defined by the standard.

For example:

```cpp
constexpr int value = 42;

constinit int global_value = 100;
```

The variable `value` must be initialized using a constant expression and is immutable.

In contrast, `constinit`, introduced in C++20, guarantees that a variable with static or thread storage duration is initialized using static initialization. However, it does not necessarily make the variable `const` or usable in constant expressions.

### **Evolution of constexpr Across C++ Standards**

| Standard | Major Changes                                                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| C++11    | Introduced `constexpr` for variables and functions, with significant restrictions                                                                    |
| C++14    | Added support for local variables, loops, and conditional statements in `constexpr` functions                                                        |
| C++17    | Introduced `constexpr` lambdas and expanded related capabilities                                                                                     |
| C++20    | Added dynamic allocation, `constexpr` containers, `constexpr` destructors, and broader constant evaluation support                                   |
| C++23    | Expanded `constexpr` mathematical functions through P0533R9 and extended library capabilities                                                        |
| C++26    | Added placement `new`, restricted conversions from `void*`, exception handling during constant evaluation, and further standard library improvements |

An important point is that many C++26 improvements build on infrastructure introduced in C++20. Understanding object lifetime and dynamic allocation in C++20 is therefore essential for using the newer capabilities correctly.

## **Language Improvements in C++26**

### **constexpr Casts from void\***

One important limitation of constant evaluation in earlier C++ versions was the inability to convert pointers from `void*` to typed pointers.

In runtime code, converting `void*` to the desired type using `static_cast` is perfectly valid:

```cpp
int value = 42;

void* raw = &value;

int* ptr = static_cast<int*>(raw);
```

Before C++26, however, this conversion was not permitted during constant evaluation. This restriction was particularly problematic for implementing type erasure and generic structures that store type information indirectly.

#### **Introducing P2738R1**

The proposal [P2738R1 – constexpr cast from void\*: towards constexpr type-erasure](https://wg21.org/mailing/2023-02/p2738r1/?utm_source=chatgpt.com) addresses this limitation by allowing certain `void*` conversions during constant evaluation.

The fundamental rule is that the destination pointer must point to an object of the actual corresponding type.

For example:

```cpp
constexpr bool test_void_cast() {
    int value = 42;

    void* raw = &value;

    int* ptr = static_cast<int*>(raw);

    return *ptr == 42;
}

static_assert(test_void_cast());
```

In this example, the conversion from `void*` to `int*` is permitted because the actual object at the referenced location has type `int`.

#### **Limitations on Base Class Conversions**

This capability does not mean that every conversion from `void*` is permitted.

In particular, this exception does not allow conversions to a base class or to a type different from the actual object type.

For example:

```cpp
struct Base {
    int value;
};

struct Derived : Base {
    int extra;
};

constexpr bool test_invalid_cast() {
    Derived object{};

    void* raw = &object;

    Base* ptr = static_cast<Base*>(raw);

    return ptr->value == 0;
}
```

This conversion is not permitted during constant evaluation through the P2738R1 capability because the original pointer refers to an object of type `Derived`, not an independent object of type `Base`.

However, directly converting `Derived*` to `Base*` is permitted during constant evaluation under the applicable conditions:

```cpp
constexpr bool test_base_cast() {
    Derived object{};

    Base* ptr = &object;

    return ptr->value == 0;
}

static_assert(test_base_cast());
```

The reason for this distinction is the difference between the address of a complete object and the address of its base-class subobject. A direct conversion from `void*` to a base class cannot always be equivalent to converting from a derived-class pointer to a base-class pointer.

#### **Practical Applications**

The main applications of this capability include:

- Implementing type erasure at compile time.
- Building generic containers with shared storage.
- Implementing callback and callable wrappers.
- Managing objects whose types are determined through metadata.
- Extending the compile-time capabilities of structures such as `std::shared_ptr`.

An important design consideration is that `void*` should not be used as a way to bypass type safety. The new capability only makes it possible to recover type information that is genuinely compatible with the object being referenced.

### **constexpr Placement new**

One of the most significant C++26 changes is support for placement `new` during constant evaluation.

To understand why this matters, it is necessary to distinguish between storage allocation and object creation in C++.

In C++, allocating memory does not necessarily begin the lifetime of an object. Storage may be available without the intended object having been constructed in that storage.

Before C++26, `std::construct_at` was generally the primary mechanism for constructing objects in existing storage during constant evaluation.

#### **Introducing P2747R2**

The proposal [P2747R2 – constexpr placement new](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2747r2.html?utm_source=chatgpt.com) enables placement `new` during constant evaluation.

In earlier versions, the following code was perfectly valid at runtime:

```cpp
#include <memory>
#include <new>

struct Widget {
    int value;

    constexpr Widget(int v) : value(v) {}
};

void construct_widget(void* storage) {
    ::new (storage) Widget(42);
}
```

However, invoking placement `new` during constant evaluation was restricted.

With the new capability, this pattern can be used in `constexpr` functions:

```cpp
#include <memory>
#include <new>

struct Widget {
    int value;

    constexpr Widget(int v) : value(v) {}
};

constexpr int test_placement_new() {
    alignas(Widget) std::byte storage[sizeof(Widget)];

    Widget* object = ::new (storage) Widget(42);

    int result = object->value;

    std::destroy_at(object);

    return result;
}

static_assert(test_placement_new() == 42);
```

In this example:

- Storage suitable for `Widget` is created first.
- Placement `new` constructs the object in that storage.
- The object's value is read.
- Its lifetime is terminated using `std::destroy_at`.

#### **Placement new vs. std::construct_at**

The `std::construct_at` function, which became `constexpr` in C++20, is suitable for many construction operations. However, it is not a complete replacement for placement `new`.

The main differences include:

| Capability                | `std::construct_at` | Placement `new`                |
| ------------------------- | ------------------- | ------------------------------ |
| Value initialization      | Supported           | Supported                      |
| Direct initialization     | Supported           | Supported                      |
| Default initialization    | Has limitations     | Supported                      |
| List initialization       | Has limitations     | Supported                      |
| Designated initialization | No direct support   | Supported                      |
| Array construction        | Has limitations     | Supported under specific rules |
| Constant evaluation       | Since C++20         | Since C++26                    |

For example, default initialization with placement `new` can be performed as follows:

```cpp
struct Data {
    int value;

    constexpr Data() : value(42) {}
};

constexpr int test_default_initialization() {
    alignas(Data) std::byte storage[sizeof(Data)];

    Data* object = ::new (storage) Data;

    int result = object->value;

    std::destroy_at(object);

    return result;
}

static_assert(test_default_initialization() == 42);
```

Notice that `Data` appears at the end of the new-expression without parentheses or braces. This performs default initialization.

#### **Support for Array Construction**

One important advantage of placement `new` over `std::construct_at` is the ability to construct arrays.

```cpp
#include <memory>
#include <new>

constexpr int test_array_construction() {
    int* storage = std::allocator<int>{}.allocate(3);

    int* values = ::new (storage) int[3]{10, 20, 30};

    int result = values[0] + values[1] + values[2];

    std::destroy_n(values, 3);

    std::allocator<int>{}.deallocate(storage, 3);

    return result;
}

static_assert(test_array_construction() == 60);
```

In this example, storage is allocated using `std::allocator`, and placement `new` constructs an array in that storage.

The number of array elements must be compatible with the available storage and the rules governing new-expressions. Placement `new` does not make it valid to construct an array of arbitrary size in any arbitrary region of storage.

#### **The Role of Placement new in Container Implementations**

Many standard containers, particularly those based on node allocation, need to allocate storage and construct objects within it.

For example, a simple node implementation can look like this:

```cpp
#include <memory>
#include <new>

struct Node {
    int value;
    Node* next;

    constexpr Node(int v, Node* n)
        : value(v), next(n) {}
};

constexpr int test_node() {
    alignas(Node) std::byte storage[sizeof(Node)];

    Node* node = ::new (storage) Node(42, nullptr);

    int result = node->value;

    std::destroy_at(node);

    return result;
}

static_assert(test_node() == 42);
```

This pattern is particularly relevant to implementing:

- `std::list`
- `std::forward_list`
- `std::map`
- `std::set`
- Hash containers
- Memory pools
- Custom allocators

However, placement `new` requires careful handling of alignment, object lifetime, and storage requirements.

### **Exception Handling During Constant Evaluation**

One major limitation of constant evaluation before C++26 was the inability to use `throw`, `try`, and `catch` as actual exception-handling mechanisms at compile time.

This restriction forced developers to use alternative error-handling patterns in `constexpr` functions.

For example:

```cpp
constexpr int divide(int a, int b) {
    if (b == 0) {
        return -1;
    }

    return a / b;
}
```

Here, `-1` is used as an error indicator. This design is not always appropriate because the error value might conflict with a valid result.

#### **Introducing P3068R6**

The proposal [P3068R6 – Allowing exception throwing in constant-evaluation](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p3068r6.html?utm_source=chatgpt.com) enables exceptions to be thrown and handled during constant evaluation.

The following example demonstrates this capability:

```cpp
#include <stdexcept>

constexpr int divide(int a, int b) {
    if (b == 0) {
        throw std::invalid_argument("division by zero");
    }

    return a / b;
}

constexpr int test_division() {
    try {
        return divide(10, 2);
    } catch (const std::invalid_argument&) {
        return 0;
    }
}

static_assert(test_division() == 5);
```

In this example, the successful execution path completes without throwing an exception, and its result can be used as a constant expression.

However, if an exception is actually thrown, it must be handled within the same constant evaluation:

```cpp
#include <stdexcept>

constexpr bool test_exception() {
    try {
        throw std::runtime_error("failure");
    } catch (const std::runtime_error&) {
        return true;
    }

    return false;
}

static_assert(test_exception());
```

This example demonstrates that exception handling is no longer restricted to runtime execution.

#### **Exception Lifetime Restrictions**

Supporting exceptions during constant evaluation does not mean that exceptions can be preserved for use at runtime.

Exception objects and their implicit copies must be destroyed within the same constant evaluation.

For example, the following pattern is not valid:

```cpp
#include <stdexcept>

constexpr int invalid_example() {
    throw std::runtime_error("failure");
}

// This cannot be used as a constant expression.
constexpr int value = invalid_example();
```

The exception escapes the constant evaluation instead of being handled within it.

Similarly, an `std::exception_ptr` resulting from a compile-time exception cannot be stored in a `constexpr` variable for later runtime use.

#### **Exceptions vs. Undefined Behavior**

An important point about P3068R6 is that exception handling does not change the rules governing undefined behavior.

For example:

```cpp
constexpr int read_pointer(const int* ptr) {
    return *ptr;
}

constexpr int test_invalid_operation() {
    try {
        return read_pointer(nullptr);
    } catch (...) {
        return 0;
    }
}
```

This code cannot be made into a valid constant expression by using `catch`.

Dereferencing a null pointer is undefined behavior and does not necessarily throw an exception.

Therefore:

- Exceptions can be thrown and handled.
- Undefined behavior cannot be recovered from using `try/catch`.
- Core constant expression restrictions remain in effect.
- Constant evaluation can still fail when an expression violates the standard's requirements.

#### **Relationship with the Standard Library**

Language-level exception support is not sufficient by itself. The standard library must also make relevant exception-related APIs available during constant evaluation.

In this context, P3068R6 addresses changes involving classes and functions such as:

- `std::exception`
- `std::bad_exception`
- `std::exception_ptr`
- `std::current_exception`
- `std::rethrow_exception`
- `std::make_exception_ptr`
- `std::nested_exception`

These improvements make it possible to use standard error-handling mechanisms in code that can be evaluated at compile time.

### **Expanding constexpr Support in the Standard Library**

One of the main goals of expanding `constexpr` is to allow runtime and compile-time code to share as much of the same implementation as possible.

In earlier versions, many standard library operations were only available at runtime. This often required developers to maintain separate implementations for compile-time and runtime algorithms.

C++26 reduces many of these limitations.

## **Object Construction and Lifetime Management**

### **Storage vs. Object**

In C++, storage and objects are separate concepts.

Storage refers to the memory region in which an object can reside. An object exists only after its lifetime has begun according to the language rules.

For example:

```cpp
#include <cstddef>
#include <new>

struct Item {
    int value;

    constexpr Item(int v) : value(v) {}
};

constexpr int test_storage() {
    alignas(Item) std::byte storage[sizeof(Item)];

    Item* object = ::new (storage) Item(100);

    int result = object->value;

    std::destroy_at(object);

    return result;
}

static_assert(test_storage() == 100);
```

In this example, the `storage` array provides the required memory, but the `Item` object is created only when placement `new` is executed.

This distinction is essential when implementing custom allocators, memory pools, and containers.

### **Object Lifetime Initiation**

Object lifetime rules remain fundamental during constant evaluation.

In C++20, `std::construct_at` made it possible to construct certain objects in existing storage during constant evaluation.

In C++26, placement `new` makes this capability more general.

However, not every form of implicit object creation is permitted during constant evaluation.

For example, implicit creation of objects through operations involving arrays of `unsigned char` and `std::byte` should not be confused with their runtime behavior.

The rules governing implicit object creation during constant evaluation are more restrictive. Starting an object lifetime requires an operation that is explicitly permitted in the relevant context.

### **Destruction and Lifetime Termination**

Starting an object's lifetime is only one part of object management.

In many constant evaluation scenarios, objects that are constructed must be destroyed before evaluation ends.

For example:

```cpp
#include <memory>
#include <new>

struct Resource {
    int value;

    constexpr Resource(int v) : value(v) {}

    constexpr ~Resource() = default;
};

constexpr int calculate() {
    alignas(Resource) std::byte storage[sizeof(Resource)];

    Resource* resource = ::new (storage) Resource(50);

    int result = resource->value;

    std::destroy_at(resource);

    return result;
}

static_assert(calculate() == 50);
```

In this example, the destructor is invoked explicitly.

In real-world code, lifetime management should preferably use RAII whenever possible. This ensures that cleanup is performed correctly in cases of early scope exit or exception handling.

### **Unions and Constant Evaluation**

Unions play an important role in shared storage implementations and variant-like structures.

In C++, union members share storage, and the lifetime of the active member is important at any given time.

During constant evaluation, changing the active member must also follow the language's object-lifetime rules.

For example:

```cpp
#include <new>

union Value {
    int integer;
    double floating;

    constexpr Value() : integer(0) {}

    constexpr ~Value() {}
};

constexpr int test_union() {
    Value value;

    value.integer = 42;

    value.floating = 3.5;

    value.integer = 100;

    return value.integer;
}

static_assert(test_union() == 100);
```

This example uses a union with scalar members, whose lifetime management is relatively straightforward.

For unions containing members with non-trivial constructors or destructors, the active member's construction and destruction require particular attention.

For example, if the active member has a non-trivial destructor, changing the active member directly without following the appropriate lifetime rules can result in invalid behavior.

Placement `new` and the appropriate construction and destruction operations make it possible to implement such structures during constant evaluation.

### **Allocation and Placement Construction**

Dynamic allocation became available during constant evaluation in C++20. However, allocation and construction remain separate operations.

For example:

```cpp
#include <memory>
#include <new>

struct Record {
    int id;

    constexpr Record(int value) : id(value) {}
};

constexpr int test_allocation() {
    std::allocator<Record> allocator;

    Record* storage = allocator.allocate(1);

    Record* object = ::new (storage) Record(42);

    int result = object->id;

    std::destroy_at(object);

    allocator.deallocate(storage, 1);

    return result;
}

static_assert(test_allocation() == 42);
```

In this example:

- `allocate` provides storage.
- Placement `new` creates the object.
- `std::destroy_at` terminates the object's lifetime.
- `deallocate` releases the storage.

This pattern is one of the fundamental building blocks for implementing dynamic containers during constant evaluation.

**Important:** Memory allocated during constant evaluation cannot remain as an allocation transferred from compile time to runtime. Allocations must be released according to the constant evaluation rules.

## **Virtual and Polymorphic Behavior During Constant Evaluation**

### **Support for Virtual Functions**

A common misconception about `constexpr` is that virtual functions cannot be used during compile-time evaluation.

In C++20, the old restriction preventing virtual functions from being declared `constexpr` was removed.

Consequently, a virtual function can be `constexpr` and invoked during constant evaluation.

For example:

```cpp
struct Base {
    constexpr virtual int get_value() const {
        return 10;
    }

    constexpr virtual ~Base() = default;
};

struct Derived : Base {
    constexpr int get_value() const override {
        return 42;
    }
};

constexpr int test_virtual_dispatch() {
    Derived object;

    const Base& base = object;

    return base.get_value();
}

static_assert(test_virtual_dispatch() == 42);
```

In this example, the virtual function is invoked through a reference to the base class, but the object's actual dynamic type is known from the beginning.

The constant evaluator can therefore perform the appropriate dispatch.

### **Dynamic Dispatch Restrictions**

Supporting virtual functions does not mean that every runtime polymorphism scenario is permitted during constant evaluation.

One important limitation concerns an unknown dynamic type.

If a reference or pointer refers to an object whose dynamic type cannot be determined during constant evaluation, certain operations involving virtual dispatch, `dynamic_cast`, and `typeid` cannot be evaluated as constant expressions.

This restriction is related to the concept of `constexpr-unknown` in the standard.

Therefore, when using polymorphism at compile time, it is important to ensure that:

- The dynamic type is known along the evaluation path.
- The lifetimes of all relevant objects are valid.
- The virtual functions being used support constant evaluation.
- No prohibited operations occur in the call path.

### **Virtual Inheritance**

Virtual inheritance and virtual functions are two different C++ features.

Virtual inheritance is used to avoid duplicated shared base-class subobjects in diamond inheritance hierarchies.

It should not be confused with virtual dispatch.

For example:

```cpp
struct Base {
    int value;

    constexpr Base(int v) : value(v) {}
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
};

struct Right : virtual Base {
    constexpr Right() : Base(10) {}
};

struct Final : Left, Right {
    constexpr Final() : Base(42), Left(), Right() {}
};

constexpr int test_virtual_inheritance() {
    Final object;

    return object.value;
}

static_assert(test_virtual_inheritance() == 42);
```

In this example, `Base` is used as a virtual base, and its construction must be performed by the most-derived class.

An important distinction is that `constexpr` support for virtual functions should not be interpreted as general permission for every virtual inheritance scenario during constant evaluation.

Each operation must still comply with constant expression rules and object construction restrictions.

### **Polymorphism and Type Erasure**

One important application of P2738R1 is enabling type erasure during constant evaluation.

Type erasure commonly uses a generic pointer such as `void*` to store objects of different types while preserving type information through another mechanism.

Allowing restricted conversions from `void*` to the actual object type simplifies the implementation of certain callable wrappers and polymorphic containers at compile time.

This can be particularly useful when designing libraries that provide a shared API for compile-time and runtime execution.

## **constexpr Improvements in the Standard Library**

### **cmath and complex Support**

One long-standing limitation of constant evaluation was the inability to use many standard mathematical functions at compile time.

In C++23, proposal P0533R9 made a number of mathematical functions `constexpr`.

However, this expansion had limitations and primarily focused on functions whose evaluation characteristics were relatively straightforward.

#### **Introducing P1383R2**

The proposal [P1383R2 – More constexpr for cmath and complex](https://wg21.org/mailing/2023-07/p1383r2/?utm_source=chatgpt.com) reduces these limitations by making more mathematical functions available during constant evaluation.

This is particularly important for functions used in scientific, geometric, and signal-processing computations.

Important function families include:

- Trigonometric functions such as `std::sin` and `std::cos`.
- Inverse trigonometric functions such as `std::asin` and `std::atan`.
- Hyperbolic functions such as `std::sinh` and `std::cosh`.
- Exponential and logarithmic functions such as `std::exp` and `std::log`.
- Power functions such as `std::pow`.
- Certain rounding and remainder functions.
- Functions related to `std::complex`.

For example:

```cpp
#include <cmath>

constexpr double calculate_geometry() {
    constexpr double pi = 3.14159265358979323846;

    double radius = 5.0;

    return pi * std::pow(radius, 2);
}

static_assert(calculate_geometry() > 78.5);
```

In earlier versions, some mathematical functions could not be used in constant expressions. With the expanded `constexpr` support in C++26, a broader range of these computations becomes possible.

#### **Using std::complex**

The `std::complex` class is used for complex-number calculations.

Expanded `constexpr` support for this class makes it possible to perform certain complex-number computations at compile time.

```cpp
#include <complex>

constexpr double calculate_complex() {
    constexpr std::complex<double> a{3.0, 4.0};
    constexpr std::complex<double> b{1.0, 2.0};

    auto result = a * b;

    return result.real();
}

static_assert(calculate_complex() == -5.0);
```

This capability is useful for:

- Engineering calculations.
- Signal processing.
- Mathematical algorithms.
- Fourier Transform-related computations.
- Generating computational constants at compile time.

An important consideration is that making a mathematical function `constexpr` does not guarantee bitwise-identical results across all compilers and architectures. Floating-point differences, mathematical function implementations, and standard requirements must still be considered.

### **constexpr Support for Containers and Adaptors**

One of the largest standard library expansions in C++26 is the extension of `constexpr` support to containers and adaptors.

In C++20, `std::vector` and `std::string` gained support for constant evaluation.

However, many other containers still had limitations.

#### **Introducing P3372R3**

The proposal [P3372R3 – constexpr containers and adaptors](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3372r3.html?utm_source=chatgpt.com) aims to extend `constexpr` support to a broad range of containers and adaptors.

The proposal covers the following types:

| Type                  | Capability                            |
| --------------------- | ------------------------------------- |
| `std::deque`          | Constant evaluation support           |
| `std::list`           | Constant evaluation support           |
| `std::forward_list`   | Constant evaluation support           |
| `std::map`            | Constant evaluation support           |
| `std::multimap`       | Constant evaluation support           |
| `std::set`            | Constant evaluation support           |
| `std::multiset`       | Constant evaluation support           |
| `std::unordered_map`  | Support with a suitable hash function |
| `std::unordered_set`  | Support with a suitable hash function |
| `std::queue`          | Constant evaluation support           |
| `std::stack`          | Constant evaluation support           |
| `std::priority_queue` | Constant evaluation support           |
| `std::flat_map`       | Constant evaluation support           |
| `std::flat_set`       | Constant evaluation support           |
| `std::flat_multimap`  | Constant evaluation support           |
| `std::flat_multiset`  | Constant evaluation support           |

Some containers, including `std::array`, `std::vector`, `std::span`, and `std::string`, already had `constexpr` capabilities. The main purpose of this proposal is to extend that support to additional types.

Also, `std::hive` is not included in the scope of this proposal.

#### **Example: Using std::map**

```cpp
#include <map>

constexpr int calculate_map() {
    std::map<int, int> values;

    values.emplace(1, 10);
    values.emplace(2, 20);
    values.emplace(3, 30);

    int result = 0;

    for (const auto& [key, value] : values) {
        result += key * value;
    }

    return result;
}

static_assert(calculate_map() == 140);
```

In this example, the following operations take place during constant evaluation:

- Creating the `std::map`.
- Allocating nodes.
- Inserting elements.
- Iterating over elements.
- Calculating the result.
- Releasing memory when the scope ends.

This capability makes associative containers available for compile-time algorithms.

#### **Example: Using std::deque**

```cpp
#include <deque>

constexpr int calculate_deque() {
    std::deque<int> values;

    values.push_back(10);
    values.push_front(20);
    values.push_back(30);

    return values.front() + values.back();
}

static_assert(calculate_deque() == 50);
```

In earlier versions, this pattern was unavailable for certain containers because of standard library limitations.

### **Limitations of std::hash**

An important aspect of P3372R3 is that it does not make `std::hash` universally `constexpr`.

This is related to the standard's hash function contract.

The result of `std::hash` is not necessarily required to remain identical across different program executions or different times. This flexibility allows implementations to use hash salting and helps defend against certain hash-collision attacks.

Constant evaluation, however, requires a result that can be computed within the current evaluation.

Consequently, using certain unordered containers during constant evaluation requires an appropriate hash function that supports compile-time evaluation.

For example:

```cpp
#include <cstddef>
#include <unordered_map>

struct IntHash {
    constexpr std::size_t operator()(int value) const noexcept {
        return static_cast<std::size_t>(value);
    }
};

constexpr int calculate_unordered_map() {
    std::unordered_map<int, int, IntHash> values;

    values.emplace(1, 10);
    values.emplace(2, 20);

    return values.at(1) + values.at(2);
}

static_assert(calculate_unordered_map() == 30);
```

This example uses a custom hash function that supports constant evaluation.

However, actual support also depends on the standard library implementation and compiler.

### **constexpr Memory Algorithms**

Memory-management algorithms are an important part of the standard library because they are used to construct objects in raw storage.

These algorithms are frequently used when implementing containers and custom allocators.

#### **Introducing P3508R0**

The proposal [P3508R0 – Wording for constexpr for specialized memory algorithms](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p3508r0.html?utm_source=chatgpt.com) updates the standard wording related to making specialized memory algorithms `constexpr`.

This proposal continues the work of P2283R2.

Important algorithms in this family include:

- `std::uninitialized_copy`
- `std::uninitialized_copy_n`
- `std::uninitialized_move`
- `std::uninitialized_move_n`
- `std::uninitialized_fill`
- `std::uninitialized_fill_n`
- `std::destroy`
- `std::destroy_n`
- `std::destroy_at`

The goal is to make standard construction and destruction algorithms usable during constant evaluation.

An important aspect of P3508R0 is that, with placement `new` becoming available through P2747R2, implementations no longer need to restrict these algorithms to using `std::construct_at`.

This allows standard library implementations to use the more general capabilities of placement `new` and benefit from guaranteed copy elision.

#### **Example: Using uninitialized_copy**

```cpp
#include <algorithm>
#include <memory>
#include <new>

constexpr int test_uninitialized_copy() {
    int source[] = {10, 20, 30};

    std::allocator<int> allocator;

    int* destination = allocator.allocate(3);

    std::uninitialized_copy(
        source,
        source + 3,
        destination
    );

    int result = destination[0]
               + destination[1]
               + destination[2];

    std::destroy_n(destination, 3);

    allocator.deallocate(destination, 3);

    return result;
}

static_assert(test_uninitialized_copy() == 60);
```

In this example, the elements are constructed in uninitialized allocated storage.

An important distinction is that `std::uninitialized_copy` is different from `std::copy`:

- `std::copy` writes to existing objects.
- `std::uninitialized_copy` creates objects in suitable storage.

This distinction is essential for correct object-lifetime management.

### **constexpr Support for Smart Pointers**

Smart pointers are among the most important tools for managing ownership in C++.

`constexpr` support for smart pointers makes it possible to use standard memory-management models during constant evaluation.

In C++23, `std::unique_ptr` gained important capabilities for use during constant evaluation.

In C++26, these capabilities are extended to `std::shared_ptr`.

#### **Introducing P3037R6**

The proposal [P3037R6 – constexpr std::shared_ptr and friends](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3037r6.pdf?utm_source=chatgpt.com) enables `std::shared_ptr` and related smart pointer facilities to participate in constant evaluation.

The proposal covers:

- `std::shared_ptr` constructors.
- Copy and move operations.
- Reference-count management.
- Custom deleters.
- Operations related to `std::unique_ptr`.
- Certain operations involving `std::weak_ptr`.
- Smart pointer adaptors.
- Related pointer comparison operations.

One reason this capability matters is that it enables a shared implementation of ownership management for runtime and compile-time code.

#### **Example: Using shared_ptr**

```cpp
#include <memory>

constexpr int test_shared_ptr() {
    auto value = std::make_shared<int>(42);

    auto another = value;

    return *another + static_cast<int>(value.use_count());
}

static_assert(test_shared_ptr() == 44);
```

In this example, a `shared_ptr` is created and then copied.

As a result, the reference count becomes two, and the final result is 44.

However, using `std::shared_ptr` during constant evaluation does not mean that all shared-ownership operations simulate runtime multithreaded behavior.

Constant evaluation is single-threaded, and the runtime atomic operations required for smart pointer implementations must account for this difference.

#### **unique_ptr vs. shared_ptr at Compile Time**

| Feature             | `std::unique_ptr` | `std::shared_ptr`             |
| ------------------- | ----------------- | ----------------------------- |
| Ownership model     | Exclusive         | Shared                        |
| Lifetime management | Simpler           | Depends on reference counting |
| Dynamic allocation  | Supported         | Supported                     |
| Custom deleter      | Supported         | Supported                     |
| Constant evaluation | Since C++23       | Extended in C++26             |
| Management overhead | Usually lower     | Usually higher                |

When designing compile-time code, `std::unique_ptr` is generally preferable unless shared ownership is genuinely required.

This choice is usually better in terms of both simplicity and memory-management overhead.

### **constexpr Support for Atomic Facilities**

Another important C++26 development is expanded `constexpr` support for atomic facilities.

The `std::atomic` and `std::atomic_ref` classes are used for atomic operations and synchronization in multithreaded programs.

Before these improvements, many atomic operations could not be used during constant evaluation.

#### **Introducing P3309R3**

The proposal [P3309R3 – constexpr atomic and atomic_ref](https://wg21.org/mailing/2024-12/p3309r3/?utm_source=chatgpt.com) makes a substantial portion of the member functions of `std::atomic` and `std::atomic_ref` available during constant evaluation.

This includes common operations such as:

- `load`
- `store`
- `exchange`
- `compare_exchange_weak`
- `compare_exchange_strong`
- `fetch_add`
- `fetch_sub`
- `fetch_and`
- `fetch_or`
- `fetch_xor`

However, not every atomic operation is necessarily suitable for constant evaluation. Operations that depend on waiting, notification, and actual interaction between threads have their own restrictions.

#### **Example: Using Atomic During Constant Evaluation**

```cpp
#include <atomic>

constexpr int calculate_atomic() {
    std::atomic<int> counter{10};

    counter.fetch_add(5);

    return counter.load();
}

static_assert(calculate_atomic() == 15);
```

In this example, atomic operations are performed during constant evaluation.

An important point is that this capability does not mean actual multithreading takes place during compilation.

Constant evaluation is single-threaded. Therefore, atomic operations in this context are primarily useful for code reuse and API consistency, rather than actual parallel execution.

#### **Applications in Library Design**

This capability is useful when designing libraries that aim to provide a shared implementation for runtime and compile-time execution.

For example, an algorithm might use an atomic counter to process elements and take advantage of multithreading at runtime, while the same logic executes sequentially during constant evaluation.

This can eliminate the need to maintain two separate algorithm implementations.

Another important detail is that P3309R3 does not include `std::atomic<std::shared_ptr<T>>` and `std::atomic<std::weak_ptr<T>>` in its initial scope. This is also addressed separately in the context of P3037R6.

## **Limitations and Boundaries of Constant Evaluation**

Despite the substantial expansion of `constexpr` in C++26, constant evaluation still has limitations.

These restrictions are primarily necessary to preserve predictable program behavior, prevent dependencies on the runtime environment, and make constant evaluation implementable by compilers.

### **Operations Prohibited During Constant Evaluation**

Certain operations still cannot be used in a core constant expression.

Important examples include:

| Operation                                                              | Status       |
| ---------------------------------------------------------------------- | ------------ |
| Dereferencing a null pointer                                           | Prohibited   |
| Executing undefined behavior                                           | Prohibited   |
| Invalid memory access                                                  | Prohibited   |
| Accessing an object outside its lifetime                               | Prohibited   |
| Using certain prohibited static and thread-local variables             | Prohibited   |
| Calling a function that is not evaluable in the relevant context       | Prohibited   |
| Allowing allocations to escape constant evaluation                     | Prohibited   |
| Retaining exception objects for runtime use                            | Prohibited   |
| Using certain runtime-environment-dependent operations                 | Prohibited   |
| Performing actual thread execution and synchronization at compile time | Not possible |

An important point is that making an API `constexpr` does not automatically remove every restriction affecting its internal operations.

For example, if a `constexpr` function calls another function that cannot be evaluated at compile time, using the original function during constant evaluation remains invalid.

### **Dynamic Allocation Restrictions**

Dynamic allocation became available during constant evaluation in C++20.

However, these allocations must be managed within the same constant evaluation.

For example:

```cpp
#include <vector>

constexpr int calculate() {
    std::vector<int> values;

    values.push_back(10);
    values.push_back(20);

    return values[0] + values[1];
}

static_assert(calculate() == 30);
```

This code is valid because the memory required by `std::vector` is allocated during the same evaluation and released when the scope ends.

However, the following example is not valid:

```cpp
#include <vector>

constexpr auto values = std::vector<int>{10, 20, 30};
```

The reason is that dynamically allocated memory used by a container cannot remain as a compile-time allocation and be transferred to runtime.

This restriction also matters for other containers, including `std::map` and `std::list`.

Therefore, it is important to distinguish between:

- Using a container for compile-time computation.
- Retaining a container with dynamic allocation as a constant object available at runtime.

These are not necessarily equivalent.

### **Pointer and Address Restrictions**

Pointers can be used during constant evaluation, but not every pointer operation is permitted in this context.

For example:

- Comparing pointers that refer to valid objects within the same allocation is permitted under the applicable conditions.
- Dereferencing must refer to a valid, live object.
- Pointer arithmetic must follow the rules governing array objects.
- Pointers associated with memory allocated during constant evaluation cannot remain as pointers available for runtime use.

Also, the address of an object at compile time should not be assumed to be identical to its address at runtime.

This is one reason why implementing `std::hash` and pointer ordering during constant evaluation can be complicated.

### **Exception Handling Restrictions**

With P3068R6, exceptions can be used during constant evaluation. However, this does not mean that exceptions can be transferred from compile time to runtime.

For example, `std::exception_ptr` cannot be used to store a compile-time exception and then retrieve it during runtime execution.

Also, `try/catch` cannot handle undefined behavior or every violation of constant expression rules.

### **Atomic Restrictions**

Support for `std::atomic` and `std::atomic_ref` during constant evaluation should not be confused with actual concurrent execution.

Compile-time evaluation is single-threaded.

Therefore, operations such as waiting for an atomic object's state to change or sending notifications between threads do not provide the equivalent of real runtime behavior.

## **Compile-Time vs. Runtime Performance**

One of the most important considerations when designing `constexpr`-based systems is understanding the performance differences between compile-time and runtime computation.

Using `constexpr` does not always make a program faster.

In fact, moving complex computations to compile time can increase compilation time and compiler memory consumption.

### **Benefits of Moving Computation to Compile Time**

The main benefits include:

- Eliminating repeated computations at runtime.
- Generating constant data without runtime initialization.
- Detecting certain errors before program execution.
- Using complex algorithms to generate lookup tables.
- Improving code reusability.
- Reducing the need for manual code generation.
- Simplifying the implementation of certain generic libraries.

### **Compile-Time Costs**

On the other hand, complex compile-time computations can introduce several problems:

- Increased build times.
- Higher compiler RAM consumption.
- Larger object files when substantial constant data is generated.
- More complicated debugging.
- Greater dependence on compiler limitations.
- Slower development cycles in large projects.

For example, generating a small lookup table at compile time is usually a good choice. However, running an extremely expensive algorithm to generate data that will only be consumed once at runtime is not necessarily a better approach.

### **Compiler Resource Limits**

The C++ standard does not establish a single practical upper limit for all constant evaluation computations across all compilers.

Compilers can impose implementation-defined limits to manage their resources.

These limits may include:

- Maximum constant evaluation steps.
- Maximum template instantiation depth.
- Maximum recursion depth.
- Maximum `constexpr` call depth.
- Memory limits for the constant evaluator.

For example, GCC provides the following option to configure the number of constant evaluation operations:

```bash
g++ -std=c++26 -fconstexpr-ops-limit=100000000 main.cpp
```

Clang provides the following option to configure its step limit:

```bash
clang++ -std=c++26 -fconstexpr-steps=100000000 main.cpp
```

These options are implementation-specific and are not part of the C++ standard.

Increasing these limits is not always the right solution because it can significantly increase compilation time and memory consumption.

### **Choosing Between Compile Time and Runtime**

The following guidelines can help determine the appropriate evaluation strategy:

| Computation Type                                   | Recommended Approach       |
| -------------------------------------------------- | -------------------------- |
| Small mathematical constants                       | `constexpr`                |
| Lookup table generation                            | `constexpr` or `consteval` |
| Validation of constant inputs                      | `consteval`                |
| Computations depending on runtime input            | Runtime                    |
| Processing large amounts of runtime data           | Runtime                    |
| Compile-time metadata generation                   | `constexpr` or `consteval` |
| Algorithms shared between runtime and compile time | `constexpr`                |
| Operating-system-dependent operations              | Runtime                    |

The most important principle is not to treat compile time as an unlimited resource.

## **Comparing constexpr, consteval, and Runtime Evaluation**

C++ provides three important approaches for controlling when computations can or must take place. Understanding their differences is essential when using C++26 capabilities.

### **Understanding constexpr**

The `constexpr` keyword indicates that a variable or function can participate in constant evaluation.

However, the function is not required to execute at compile time.

```cpp
constexpr int square(int value) {
    return value * value;
}

constexpr int compile_time_result = square(10);

int main() {
    int value = 20;

    int runtime_result = square(value);
}
```

In this example:

- `compile_time_result` is computed at compile time.
- `runtime_result` is computed at runtime.

Therefore, `constexpr` allows both execution paths.

### **Understanding consteval**

The `consteval` keyword, introduced in C++20, is used for immediate functions.

A direct invocation of an immediate function must be evaluated as a constant expression in an immediate invocation context.

```cpp
consteval int square(int value) {
    return value * value;
}

constexpr int result = square(10);
```

However, calling the function with a runtime input is not permitted:

```cpp
consteval int square(int value) {
    return value * value;
}

int main() {
    int value = 10;

    // Compilation error
    int result = square(value);
}
```

This makes `consteval` suitable for operations that must execute at compile time.

### **Using if consteval**

C++23 introduced `if consteval`, which allows code to detect whether the current evaluation is taking place during constant evaluation.

This is particularly useful when designing a function that must support both compile-time and runtime execution.

```cpp
#include <cmath>

constexpr double calculate(double value) {
    if consteval {
        return value * value;
    } else {
        return std::pow(value, 2.0);
    }
}
```

In this example, the constant evaluation and runtime execution paths are separated.

However, with the expanded `<cmath>` `constexpr` support in C++26, this separation may no longer be necessary in many cases.

### **Using std::is_constant_evaluated**

The `std::is_constant_evaluated` function was introduced in C++20 to determine whether the current evaluation is taking place during constant evaluation.

```cpp
#include <type_traits>

constexpr int calculate(int value) {
    if (std::is_constant_evaluated()) {
        return value * value;
    }

    return value + value;
}
```

This function is useful in certain library designs for selecting an appropriate implementation.

However, when possible, `if consteval` is generally preferable because it was specifically designed to separate compile-time and runtime paths and provides more precise restrictions in the appropriate contexts.

## **Practical Examples in Software Design**

### **Generating Lookup Tables at Compile Time**

One important application of `constexpr` is generating lookup tables during compilation.

```cpp
#include <array>
#include <cstddef>

constexpr auto generate_square_table() {
    std::array<int, 101> table{};

    for (std::size_t i = 0; i < table.size(); ++i) {
        table[i] = static_cast<int>(i * i);
    }

    return table;
}

constexpr auto square_table = generate_square_table();

static_assert(square_table[10] == 100);
static_assert(square_table[20] == 400);
```

In this example, every table entry is computed at compile time.

This approach is suitable for:

- Mathematical lookup tables.
- Conversion tables.
- Character classification.
- Algorithmic constants.
- Protocol metadata.

### **Validating Data Structures**

With expanded `constexpr` container support, certain data structures can be validated at compile time.

```cpp
#include <array>

struct Config {
    int minimum;
    int maximum;
};

constexpr bool validate(const Config& config) {
    return config.minimum >= 0 &&
           config.maximum > config.minimum;
}

constexpr std::array<Config, 3> configurations{{
    {0, 100},
    {10, 200},
    {20, 300}
}};

static_assert(validate(configurations[0]));
static_assert(validate(configurations[1]));
static_assert(validate(configurations[2]));
```

This pattern is useful for fixed configurations, protocol settings, and metadata definitions.

### **Designing a Compile-Time Parser**

Parsers are among the areas that benefit significantly from expanded constant evaluation.

For example, a simple parser can be designed to validate constant input:

```cpp
#include <string_view>

constexpr bool is_valid_identifier(std::string_view text) {
    if (text.empty()) {
        return false;
    }

    for (char c : text) {
        const bool valid =
            (c >= 'a' && c <= 'z') ||
            (c >= 'A' && c <= 'Z') ||
            (c >= '0' && c <= '9') ||
            c == '_';

        if (!valid) {
            return false;
        }
    }

    return true;
}

static_assert(is_valid_identifier("user_name"));
static_assert(!is_valid_identifier("user-name"));
```

In C++26, these parsers can be extended using the broader capabilities of the standard library.

Potential applications include:

- Validating variable names.
- Checking fixed schemas.
- Parsing configuration strings.
- Generating metadata.
- Validating fixed formats.

### **Designing Generic Containers**

By combining `constexpr` placement `new`, `void*` conversions, and dynamic allocation, it becomes possible to design generic containers that can also be used during constant evaluation.

This is particularly important for library developers because many of the old implementation restrictions involving storage and type erasure have been reduced.

For example, a container can:

- Allocate storage.
- Construct objects of specific types.
- Manage their lifetimes.
- Use type-erased pointers to store references.
- Release memory when finished.

However, such implementations require careful consideration of alignment, ownership, object lifetime, and exception safety.

## **Important Considerations for Library Developers**

### **Using Feature-Test Macros**

One of the main challenges when adopting new C++26 capabilities is the difference in support across compiler and standard library versions.

Simply enabling `-std=c++26` does not guarantee that every new feature is available in the installed compiler.

For this reason, using feature-test macros is recommended.

Some important macros related to these improvements include:

| Feature                                     | Feature-Test Macro                |
| ------------------------------------------- | --------------------------------- |
| New language-level `constexpr` capabilities | `__cpp_constexpr`                 |
| `constexpr` support for memory algorithms   | `__cpp_lib_raw_memory_algorithms` |
| `constexpr` support for smart pointers      | `__cpp_lib_constexpr_shared_ptr`  |
| `constexpr` support for atomic facilities   | `__cpp_lib_constexpr_atomic`      |
| `constexpr` support for cmath               | `__cpp_lib_constexpr_cmath`       |

The values of these macros should be checked against the final standard and the implementation being used.

For example:

```cpp
#include <version>

#ifndef __cpp_constexpr
#error "Compiler does not provide constexpr language support"
#endif

#ifndef __cpp_lib_constexpr_shared_ptr
#error "constexpr shared_ptr is not available"
#endif
```

Keep in mind that the presence of a header or macro in a compiler does not necessarily indicate complete support for every related capability.

In addition to feature-test macros, it is advisable to maintain small compile-time tests for the features required by the project.

### **Managing Compiler Compatibility**

In professional projects that target multiple compilers, C++26 features should be introduced incrementally.

For example:

- Different GCC versions may provide different levels of support.
- Different Clang versions may have limitations in different parts of the constant evaluator.
- libc++, libstdc++, and MSVC STL may differ in implementation timelines and details.

Therefore, using CI to test `constexpr` code across the project's target compilers is recommended.

### **Designing APIs Shared Between Runtime and Compile Time**

One of the best ways to use `constexpr` is to design APIs that can be used in both contexts.

For example:

```cpp
constexpr int calculate_hash(int value) {
    return value * 31 + 17;
}
```

Such a function can be used at both compile time and runtime without requiring a separate implementation.

In contrast, `consteval` is more appropriate for APIs that must execute at compile time.

Also, `std::is_constant_evaluated` and `if consteval` should only be used when there is a genuine difference between the execution paths.

### **Exception Safety Considerations**

With exception handling becoming available during constant evaluation, exception safety also becomes more important in compile-time implementations.

When designing containers and memory managers, ensure that:

- If construction fails, previously constructed objects are destroyed correctly.
- Allocated memory is released.
- The lifetimes of partially constructed objects are managed correctly.
- No allocation remains when constant evaluation ends.

These are the same principles used for designing RAII-based and exception-safe runtime C++ code.

## **Summary**

C++26 represents an important stage in the evolution of constant evaluation in C++.

In earlier versions, several restrictions forced developers to maintain separate compile-time and runtime implementations for certain operations.

The new capabilities reduce this gap.

The most important improvements include:

- **P2738R1:** Allows restricted conversions from `void*` to pointers to the actual object type during constant evaluation.
- **P2747R2:** Enables placement `new` during compile-time evaluation.
- **P3068R6:** Enables exception handling during constant evaluation.
- **P1383R2:** Expands `constexpr` support in `<cmath>` and `<complex>`.
- **P3372R3:** Extends `constexpr` support to containers and adaptors.
- **P3508R0:** Expands `constexpr` support for specialized memory algorithms.
- **P3309R3:** Extends `constexpr` support in `std::atomic` and `std::atomic_ref`.
- **P3037R6:** Extends `constexpr` support to `std::shared_ptr` and related facilities.

The most important outcome is that compile-time programming is becoming increasingly similar to ordinary runtime C++.

Nevertheless, constant evaluation still has specific restrictions involving object lifetime, dynamic allocation, pointer semantics, exception lifetime, and compiler resources.

The best approach for professional developers is to use `constexpr` for computations that genuinely benefit from compile-time evaluation, use `consteval` when compile-time execution must be guaranteed, and choose runtime execution for operations that depend on the execution environment.

## **WG21 Standardization Papers and References**

The following papers are the primary sources for the changes discussed in this document.

| Proposal                                                                                                | Title                                                   | Main Topic                          |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------- |
| [P2738R1](https://wg21.org/mailing/2023-02/p2738r1/?utm_source=chatgpt.com)                             | constexpr cast from void\*                              | Type erasure and pointer conversion |
| [P2747R2](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2747r2.html?utm_source=chatgpt.com) | constexpr placement new                                 | Object construction and lifetime    |
| [P3068R6](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p3068r6.html?utm_source=chatgpt.com) | Allowing exception throwing in constant-evaluation      | Exception handling                  |
| [P1383R2](https://wg21.org/mailing/2023-07/p1383r2/?utm_source=chatgpt.com)                             | More constexpr for cmath and complex                    | Mathematical computations           |
| [P3372R3](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3372r3.html?utm_source=chatgpt.com)     | constexpr containers and adaptors                       | Containers and adaptors             |
| [P3508R0](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p3508r0.html?utm_source=chatgpt.com) | Wording for constexpr for specialized memory algorithms | Memory algorithms                   |
| [P3309R3](https://wg21.org/mailing/2024-12/p3309r3/?utm_source=chatgpt.com)                             | constexpr atomic and atomic_ref                         | Atomic facilities                   |
| [P3037R6](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3037r6.pdf?utm_source=chatgpt.com)      | constexpr std::shared_ptr and friends                   | Smart pointers                      |

**Additional references for further study:**

- [cppreference – Constant expressions](https://en.cppreference.com/w/cpp/language/constant_expression?utm_source=chatgpt.com)
- [cppreference – constexpr specifier](https://en.cppreference.com/w/cpp/language/constexpr?utm_source=chatgpt.com)
- [cppreference – consteval specifier](https://en.cppreference.com/w/cpp/language/consteval?utm_source=chatgpt.com)
- [WG21 – C++ Standardization Papers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/?utm_source=chatgpt.com)
- [C++ Working Draft](https://eel.is/c++draft/?utm_source=chatgpt.com)

*This document is based on the WG21 proposals listed above. Before using these capabilities in production projects, verify the final status of each feature, its feature-test macros, and the level of support provided by the compiler and standard library implementation you use.*

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>