<div align="center">

[🇺🇸 English](./type-traits-and-utility-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/type-traits-and-utility-improvements.md)

</div>

---

# Type Traits and Utility Improvements in C++26

C++26 introduces a set of new capabilities in the areas of `Type Traits`, `Constant Evaluation`, structural type inspection, and general-purpose standard library utilities. These changes make it easier to write more precise generic code, express template constraints, and check certain low-level preconditions.

This document distinguishes among three categories: language features, standard library features, and facilities that require support from newer versions of both the compiler and the standard library. The inclusion of a feature in the standard does not mean that it is immediately available in every compiler release.

## Overview of the Changes

The features covered here can be divided into several groups:

- Detecting inheritance relationships and memory properties: `std::is_virtual_base_of`, `std::is_sufficiently_aligned`, and `std::is_within_lifetime`.
- Inspecting structural types and establishing a consistent compile-time ordering of types: `std::is_structural` and facilities related to `constexpr` type ordering.
- Type-level compile-time constants: `std::constant_wrapper`.
- Improving the inspectability of `std::apply` invocations: `std::apply_result`, `std::is_applicable`, and `std::is_nothrow_applicable`.
- Moving `std::monostate` to `<utility>` and clarifying comparison constraints for composite types.

## Detecting Virtual Inheritance with std::is_virtual_base_of

### The Problem This Trait Solves

In C++, virtual inheritance affects object layout and the way pointers are converted to base classes. Before C++26, the standard library did not provide a dedicated trait for asking whether a class is a virtual base class of another class.

`std::is_virtual_base_of` fills this gap. It is provided in `<type_traits>` and produces a compile-time Boolean value.

### Usage

```cpp
#include <type_traits>

struct Base {};

struct OrdinaryDerived : Base {};

struct VirtualDerived : virtual Base {};

static_assert(!std::is_virtual_base_of_v<Base, OrdinaryDerived>);
static_assert( std::is_virtual_base_of_v<Base, VirtualDerived>);
```

The first template argument is the base type, and the second is the derived type. Do not confuse this parameter order with traits such as `std::is_base_of`.

### Difference from std::is_base_of

`std::is_base_of` checks only the Base/Derived relationship; it does not determine whether the inheritance path is virtual. In contrast, `std::is_virtual_base_of` is designed to detect virtual base relationships.

```cpp
#include <type_traits>

struct A {};
struct B : A {};
struct C : virtual A {};

static_assert(std::is_base_of_v<A, B>);
static_assert(std::is_base_of_v<A, C>);

static_assert(!std::is_virtual_base_of_v<A, B>);
static_assert( std::is_virtual_base_of_v<A, C>);
```

### Practical Applications

- Building reflection-like tools and analyzing class hierarchies.
- Writing libraries whose behavior depends on the cost or structure of virtual inheritance.
- Adding template constraints to APIs that require a specific virtual base.
- Writing compile-time tests for class design contracts.

### Limitations and Design Considerations

This trait is not a substitute for sound class-hierarchy design and should not be used merely to select an insignificant execution path. Also, detecting the existence of a virtual base is different from identifying an object's actual runtime type: this trait describes a type relationship, not an object's dynamic type.

## Checking Alignment with std::is_sufficiently_aligned

### The Concept of Alignment

Every type in C++ has memory alignment requirements. For example, the address of an object whose type has `alignof(T) == 16` must satisfy a 16-byte alignment boundary. The `alignof` operator gives the alignment requirement of a type, but it is not sufficient to check a particular pointer.

The `std::is_sufficiently_aligned` function, added in C++26 in the `<memory>` header, checks whether the object pointed to by a given pointer has at least the requested alignment.

### Function Signature

```cpp
#include <memory>

template<std::size_t N, class T>
bool is_sufficiently_aligned(T* ptr);
```

The value of `N` must be a power of two. The function returns `true` if the pointed-to object has an alignment of at least `N`; otherwise, it returns `false`.

### Practical Example

```cpp
#include <cassert>
#include <cstddef>
#include <memory>

struct alignas(64) CacheLine {
    std::byte data[64];
};

int main() {
    CacheLine object{};

    static_assert(alignof(CacheLine) >= 64);

    assert(std::is_sufficiently_aligned<64>(&object));
    assert(std::is_sufficiently_aligned<16>(&object));
}
```

### Relationship with std::assume_aligned

The `std::assume_aligned<N>` function, introduced in C++20, allows the compiler to assume that a pointer is aligned to an `N`-byte boundary. This assumption can enable optimizations such as vectorized memory access. However, if the assumption is incorrect, the program has undefined behavior.

`std::is_sufficiently_aligned` can help check the precondition before using `std::assume_aligned`:

```cpp
#include <cassert>
#include <memory>

void process(float* data) {
    assert(std::is_sufficiently_aligned<32>(data));

    float* aligned = std::assume_aligned<32>(data);

    // Use aligned for operations that benefit from the alignment guarantee.
    (void)aligned;
}
```

This example is valid only if `data` actually points to a valid object or element of type `float`. Checking alignment does not establish pointer validity, buffer size, or object lifetime.

### Important Notes and Common Mistakes

- The template argument `N` must be a power of two.
- The pointer must point to an object of a type compatible with `T`; passing an invalid pointer or a pointer to an unrelated type does not make arbitrary address inspection valid.
- A `false` result does not mean that the pointer is invalid; it means only that the requested alignment condition is not satisfied.
- This function does not replace `alignof`, `alignas`, or correct memory management.
- After a successful check, do not extend the guarantee to another pointer that may have a different offset.
- `std::assume_aligned` communicates an optimization assumption; it does not modify or align a pointer.

### Relationship with aligned_accessor

Proposal P2897 introduces `std::aligned_accessor` for use with `std::mdspan`. This accessor allows algorithms and implementations to express element-alignment guarantees as part of the data-access contract. The free function `std::is_sufficiently_aligned` is a more general tool for checking pointer alignment. The two facilities are related but not identical: the former is an accessor for `mdspan`, while the latter is a function for querying alignment.

## Checking Lifetime with std::is_within_lifetime

### The Lifetime Problem in Constant Evaluation

Object lifetime is one of the sensitive parts of the C++ memory model. At runtime, program state can be inspected to prevent errors involving object access. During `Constant Evaluation`, however, some operations need information that can be difficult to determine, such as which member of a `union` is currently active.

C++26 provides `std::is_within_lifetime` to check this during constant evaluation. The function is defined in `<type_traits>` and is `consteval`; therefore, calls to it must be evaluated at compile time.

### Usage

```cpp
#include <type_traits>

union Value {
    int integer;
    float real;
};

constexpr bool check_active_member() {
    Value value{.integer = 42};

    return std::is_within_lifetime(&value.integer);
}

static_assert(check_active_member());
```

In this example, the `integer` member becomes active when `value` is initialized, and the lifetime check for its pointer succeeds during constant evaluation.

### Checking an Inactive Member

```cpp
#include <type_traits>

union Value {
    int integer;
    float real;
};

constexpr bool check_inactive_member() {
    Value value{.integer = 42};

    return std::is_within_lifetime(&value.real);
}
```

The result of this function must not be interpreted as a way to read an inactive `union` member. The function is intended to check whether an object is within its lifetime, not to activate a member or permit type punning.

### Applications

- Implementing `constexpr` operations on unions.
- Building low-level libraries that need to detect lifetime state during constant evaluation.
- Writing compile-time tests for object construction and destruction paths.
- Supporting algorithms in which selecting the active `union` member is part of compile-time logic.

### Limitations

`std::is_within_lifetime` is not a general-purpose runtime pointer-validity checker. It is `consteval` and is not designed to be used as an ordinary check in runtime code. In addition, checking lifetime alone does not authorize access outside an object's bounds, use of a dangling pointer, or reading an inactive union member.

## Detecting Structural Types with std::is_structural

### What Is a Structural Type?

In C++, some template features, particularly `Non-type Template Parameters`, require types to satisfy specific properties. Types that meet these requirements are called `Structural Types`.

This concept became more important in C++20 as Non-type Template Parameter support was expanded. For example, scalar types and certain literal class types can be structural, provided that the class satisfies specific restrictions, including requirements concerning base classes, data members, and their accessibility.

### Why Is a Dedicated Trait Needed?

Before a standard trait was available, checking whether a type was structural relied on indirect techniques, complex tests, or compiler-specific facilities. This was especially problematic for libraries whose APIs depend on Structural Types.

`std::is_structural` makes this property available through a standardized query.

```cpp
#include <type_traits>

struct Point {
    int x;
    int y;
};

struct Encapsulated {
private:
    int value;
};

static_assert(std::is_structural_v<int>);
static_assert(std::is_structural_v<Point>);
static_assert(!std::is_structural_v<Encapsulated>);
```

Note that structural status is determined by the standard's rules. Merely making members `public` or making a class literal is not, by itself, sufficient to establish that the type is structural. In practical designs, all Structural Type requirements must be checked.

### Relationship with Non-type Template Parameters

```cpp
template<auto Value>
struct ConstantTag {};

struct Coordinate {
    int x;
    int y;
};

template<Coordinate Position>
struct AtPosition {};

using Origin = AtPosition<Coordinate{0, 0}>;
```

`Coordinate` is an example of a class type that can be used as a Non-type Template Parameter if it satisfies the Structural Type requirements.

### When Should It Be Used?

- When a template API depends on a type being structural.
- When producing clearer diagnostics for invalid types.
- In public libraries that need to express type requirements in a standardized way.
- In metaprogramming tools and code related to reflection.

### When Should It Not Be Used?

If the goal is only to check a specific property, such as `std::is_trivially_copyable` or the older `std::is_literal_type`, the trait for that specific property is more appropriate. Structural status is an independent concept and must not be conflated with triviality, standard-layout status, or literalness.

## Standardized Compile-Time Type Ordering

### The Problem of Type Ordering

Some metaprogramming algorithms need to compare or sort types in a deterministic way. If ordering depends only on internal object addresses, the order in which types are registered in a translation unit, or compiler-specific behavior, portability and reproducibility are reduced.

Proposal P2830, titled `Standardized Constexpr Type Ordering`, addresses the standardization of an ordering that can be used during constant evaluation. The goal of such a mechanism is to provide a standardized basis for comparing and ordering type identities at compile time.

### Why Does This Matter?

Important applications of this capability include:

- Building type-based sets and maps at compile time.
- Sorting Type Lists to produce consistent structures.
- Implementing deterministic type-based dispatch.
- Reducing dependence on compiler implementation details.

### An Important API Consideration

A distinction must be made between having a standardized ordering of types and having a general-purpose operator that sorts arbitrary types. A standardized ordering does not, by itself, provide a container or sorting algorithm. It must also not be used to infer inheritance semantics, conversion compatibility, or a logical ordering among types.

In portable code, check the exact API name and usage requirements against the final standard and library support. Details from early Proposal revisions may have changed during standardization.

## Type-Level Constants with std::constant_wrapper

### The Problem of Compile-Time Constants

In C++, constants in templates are often represented through `std::integral_constant` or Non-type Template Parameters. These approaches work well for numeric and Boolean values, but generic API design sometimes needs a more flexible wrapper for representing a constant value.

Proposal P2781, titled `std::constexpr_wrapper`, is related through the standardization process to the `std::constant_wrapper` type. This facility wraps a value in a type that can be used in constant-evaluation contexts.

### The Core Idea

A constant wrapper can make a value part of a type and can therefore be useful in template design, overload resolution, and APIs based on constants.

```cpp
#include <type_traits>

using Three = std::integral_constant<int, 3>;

static_assert(Three::value == 3);
```

The example above uses the older `std::integral_constant` facility to illustrate the idea of a type-level constant. It is not a substitute for the API signature of the new `std::constant_wrapper`.

### Potential Applications

- Passing constant values to generic APIs.
- Building type-oriented callables or tags.
- Simplifying certain compile-time dispatch patterns.
- Using a constant value in contexts where the type carrying the value matters.

### Design Considerations

`std::constant_wrapper` should not be treated as equivalent to applying `constexpr` to an ordinary variable. A `constexpr` variable is a constant value, whereas a constant wrapper can also preserve that value's type identity in an API. The choice depends on the template requirements and how the value is used.

## Improving std::apply with std::apply_result and Applicability Traits

### The SFINAE Problem in std::apply

The `std::apply` function, introduced in C++17, invokes a Callable with the elements of a Tuple-like Object. In some generic programming patterns, checking whether an invocation of `std::apply` is valid inside a `requires` expression or through SFINAE could result in a hard compilation error. This was because the function's return type was deduced using `decltype(auto)` from its body.

Proposal P1317R2 addresses this problem by providing more general traits and using a return type that can be inspected.

### The Result Type with std::apply_result

`std::apply_result` and its alias, `std::apply_result_t`, specify the result type of applying a Callable to the elements of a Tuple-like object.

```cpp
#include <tuple>
#include <type_traits>

struct Add {
    int operator()(int a, int b) const noexcept {
        return a + b;
    }
};

using Args = std::tuple<int, int>;

static_assert(std::is_same_v<
    std::apply_result_t<Add, Args>,
    int
>);
```

This trait makes it possible to query the result type without directly invoking `std::apply`.

### Checking Invocability with std::is_applicable

The `std::is_applicable` trait determines whether the specified Callable can be invoked with the elements of the given Tuple-like type.

```cpp
#include <tuple>
#include <type_traits>

struct Add {
    int operator()(int, int) const;
};

struct OneArgument {
    int operator()(int) const;
};

using TwoInts = std::tuple<int, int>;

static_assert(std::is_applicable_v<Add, TwoInts>);
static_assert(!std::is_applicable_v<OneArgument, TwoInts>);
```

This facility is useful for writing generic constraints, especially when an API needs to check whether an invocation is valid before instantiating its main implementation path.

### Checking noexcept with std::is_nothrow_applicable

When exception guarantees matter, invocability alone is not sufficient. `std::is_nothrow_applicable` checks whether invoking a Callable with the elements of a Tuple-like object can be performed without throwing an exception.

```cpp
#include <tuple>
#include <type_traits>

struct SafeAdd {
    int operator()(int, int) const noexcept {
        return 0;
    }
};

struct ThrowingAdd {
    int operator()(int, int) const {
        return 0;
    }
};

using Args = std::tuple<int, int>;

static_assert(std::is_nothrow_applicable_v<SafeAdd, Args>);
static_assert(!std::is_nothrow_applicable_v<ThrowingAdd, Args>);
```

### Difference from std::is_invocable

`std::is_invocable`, available since C++17, checks whether a Callable can be invoked with a specified list of argument types. `std::is_applicable`, on the other hand, is designed to check invocation using the elements of a Tuple-like object.

Therefore, if the arguments are already available as a pack of types, `std::is_invocable` remains the natural choice. If the input is modeled as a Tuple-like object, the Applicability traits work directly with that data structure.

### Compatibility Notes

`std::apply` has been available since C++17, but the new traits related to P1317 are part of the C++26 improvements. Support for Tuple-like types and details involving `get` should also be checked against the final standard and the library implementation.

## Moving std::monostate to the utility Header

### The Role of std::monostate

The `std::monostate` type was introduced in C++17 as an empty alternative for use with `std::variant`. It makes it possible to create a Variant that also has an empty or default state.

```cpp
#include <variant>

using Result = std::variant<std::monostate, int, double>;

int main() {
    Result value;

    if (std::holds_alternative<std::monostate>(value)) {
        // The variant currently holds the empty state.
    }
}
```

### The C++26 Change

Proposal P0472R3 moves the definition of `std::monostate` to the `<utility>` header. The reason for this change is that the type is conceptually a general-purpose utility and its use should not depend on including `<variant>`.

Code that needs only the `std::monostate` type can include `<utility>`. Operations involving `std::variant` still require `<variant>`.

```cpp
#include <utility>

struct State {
    std::monostate empty;
};
```

This change does not remove `std::monostate` from the `variant` facilities; it only changes where the type is defined in the standard library.

## Comparison Constraints for pair, tuple, optional, and variant

### Why Comparison Constraints Matter

Standard composite types such as `std::pair`, `std::tuple`, `std::optional`, and `std::variant` provide comparison operators based on comparisons of their members or alternatives.

For example, comparing two `std::pair<T, U>` objects depends on the comparability of their `T` and `U` components. If one of these types is not comparable, the comparison operator should not be made available as an invalid operation.

In modern standards, `Constraints` and `Concepts` are increasingly important for expressing these requirements precisely.

### Comparing pair and tuple

```cpp
#include <concepts>
#include <tuple>
#include <utility>

struct NotComparable {};

struct Comparable {
    int value;

    friend bool operator==(const Comparable&, const Comparable&) = default;
};

static_assert(std::equality_comparable<Comparable>);
static_assert(!std::equality_comparable<NotComparable>);

int main() {
    std::pair<Comparable, int> a{{1}, 2};
    std::pair<Comparable, int> b{{1}, 2};

    bool equal = (a == b);
    (void)equal;
}
```

### Comparing optional

`std::optional<T>` requires comparison capabilities from type `T`. The empty state and the state containing a value also participate in its comparison rules.

```cpp
#include <optional>

int main() {
    std::optional<int> first = 10;
    std::optional<int> second = 20;
    std::optional<int> empty;

    bool a = first < second;
    bool b = empty < first;

    (void)a;
    (void)b;
}
```

### Comparing variant

`std::variant` performs comparisons based on its state and active alternative. Therefore, the comparability of the relevant alternatives affects whether comparison operations are available.

```cpp
#include <variant>

int main() {
    std::variant<int, double> first = 10;
    std::variant<int, double> second = 20.0;

    bool equal = (first == second);
    (void)equal;
}
```

### Design Recommendations

- Use standard concepts such as `std::equality_comparable` and `std::three_way_comparable` to constrain generic APIs.
- Do not assume that every type stored in a composite container is necessarily comparable.
- Express constraints in the template interface whenever possible to reduce long and ambiguous errors during instantiation.
- Keep value comparison, state comparison, and three-way comparison distinct.

Changes to comparison constraints should be checked against the final wording of each Proposal and the relevant standard version. A general change to constraints must not be attributed to all of these types without verification.

## Combined Examples for Generic Design

### Detecting a Virtual Base in a Constraint

C++20 allows templates to be constrained using `requires`. In C++26, the new trait can be used in such constraints:

```cpp
#include <type_traits>

template<class Base, class Derived>
requires std::is_virtual_base_of_v<Base, Derived>
struct VirtualBaseHandler {
    static constexpr bool handles_virtual_base = true;
};

struct Root {};
struct Node : virtual Root {};

using Handler = VirtualBaseHandler<Root, Node>;

static_assert(Handler::handles_virtual_base);
```

This pattern is useful when a library provides special behavior only for hierarchies with a specific virtual base.

### Checking Alignment Before Optimization

```cpp
#include <cassert>
#include <memory>

template<class T>
T* get_aligned_pointer(T* ptr) {
    assert(std::is_sufficiently_aligned<32>(ptr));
    return std::assume_aligned<32>(ptr);
}
```

This function assumes that the alignment condition holds at runtime. In production code, the policy for handling invalid input should be selected according to the API contract; `assert` may be removed in builds that define `NDEBUG`.

### Compile-Time Dispatch

```cpp
#include <type_traits>

template<class T>
constexpr int classify() {
    if constexpr (std::is_integral_v<T>) {
        return 1;
    } else if constexpr (std::is_floating_point_v<T>) {
        return 2;
    } else {
        return 0;
    }
}

static_assert(classify<int>() == 1);
static_assert(classify<double>() == 2);
static_assert(classify<void*>() == 0);
```

This example uses older traits, but the pattern is also useful when combined with the new C++26 traits.

## Implementation and Compiler Compatibility Considerations

### Language Version and Library Version

Enabling C++26 mode in a compiler does not necessarily mean that the standard library fully supports every new feature. For example, a compiler may implement parts of the language while the accompanying Standard Library version still lacks some of the new traits or functions.

### Feature-Test Macros

Use the feature-test macros defined by the standard to detect library support. For example, `std::is_sufficiently_aligned` has the following macro:

```cpp
#include <version>

#ifdef __cpp_lib_is_sufficiently_aligned
    // The library provides std::is_sufficiently_aligned.
#endif
```

When necessary, compare the macro's value with the minimum value specified in the documentation for that feature. The presence of an older macro or a name in a header does not guarantee that all subsequent corrections have also been implemented.

### Checking Support in Practice

For real-world projects, the following practices are recommended:

- Check the compiler version and Standard Library version separately.
- Check the appropriate feature-test macro in the build configuration.
- Run small compile-time examples in CI.
- Consult the documentation for the implementations in use, such as libstdc++, libc++, and MSVC STL.
- If necessary, provide a limited and documented fallback path for older versions.

## Common Mistakes

- **Confusing traits:** `std::is_base_of` and `std::is_virtual_base_of` answer different questions.
- **Assuming pointer validity after checking alignment:** Alignment does not imply that a pointer is valid or that the object is alive.
- **Using a consteval function at runtime:** `std::is_within_lifetime` is designed for constant evaluation.
- **Confusing structural and trivial types:** Structural status, triviality, and standard-layout status are separate concepts.
- **Assuming full support after enabling C++26:** Language support and library support must be checked separately.
- **Making undocumented assumptions about type ordering:** A standardized ordering of types must not be treated as a semantic relationship among them.
- **Ignoring constraints in composite types:** Whether a `pair`, `tuple`, `optional`, or `variant` can be compared depends on the types and states involved.

## Summary

The C++26 changes to Type Traits and utilities provide more standardized ways to query properties of types and their behavior. `std::is_virtual_base_of` simplifies the detection of virtual inheritance; `std::is_sufficiently_aligned` provides a standard way to check an object's alignment; and `std::is_within_lifetime` addresses some Constant Evaluation requirements related to object lifetime.

In metaprogramming, structural type detection, standardized type ordering, and constant-value wrappers help with generic library design. The new traits related to `std::apply` also make it possible to inspect result types, invocability, and `noexcept` behavior more precisely.

The most important principle when using these facilities is to use each trait only for the specific query defined by the standard. Alignment, lifetime, type structure, and invocability checks each have different contracts and are not interchangeable.

## WG21 Papers and Proposals

The following papers contribute to the development or explanation of the facilities covered in this area. The revision numbers listed here are the revisions referenced in the source; for implementation, the latest accepted wording and the published standard should be treated as authoritative.

- [P2985R0 — A type trait for detecting virtual base classes](https://wg21.link/P2985R0)
- [P2897R7 — aligned_accessor: An mdspan accessor expressing pointer over-alignment](https://wg21.link/P2897R7)
- [P2641R4 — Checking if a union alternative is active (`std::is_within_lifetime`)](https://wg21.link/P2641R4)
- [P3856R8 — New reflection metafunction: `is_structural_type`](https://wg21.link/P3856R8)
- [P2830R10 — Standardized Constexpr Type Ordering](https://wg21.link/P2830R10)
- [P2781R9 — `std::constexpr_wrapper`](https://wg21.link/P2781R9)
- [P1317R2 — Remove return type deduction in `std::apply`](https://wg21.link/P1317R2)
- [P0472R3 — Put `std::monostate` in `<utility>`](https://wg21.link/P0472R3)
- [P2944R3](https://wg21.link/P2944R3)

### Notes on Names and Revisions

A Proposal's title and revision do not necessarily indicate the final API name in the standard. For example, P2781 was known by the name `std::constexpr_wrapper` in various revisions; therefore, code should use the name specified by the final standard wording. Similarly, P2897 is directly concerned with `aligned_accessor`, and its relationship with `std::is_sufficiently_aligned` arises from the evolution of alignment design in that Proposal.

The papers listed above also cover different scopes: P1317R2 concerns improvements to `std::apply`, while P0472R3 proposes moving `std::monostate`. For comparison-related changes to `pair`, `tuple`, `optional`, and `variant`, the Proposals and LWG issues specifically associated with that wording should be checked. Such changes should not be attributed to a particular paper without verifying its title and text.


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>