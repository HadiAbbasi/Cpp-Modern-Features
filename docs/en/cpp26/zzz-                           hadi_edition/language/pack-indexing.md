<div align="center">

[🇺🇸 English](./pack-indexing.md) | [🇮🇷 فارسی](../../fa/cpp26/pack-indexing.md)

</div>

---

# **Pack Indexing in C++26**

## **Introduction**

In template programming, a `parameter pack` represents a compile-time sequence of type parameters, values, or function parameters whose number of elements is known at compile time. Since C++11, `pack expansion` has made it possible to generate corresponding structures for all elements of a pack. However, directly selecting a specific element from a pack was previously more complicated and typically required recursive templates, `std::tuple_element`, `std::get`, or other library-based techniques.

**Pack Indexing**, introduced in C++26 based on proposal `P2662R3`, addresses this limitation by providing direct language syntax for selecting a specific element from a pack. Depending on the kind of pack, the result is either an expression or a type.

This feature is particularly useful in generic programming and template metaprogramming. It simplifies implementations, reduces the need for recursive template structures, and makes the relationship between a pack and its selected element explicit to the compiler.

Pack Indexing is a language feature, not a Standard Library API.

## **The Problem Pack Indexing Solves**

Before C++26, extracting the Nth type from a type pack typically required a recursive template:

```cpp
template <std::size_t I, class... Ts>
struct nth_type;

template <class T, class... Ts>
struct nth_type<0, T, Ts...> {
    using type = T;
};

template <std::size_t I, class T, class... Ts>
struct nth_type<I, T, Ts...> : nth_type<I - 1, Ts...> {};

template <std::size_t I, class... Ts>
using nth_type_t = typename nth_type<I, Ts...>::type;
```

This approach works, but it requires considerable code for a relatively simple operation. Similar library-based solutions also typically depend on intermediate instantiations, and in some designs, the recursion depth increases with the requested index.

For expression packs, selecting a particular element often required recursion over arguments, overloads, or structures such as `std::tuple`. Consequently, an operation that conceptually amounts to selecting an element from a compile-time sequence required additional machinery.

The new syntax expresses this operation directly:

```cpp
template <class... Ts>
using first_type_t = Ts...[0];

template <auto... Values>
inline constexpr auto first_value = Values...[0];
```

In the first example, the result is a type. In the second, the result is an expression. Both selections are performed at compile time.

## **Syntax and Semantics**

### **Basic Syntax**

Pack Indexing has two primary forms:

```cpp
pack_name...[index]
```

- In a **Pack Indexing Expression**, the name preceding `...` is an `id-expression` that denotes an expression pack.
- In a **Pack Indexing Specifier**, the name preceding `...` is a `typedef-name` that denotes a type pack.

In both forms, `index` must be a `converted constant expression` of type `std::size_t`. Its value must be within the valid range of the pack.

For example:

```cpp
template <std::size_t I, class... Ts>
using type_at_t = Ts...[I];

template <std::size_t I, auto... Values>
inline constexpr auto value_at_v = Values...[I];

template <std::size_t I, class... Args>
constexpr decltype(auto) argument_at(Args&&... args) {
    return args...[I];
}
```

The expression `Ts...[I]` selects a type, whereas `Values...[I]` and `args...[I]` select expressions.

### **Zero-Based Indexing**

Indexing starts at zero. If a pack contains `N` elements, only indices in the following range are valid:

\\[ 0 \le I < N \\]

Therefore, for a pack containing three elements, the valid indices are `0`, `1`, and `2`. Index `3` is out of range.

```cpp
template <class... Ts>
using second_type_t = Ts...[1];

using A = second_type_t<int, double, char>; // double
```

Selecting an element from an empty pack is not permitted. Even index zero is invalid for an empty pack. If empty packs must be supported, the template design must provide a separate path before using Pack Indexing.

### **Compile-Time Constant Indices**

The index must be evaluable at compile time. A `const` variable can only be used when it is actually a constant expression; merely declaring a local variable as `const` is not sufficient.

```cpp
int runtime_index();

template <class... Args>
void inspect(Args... args) {
    constexpr std::size_t i = 1;
    auto selected = args...[i];

    int j = 1;
    // auto invalid = args...[j];              // Error: not a constant expression
    // auto also_invalid = args...[runtime_index()]; // Error
}
```

The index is not evaluated at runtime. Pack Indexing is not a replacement for runtime indexing into a container or tuple.

### **The Difference Between the Two Result Forms**

A Pack Indexing Expression selects the `id-expression` corresponding to the chosen element. A Pack Indexing Specifier selects the type corresponding to the chosen element.

```cpp
template <class... Ts>
struct type_list {};

template <class... Ts>
using first_t = Ts...[0];

template <auto... Vs>
inline constexpr auto first_v = Vs...[0];
```

These two forms are not interchangeable in their syntactic contexts. To select a type, use the name of a type pack. To select an expression, use the name of an expression pack.

## **Supported Pack Kinds**

### **Type Parameter Packs**

One of the most common applications of Pack Indexing is selecting a type from a `type template parameter pack`:

```cpp
template <class... Ts>
struct type_sequence {
    using first = Ts...[0];
    using last = Ts...[sizeof...(Ts) - 1];
};
```

Using `last` requires the pack to be non-empty. In a generic template, this condition must be guaranteed by an appropriate design. Writing `sizeof...(Ts) - 1` does not make the expression valid for an empty pack.

### **Non-Type Template Parameter Packs**

Since C++17, non-type template parameters can represent a variety of values. Pack Indexing makes it possible to select one of these values directly:

```cpp
template <auto... Values>
struct value_sequence {
    static constexpr auto first = Values...[0];
};

using V = value_sequence<10, 20, 30>;
static_assert(V::first == 10);
```

The result has the type of the selected value. Pack Indexing does not perform type conversion by itself.

### **Function Parameter Packs**

Within a variadic function, the name of a function parameter pack can be indexed directly:

```cpp
template <std::size_t I, class... Args>
constexpr decltype(auto) select_argument(Args&&... args) {
    return args...[I];
}

static_assert(select_argument<1>(10, 20, 30) == 20);
```

In this example, `args` is a function parameter pack. The element is selected using `I` at compile time, but the selected value remains an ordinary expression that can be used in calculations, returned from the function, or passed to another function.

An important detail is that a function parameter name is an lvalue expression inside the function body, even when the parameter's declared type is an rvalue reference. Therefore, the example above does not preserve the original argument's value category by itself. To achieve perfect forwarding, use `std::forward` with the type corresponding to the selected element:

```cpp
#include <utility>
#include <cstddef>

template <std::size_t I, class... Args>
constexpr decltype(auto) select_and_forward(Args&&... args) {
    return std::forward<Args...[I]>(args...[I]);
}
```

### **Lambda Init-Capture Packs**

In C++20, lambda and pack expansion capabilities made it possible to create capture packs. An element of a lambda init-capture pack can also be selected using Pack Indexing:

```cpp
template <std::size_t I, class... Args>
auto make_selector(Args... args) {
    return [...captured = args](auto extra) {
        return captured...[I] + extra;
    };
}

int main() {
    auto add_first = make_selector<0>(10, 20, 30);
    return add_first(5); // 15
}
```

In this example, `captured` is the name of the pack created by the init-capture. Its element is selected using a constant index.

### **Structured Binding Packs**

C++26 also introduces structured binding packs. The resulting pack name can be indexed using a Pack Indexing Expression:

```cpp
struct Point {
    int x;
    int y;
    int z;
};

template <std::size_t I, class T>
constexpr auto component_at(T object) {
    auto [...components] = object;
    return components...[I];
}

static_assert(component_at<0>(Point{1, 2, 3}) == 1);
static_assert(component_at<2>(Point{1, 2, 3}) == 3);
```

This example requires compiler support for structured binding packs in C++26, in addition to Pack Indexing. Structured binding packs are a separate language feature; they provide another possible source of an indexable pack.

### **Limitations of Template Template Parameter Packs**

In the version based on `P2662R3`, packs containing template template parameters cannot be indexed. This limitation should not be confused with indexing type packs or value packs.

```cpp
template <template <class> class... Templates>
struct template_sequence {
    // Templates...[0] is not supported by C++26 Pack Indexing.
};
```

A separate proposal, `P3670`, has been put forward to extend Pack Indexing to template-name packs and is part of the standardization work following C++26. Its syntax is related to type and expression indexing, but its support should not be attributed to C++26.

For code targeting C++26, assume that template template parameter packs cannot be indexed directly.

## **Type, cv/ref Qualifiers, and Value Categories**

### **Type Preservation**

In a Pack Indexing Specifier, the exact type of the selected element is obtained. Type qualifiers such as `const` and `volatile`, as well as reference types, are preserved when they are part of the original pack element type.

```cpp
#include <type_traits>

template <class... Ts>
using type_at_t = Ts...[0];

static_assert(std::is_same_v<type_at_t<const int, double>, const int>);
static_assert(std::is_same_v<type_at_t<int&, double>, int&>);
static_assert(std::is_same_v<type_at_t<int&&, double>, int&&>);
```

Therefore, a Pack Indexing Specifier is not equivalent to `std::remove_cvref_t` or another type-normalization operation. If an unqualified or non-reference type is required, the desired transformation must be applied explicitly.

### **decltype Behavior for Selected Expressions**

In a Pack Indexing Expression, the result is an id-expression. Consequently, the special `decltype` rule for unparenthesized id-expressions applies. This behavior differs from placing the expression inside parentheses:

```cpp
#include <type_traits>

void example() {
    [](auto... args) {
        using DeclaredType = decltype(args...[0]);
        using ExpressionType = decltype((args...[0]));

        static_assert(std::is_same_v<DeclaredType, double>);
        static_assert(std::is_same_v<ExpressionType, double&>);
    }(3.14);
}
```

In this example, the declared type of the selected parameter is `double`. However, the named expression inside the function body is an lvalue, so `decltype((...))` produces `double&`.

### **Preserving Perfect Forwarding**

When implementing generic wrappers, preserving the original argument's value category is often necessary. The appropriate pattern is to index the type pack and function parameter pack together:

```cpp
#include <utility>
#include <cstddef>

template <std::size_t I, class... Args>
constexpr decltype(auto) forward_at(Args&&... args) {
    return std::forward<Args...[I]>(args...[I]);
}
```

The expression `Args...[I]` provides the type corresponding to the selected argument, while `args...[I]` selects the corresponding expression. `std::forward` then uses that type to restore the original lvalue or rvalue category.

Using `std::forward<Args>(args)...` is not a solution here. That expression expands all elements, whereas the goal is to select only one element.

## **Combining Pack Indexing with Other Language Features**

### **Combining Pack Indexing with sizeof...**

The `sizeof...` operator obtains the number of elements in a pack at compile time. Combining it with Pack Indexing makes selecting the first or last element straightforward:

```cpp
template <class... Ts>
using first_type_t = Ts...[0];

template <class... Ts>
using last_type_t = Ts...[sizeof...(Ts) - 1];
```

These aliases are only valid for non-empty packs. When designing a generic abstraction, the non-empty condition should be guaranteed at the point of use or at a higher API level.

### **Combining Pack Indexing with decltype**

The `decltype` operator can be used to extract the type of a selected expression. This is useful for constructing traits based on function arguments or determining return types.

In practice, selecting a type from a type pack requires a Pack Indexing Specifier, whereas selecting an expression requires a named function parameter pack or another named expression pack.

The following example checks the type of a selected expression inside a function body:

```cpp
#include <type_traits>

template <std::size_t I, class... Args>
constexpr auto is_selected_integral(Args&&... args) {
    return std::is_integral_v<
        std::remove_cvref_t<decltype(args...[I])>
    >;
}
```

Note that `decltype(args...[I])` produces the declared type of the parameter because of the special id-expression rule. `remove_cvref_t` is used here to normalize that type.

### **Combining Pack Indexing with Constraints and Concepts**

In C++20, `requires` expressions and concepts can express constraints related to the index and the type of the selected element. For example, a function can be restricted to valid indices:

```cpp
#include <concepts>
#include <cstddef>

template <std::size_t I, class... Ts>
concept valid_pack_index = (I < sizeof...(Ts));

template <std::size_t I, class... Ts>
    requires valid_pack_index<I, Ts...>
using selected_type_t = Ts...[I];
```

When designing an API, the constraint should establish the required conditions before any operation that requires a valid index is used. However, how errors are diagnosed in complex dependent declarations can depend on the point at which a specialization is formed and on the applicable substitution rules.

For public interfaces, it is generally better to handle empty packs and invalid indices through separate overloads or specializations rather than assuming that every invalid use will be removed through SFINAE.

Constraints can also be written directly in terms of the selected type:

```cpp
#include <concepts>

template <std::size_t I, class... Ts>
    requires (I < sizeof...(Ts))
          && std::integral<Ts...[I]>
constexpr auto read_integral(Ts...[I] value) {
    return value;
}
```

In this example, the function parameter has the type of the Ith element of the pack. The type used in the constraint and the function parameter is derived from the pack and the index.

### **Using Pack Indexing in Base Classes and Nested Name Specifiers**

A Pack Indexing Specifier is not limited to type aliases. According to the language rules, this form can also appear in contexts such as a `simple-type-specifier`, `base-class-specifier`, `nested-name-specifier`, and the type of an explicit destructor call.

```cpp
template <class... Bases>
struct composed : Bases...[0] {
    using selected_base = Bases...[0];
};
```

This example is valid only when the pack contains at least one element and the selected type is suitable for use as a base class.

The usual inheritance rules still apply. Pack Indexing does not remove restrictions related to `final` classes, accessibility, or base-class completeness.

## **Practical Applications**

### **Selecting an Argument in Variadic Functions**

One direct application is implementing a function that selects a specific argument from a variadic argument list:

```cpp
#include <cstddef>
#include <utility>

template <std::size_t I, class... Args>
constexpr decltype(auto) nth_argument(Args&&... args) {
    return std::forward<Args...[I]>(args...[I]);
}

int main() {
    int value = 42;
    int& reference = nth_argument<0>(value);
    reference = 100;
    return value; // 100
}
```

Instead of converting the arguments into a tuple and calling `std::get`, this function operates directly on the original pack.

The index must be within the valid range, and the function cannot be used with an empty pack.

### **Implementing a Trait for the Nth Type**

Pack Indexing can replace recursive templates in simple type traits:

```cpp
#include <type_traits>

template <std::size_t I, class... Ts>
struct nth_type {
    using type = Ts...[I];
};

template <std::size_t I, class... Ts>
using nth_type_t = typename nth_type<I, Ts...>::type;

static_assert(std::is_same_v<nth_type_t<2, char, int, double>, double>);
```

This implementation does not require recursive specializations.

However, `std::tuple_element_t<I, std::tuple<Ts...>>` remains a standard and well-established API for code working with tuples. The choice depends on whether the underlying data is actually a type pack or a tuple type.

### **Constructing a Tuple from Selected Elements**

Pack Indexing does not index a tuple by itself. However, it can be combined with a pack of indices to select multiple elements and construct a new tuple.

For example, consider a function that receives variadic arguments:

```cpp
#include <tuple>
#include <utility>
#include <cstddef>

template <std::size_t... Indices, class... Args>
constexpr auto select_as_tuple(Args&&... args) {
    return std::tuple<decltype(std::forward<Args...[Indices]>(
        args...[Indices]))...>(
        std::forward<Args...[Indices]>(args...[Indices])...
    );
}

int main() {
    auto result = select_as_tuple<2, 0>(10, 20, 30);
    static_assert(std::is_same_v<
        decltype(result),
        std::tuple<int&&, int&&>
    >);
}
```

In this example, the index pack is expanded using `...`. During each expansion, the corresponding element is selected from the argument pack.

This pattern is useful for selecting and reordering multiple arguments at compile time.

In production code, pay attention to the lifetime of references stored inside the tuple. The tuple constructed in this example can contain references.

### **Using Pack Indexing with Type Traits**

The selected type can be passed to standard type traits to inspect its properties:

```cpp
#include <type_traits>
#include <concepts>

template <std::size_t I, class... Ts>
inline constexpr bool selected_is_integral_v =
    std::is_integral_v<std::remove_cvref_t<Ts...[I]>>;

static_assert(selected_is_integral_v<0, const int, double>);
static_assert(!selected_is_integral_v<1, const int, double>);
```

This approach is particularly useful in generic libraries where decisions must be made based on the type at a specific position, without defining a separate recursive trait.

## **Limitations and Common Mistakes**

### **Out-of-Range Indices**

The index must be smaller than the number of elements in the pack. Using an invalid index makes the program ill-formed:

```cpp
template <class... Ts>
using third_type_t = Ts...[2];

using Good = third_type_t<int, double, char>;
// using Bad = third_type_t<int, double>; // Error: index is out of range
```

To prevent this error, check the number of elements using `sizeof...(Ts)` and handle the empty-pack case separately.

### **Empty Packs**

The expression `Ts...[0]` is invalid for an empty pack. Similarly, calculating `sizeof...(Ts) - 1` to determine the last element does not produce a valid index when the pack contains no elements.

When designing aliases and class templates, consider handling the empty case through a separate specialization.

Also, do not assume that placing an invalid expression inside a branch that you do not expect to use will always prevent it from being checked during parsing or instantiation.

### **Confusing Pack Indexing with Array or Tuple Indexing**

The expression `args...[I]` selects an element from a function parameter pack. It does not provide access to the Ith element of an array, `std::array`, or `std::tuple`.

```cpp
template <std::size_t I, class... Args>
decltype(auto) from_pack(Args&&... args) {
    return args...[I];
}
```

To access an element of a tuple object, you must still use `std::get<I>(tuple)` or another appropriate mechanism.

Pack Indexing is a language feature for parameter packs, not a general-purpose indexing operator for objects.

### **Indexing Arbitrary Expressions**

The left-hand side of a Pack Indexing Expression must be an `id-expression` that names the pack. An arbitrary computational expression cannot be parenthesized and then indexed as a pack:

```cpp
template <std::size_t I, auto... Values>
inline constexpr auto selected = Values...[I] * 3;

// Invalid form:
// inline constexpr auto invalid = (Values * 3)...[I];
```

The correct approach is to select the pack element first and then perform the desired operation on it.

This restriction allows the compiler to identify the named pack and determine exactly which element must be selected.

### **Expecting a Runtime Index**

Pack Indexing is not designed for indices whose values are known only at runtime.

If the index is determined at runtime, use a runtime data structure such as an array, `std::array`, or `std::tuple` together with an appropriate dispatch mechanism.

Pack Indexing performs the selection during compilation.

### **Incorrectly Preserving References and Value Categories**

A function parameter name is an lvalue inside the function body. Consequently, directly returning `args...[I]` does not necessarily preserve the original argument's value category.

For generic wrappers, use `std::forward<Args...[I]>(args...[I])` and retain `decltype(auto)` as the return type when necessary.

### **Dependent Indices and Error Diagnostics**

When the index or pack length depends on a template parameter, the validity of the selection may only become known during instantiation.

Consequently, a generic declaration may initially be successfully parsed, while a particular specialization with an invalid index becomes ill-formed.

Error diagnosis depends on the context and the applicable substitution rules. An invalid pack index should not automatically be assumed to result in SFINAE.

## **Comparison with Previous Approaches**

### **Comparison with Recursive Templates**

Before C++26, extracting a type or value using a recursive approach required successive template specializations.

Pack Indexing expresses the same intention directly and requires less supporting library code.

For new code targeting C++26, Pack Indexing is generally more readable. However, libraries that must support older language standards will still need recursive techniques or abstractions compatible with those versions.

### **Comparison with std::tuple_element and std::get**

`std::tuple_element_t<I, Tuple>` extracts the type of the Ith element of a tuple type, while `std::get<I>(tuple)` accesses the Ith element of a tuple object.

Both are part of the Standard Library.

In contrast, `Ts...[I]` operates directly on a type pack, and `args...[I]` operates on a function parameter pack or expression pack.

These tools complement each other rather than serving as complete replacements.

- If the data is available as `class... Ts`, Pack Indexing is generally the more direct choice.
- If you have a `std::tuple` object, `std::get` is the natural tool for accessing its elements.
- If you only need the types of a tuple type, `std::tuple_element_t` remains an appropriate standard API.
- If you need to select multiple tuple elements at runtime, Pack Indexing alone is not sufficient.

### **Comparison of Compilation Costs**

One of the motivations behind `P2662R3` is reducing the complexity and cost of template metaprogramming.

Recursive approaches can generate multiple intermediate instantiations for large indices, whereas Pack Indexing is a direct language operation and does not depend on recursive library machinery.

However, this does not mean that every program using Pack Indexing will necessarily compile faster.

The final cost depends on the overall program structure, compiler implementation, number of specializations, and usage patterns.

The more definitive advantages are the direct expression of programmer intent and the elimination of much of the supporting code.

## **Design and Portability Considerations**

### **Standard Version Requirements**

Pack Indexing is a C++26 language feature.

Code using `Ts...[I]` or `args...[I]` requires a compiler operating in a language mode that supports C++26. Merely enabling an older language standard is not sufficient.

### **Compiler Implementation Status**

Practical support may vary between compiler versions, particularly while C++26 features are being implemented incrementally.

For portable libraries, test the exact GCC, Clang, and MSVC versions supported by the project in CI. Do not rely solely on the acceptance of options such as `-std=c++2c` or `/std:c++latest`.

### **Designing APIs for Empty Packs**

If an API uses Pack Indexing, its contract should clearly specify how empty packs are handled.

Three common approaches are:

- Constrain the API so that only non-empty packs are accepted.
- Provide a separate specialization for empty packs.
- Design overloads that never access a pack element in the empty case.

The appropriate choice depends on the API's semantics and expected behavior for empty packs.

The important requirement is that an indexed expression should only be formed in a context where its index is valid.

### **Choosing Between Packs and Tuples**

If the goal is simply to hold a runtime collection of values, using `std::tuple` or an appropriate container may provide a clearer design.

If the problem exists at the type-system or template-parameter level, Pack Indexing avoids unnecessarily converting a pack into a tuple.

## **Summary**

Pack Indexing in C++26 provides a direct language mechanism for selecting an element from a parameter pack.

Its two primary forms are:

- **Pack Indexing Expression**, which selects an expression.
- **Pack Indexing Specifier**, which selects a type.

The index must be a constant expression of type `std::size_t` and must fall within the range `[0, sizeof...(P))`.

This feature applies to type packs, non-type template parameter packs, function parameter packs, lambda init-capture packs, and structured binding packs. However, template template parameter packs should not be assumed to support direct indexing in C++26.

For developers working on generic libraries, the most important considerations are preserving exact types and qualifiers, understanding the difference between `decltype` with and without parentheses, using `std::forward` to preserve value categories, handling empty packs explicitly, and avoiding confusion between pack indexing and tuple or container access.

Pack Indexing does not replace every tuple or metaprogramming facility. Instead, it provides a more appropriate tool for the specific problem of selecting an element from a compile-time pack.

## **References and Standardization Proposals**

- Main proposal: [P2662R3 — Pack Indexing](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2662r3.pdf?utm_source=chatgpt.com)
- Design background and motivation: [P1858R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p1858r2.html?utm_source=chatgpt.com)
- Language reference and examples: [cppreference — Pack indexing](https://en.cppreference.com/w/cpp/language/pack_indexing?utm_source=chatgpt.com)
- Proposed extension for template-name packs: [P3670R1 — Pack Indexing for Template Names](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3670r1.pdf?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>