<div align="center">

[🇺🇸 English](./expansion-statements.md) | [🇮🇷 فارسی](../../fa/cpp26/expansion-statements.md)

</div>

---

# **Introduction to Expansion Statements in C++26**

## **Introduction**

One of the important features introduced in C++26 for professional C++ developers is a mechanism called **Expansion Statements**. It provides a way to repeat statements and generate code structures at compile time without requiring complex Template Metaprogramming patterns.

This feature introduces the new `template for` construct, which allows programmers to iterate over a collection of elements at compile time and generate an independent instance of a specified statement sequence for each element.

To understand why this feature matters, consider a common problem in earlier versions of C++.

Suppose we have a `std::tuple` containing several elements with different types, and we want to perform an operation on every element. Because Tuple elements may have different types, we cannot use an ordinary `for` loop to iterate over them: the loop variable must have a consistent type across all iterations.

In earlier C++ versions, several approaches were commonly used:

- Recursive Templates
- Fold Expressions
- `std::index_sequence` combined with Lambdas that have Template Parameters
- Libraries such as Boost.Hana
- Helper Functions and Variadic Templates

These techniques are still useful, but they can increase code complexity, make debugging more difficult, and increase compile-time costs in many situations.

Expansion Statements address this problem at the language level.

With this feature, we can write:

```cpp
#include <iostream>
#include <tuple>

int main() {
    auto values = std::tuple{42, 3.14, 'A'};

    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

In this example, the compiler generates an independent instance of the statement body for each Tuple element.

As a result, the type of `value` can differ in every expansion:

- In the first expansion, its type is `int`.
- In the second expansion, its type is `double`.
- In the third expansion, its type is `char`.

Unlike ordinary Runtime loops, the elements do not need to share the same type.

From a language-design perspective, this feature provides a form of Compile-time Code Generation directly within the language syntax.

## **The Position of Expansion Statements in the C++ Standard**

Expansion Statements were introduced through Proposal P1306, with the final revision presented in **P1306R5 – Expansion Statements**.

This proposal was adopted for the C++26 standard in 2025.

Another proposal, **P1789R3 – Library Support for Expansion Statements**, extended the standard library to improve integration with this feature.

These two proposals have different responsibilities:

| Proposal | Responsibility                                              |
| -------- | ----------------------------------------------------------- |
| P1306R5  | Introduces the `template for` syntax and its semantics      |
| P1789R3  | Adds Structured Binding support for `std::integer_sequence` |

An important distinction is that Expansion Statements are a language feature, whereas the changes introduced by P1789R3 belong to the standard library.

Therefore, using the core feature requires a compiler that supports Expansion Statements. Using the new `std::integer_sequence` functionality also requires a compatible standard library implementation.

## **The Core Concept of Expansion Statements**

### **Compile-Time Iteration vs. Runtime Iteration**

In an ordinary loop, such as `for`, the statements in the loop body are repeated at runtime.

For example:

```cpp
#include <iostream>

int main() {
    int values[] = {10, 20, 30};

    for (int value : values) {
        std::cout << value << '\n';
    }
}
```

In this example, we have a Runtime loop that executes three times when the program runs.

With an Expansion Statement, however, the compiler does not generate a Runtime loop. Instead, it expands the statement body once for each input element.

For example:

```cpp
#include <array>
#include <iostream>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (constexpr int value : values) {
        static_assert(value > 0);
        std::cout << value << '\n';
    }
}
```

In this example, three independent instances of the statements in the body are generated.

The important point is that `static_assert` is checked separately for each value.

In other words, Expansion Statements allow compile-time information to participate directly in the structure of the program's statements.

### **Differences from constexpr Loops**

A natural question is why we need `template for` when C++20 already provides `constexpr` loops.

`constexpr` loops allow a loop to execute during Constant Evaluation, but they do not inherently create an independent instance of the statements for every element.

For example:

```cpp
#include <array>

constexpr int calculate() {
    constexpr std::array values{1, 2, 3};

    int result = 0;

    for (int value : values) {
        result += value;
    }

    return result;
}

static_assert(calculate() == 6);
```

In this example, the loop is evaluated at compile time, but it remains a loop with a single consistent type for its `value` variable.

In contrast, an Expansion Statement creates an independent instantiation of its body for each element.

This distinction becomes important when we want to:

- Use the different types of individual elements.
- Create different Template Instantiations for each element.
- Use element-dependent `static_assert` expressions.
- Generate different declarations.
- Perform Reflection operations on class members.

Therefore, Expansion Statements are not replacements for `constexpr` loops. They solve a different problem.

## **The Syntax of template for**

### **General Syntax**

The basic structure of an Expansion Statement is:

```cpp
template for (
    init-statement
    for-range-declaration : expansion-initializer
) {
    // Repeated statement body
}
```

A simpler form looks like this:

```cpp
template for (auto element : collection) {
    // Repeated code
}
```

The components are:

| Component               | Description                                                 |
| ----------------------- | ----------------------------------------------------------- |
| `template for`          | Introduces the Expansion Statement                          |
| `init-statement`        | Optional initialization section                             |
| `for-range-declaration` | Declaration of the iteration variable or Structured Binding |
| `expansion-initializer` | Source of the expansion elements                            |
| `compound-statement`    | The repeated sequence of statements                         |

Unlike an ordinary `for` loop, the `init-statement` in this construct is optional and can contain a declaration or expression.

For example:

```cpp
#include <array>
#include <iostream>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (
        int offset = 5;
        constexpr int value : values
    ) {
        static_assert(value > 0);
        std::cout << value + offset << '\n';
    }
}
```

In this example, `offset` is declared in the outer scope of the Expansion Statement and is accessible in every expansion.

The important point is that the `init-statement` is processed once rather than being recreated for every expansion.

### **Using constexpr in the Declaration**

An important aspect of this syntax is the ability to use `constexpr` in the expansion variable declaration.

For example:

```cpp
#include <array>

int main() {
    constexpr std::array values{2, 4, 6};

    template for (constexpr int value : values) {
        static_assert(value % 2 == 0);
    }
}
```

In this example, each `value` variable is available as a Constant Expression.

This is particularly useful for:

- Using element values as Template Arguments.
- Using element values in `static_assert`.
- Generating declarations that depend on compile-time values.
- Working with Reflection.
- Performing Type-level and Value-level operations.

However, using `constexpr` does not mean that the collection itself can have arbitrary initialization or runtime-dependent state. The initialization and Constant Evaluation requirements of the expansion must also be satisfied.

### **Differences from Traditional Template Expansion**

C++ has supported Pack Expansion for a long time.

For example:

```cpp
template <typename... Types>
struct TypeList {};
```

A Pack can be expanded as follows:

```cpp
template <typename... Types>
using TupleType = std::tuple<Types...>;
```

This mechanism is useful for generating type lists, Function Arguments, and Template Arguments.

However, traditional Pack Expansion has several limitations:

- It can generally be used only in specific language contexts.
- It does not provide convenient syntax for generating independent statements.
- Performing different operations on individual elements often requires Fold Expressions or helper templates.

In contrast, `template for` allows an entire sequence of statements to be placed inside the expansion body.

For this reason, Expansion Statements should not be viewed merely as new syntax for traditional Pack Expansion. They are an independent mechanism for compile-time repetition of statements.

## **Types of Expansion Initializers**

One of the most important parts of P1306R5 is its support for three kinds of expansion sources.

These are:

- Expression Lists
- Compile-time Ranges
- Destructurable Objects

The compiler determines which type of expansion to perform based on the form and properties of the `expansion-initializer`.

### **Iterating Over an Expression List**

The first approach uses a brace-enclosed Expression List.

For example:

```cpp
#include <iostream>

template <typename... Types>
void print_values(Types... values) {
    template for (auto value : {values...}) {
        std::cout << value << '\n';
    }
}

int main() {
    print_values(10, 20, 30);
}
```

In this example:

```cpp
{values...}
```

is an Expression List used as the expansion initializer.

The compiler generates an independent expansion for each expression in the list.

An important detail is that an Expression List does not necessarily need to contain only a single Pack Expansion.

For example:

```cpp
template <typename... Types>
void process(Types... values) {
    template for (auto value : {0, values..., 100}) {
        process_value(value);
    }
}
```

In this example, the list contains three parts:

- The constant value `0`.
- The elements of the Pack.
- The constant value `100`.

Therefore, multiple expressions can be combined in a single Expansion Initializer.

This flexibility is one of the reasons the brace-enclosed list approach was selected in the final design of P1306.

### **Important Considerations About Different Types**

In the previous examples, all elements had compatible types.

However, brace-enclosed Initializer Lists have restrictions concerning the types of their elements.

For example, the following code is not necessarily valid:

```cpp
template <typename... Types>
void process(Types... values) {
    template for (auto value : {values...}) {
        process_value(value);
    }
}
```

If the Pack contains different, unrelated types that cannot be converted to a common type, the Expression List is not valid.

For example, a combination of `int`, `std::string`, and a custom type generally cannot be used as elements of a single `std::initializer_list` with a common element type.

For iterating over a Heterogeneous Pack, a Tuple or another suitable mechanism is a better choice.

This distinction is important: support for Heterogeneous Expansion does not mean that every brace-enclosed list can contain unrelated element types.

### **Iterating Over Compile-Time Ranges**

The second type of expansion uses a Range as its input.

For example:

```cpp
#include <array>
#include <iostream>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (constexpr int value : values) {
        static_assert(value > 0);
        std::cout << value << '\n';
    }
}
```

In this case, the compiler receives the Range and determines its number of elements at compile time.

According to P1306R5, an Expression used for an Iterating Expansion must satisfy specific requirements.

These include:

- Having valid `begin` and `end` operations.
- Supporting the Range-based For pattern used by the construct.
- Being a valid Constant Expression.
- Having a number of elements that can be determined during Constant Evaluation.

The important point is that making the loop variable `constexpr` is not sufficient. The Range itself must also satisfy the requirements for expansion.

Furthermore, unbounded Ranges and Ranges whose sizes cannot be determined at compile time are unsuitable for this type of expansion.

### **Differences from std::ranges::range**

It is important to distinguish between the `std::ranges::range` concept and the requirements for an Expansion Iterable.

The `std::ranges::range` concept, introduced in C++20, requires a type to support valid `begin` and `end` operations.

However, an Expansion Statement requires more than ordinary iterability: the compiler must also be able to determine the number of elements at compile time.

Therefore, not every valid C++20 Range is necessarily suitable as an Expansion Statement source.

For example, a Range based on runtime input whose number of elements is obtained from a file or network generally cannot be used as an expansion source.

### **Iterating Over Tuple-like Objects**

The third type of expansion supports Objects that can be used with Structured Bindings.

This is one of the most important applications of Expansion Statements.

For example:

```cpp
#include <iostream>
#include <tuple>

int main() {
    auto values = std::tuple{42, 3.14, 'A'};

    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

In this example, the Tuple contains three elements with different types.

The compiler uses the Structured Binding Protocol to extract the Tuple elements and generate an independent expansion for each one.

This mechanism is not limited to `std::tuple`.

The following types can also belong to this category:

- `std::pair`
- `std::array`
- C-style Arrays
- Structs that support Structured Binding
- Custom types with a valid Tuple Protocol

For example, a simple Struct can also be used:

```cpp
#include <iostream>

struct User {
    int id;
    double score;
    bool active;
};

int main() {
    User user{100, 95.5, true};

    template for (auto value : user) {
        std::cout << value << '\n';
    }
}
```

In this example, the three Struct members are expanded independently.

The important point is that the Structured Binding rules in C++ still determine whether a type supports Destructuring.

### **Range Precedence Over Tuple Interpretation**

According to the design of P1306R5, if a type can be interpreted both as a Range and as a Tuple-like Object, Range interpretation takes precedence.

This decision avoids ambiguity for types that support both iteration and Structured Binding.

For example, a `std::ranges::subrange` can be interpreted in two ways:

- As a Range containing the elements between two Iterators.
- As an Object that can be used with Structured Binding to access two Iterators.

In such cases, Range interpretation is selected.

If Structured Binding is required instead of Range iteration, the Object can first be converted into the desired components.

For example:

```cpp
template <typename T>
constexpr auto into_tuple(T const& value) {
    auto [...parts] = value;
    return std::tie(parts...);
}
```

In this example, Structured Binding Packs, introduced in C++26, are used to extract the components of the Object.

## **Expansion Behavior and Declaration Semantics**

### **Generating Independent Statement Instances**

The most important property of Expansion Statements is that each expansion creates an independent instantiation of the statement body.

For example:

```cpp
#include <tuple>

int main() {
    auto values = std::tuple{10, 3.14, 'A'};

    template for (auto value : values) {
        using ValueType = decltype(value);

        static_assert(sizeof(ValueType) > 0);
    }
}
```

Conceptually, the compiler generates three versions of the body.

The first version uses `int`, the second uses `double`, and the third uses `char`.

As a result, each expansion can perform different type-dependent operations.

This is one of the fundamental differences between Expansion Statements and Runtime Iteration.

### **Scope Behavior Within Expansions**

Each expansion has its own scope.

For example:

```cpp
#include <array>

int main() {
    constexpr std::array values{1, 2, 3};

    template for (int value : values) {
        int result = value * 2;
        process(result);
    }
}
```

In this example, the `result` variable is declared in an independent scope for each expansion.

Therefore, identical declarations in different expansions do not conflict with one another.

Conceptually, the structure is similar to the following:

```cpp
{
    {
        int value = 1;
        int result = value * 2;
        process(result);
    }

    {
        int value = 2;
        int result = value * 2;
        process(result);
    }

    {
        int value = 3;
        int result = value * 2;
        process(result);
    }
}
```

However, this code is only a conceptual representation of Expansion behavior and is not a formal substitute for all of its semantic rules.

### **Scope of the Expansion Variable**

A variable declared in `for-range-declaration` is accessible only inside the body of its corresponding expansion.

For example:

```cpp
#include <array>

int main() {
    constexpr std::array values{10, 20, 30};

    template for (auto value : values) {
        process(value);
    }

    // value is not accessible here
}
```

In this example, the `value` variable does not exist in the enclosing scope after the Expansion Statement.

### **Behavior of init-statement**

The `init-statement` is outside the individual scopes of the expansions.

For example:

```cpp
#include <array>

int main() {
    constexpr std::array values{1, 2, 3};

    template for (
        int total = 0;
        int value : values
    ) {
        total += value;
        process(total);
    }
}
```

In this example, `total` is shared across the expansions and is not redeclared for each one, unlike `value`.

It is important to remember that this declaration still follows ordinary runtime behavior. An Expansion Statement does not automatically move all operations in its body to compile time.

### **Generating Type-dependent Declarations**

One important application of Expansion Statements is declaring different types in each expansion.

For example:

```cpp
#include <tuple>

template <typename... Types>
struct TypeContainer {
    std::tuple<Types...> values;

    void process() {
        template for (auto value : values) {
            using CurrentType = decltype(value);

            process_type<CurrentType>();
        }
    }
};
```

In this example, `CurrentType` is defined with a different type in each expansion.

Because every expansion has its own scope, using the same alias name does not cause a naming conflict.

### **Declaration Restrictions**

Despite the flexibility of Expansion Statements, not every kind of declaration can be placed in `for-range-declaration` without restrictions.

For example, the declaration must follow the syntax rules defined for the construct.

Additionally, defining a Class or Enumeration directly in the `decl-specifier-seq` of `for-range-declaration` is not permitted.

However, a Class or other required type can be declared inside the expansion body, provided that the remaining language rules are satisfied.

## **Interaction with Structured Bindings and Parameter Packs**

### **Introducing Structured Binding Packs**

One related C++26 feature is the ability to introduce Packs through Structured Bindings.

This capability was developed through Proposal P1061.

For example:

```cpp
#include <tuple>

int main() {
    auto values = std::tuple{10, 20, 30};

    auto [...elements] = values;
}
```

In this example, instead of declaring several independent variables, we create a Pack named `elements`.

This Pack can be used by other Template mechanisms, including Fold Expressions and Pack Expansion.

For example:

```cpp
#include <tuple>

template <typename... Types>
constexpr auto sum(const Types&... values) {
    return (values + ...);
}

int main() {
    constexpr auto values = std::tuple{10, 20, 30};

    constexpr auto [...elements] = values;

    static_assert(sum(elements...) == 60);
}
```

In this example:

- The Structured Binding Pack extracts the Tuple elements.
- The `...` operator expands the Pack into function arguments.
- The Fold Expression calculates the sum of the values.

This capability reduces the need for Lambda expressions with Template Parameters in many traditional patterns.

### **Differences Between Structured Binding Packs and Expansion Statements**

These two features are related, but they serve different purposes.

| Feature                            | Structured Binding Pack                      | Expansion Statement     |
| ---------------------------------- | -------------------------------------------- | ----------------------- |
| Purpose                            | Creates a Parameter Pack                     | Repeats statements      |
| Primary result                     | A Pack                                       | A set of instantiations |
| Works with Fold Expressions        | Yes                                          | Not its primary purpose |
| Generates independent declarations | Through Packs and other expansion mechanisms | Yes                     |
| Requires a Loop Body               | No                                           | Yes                     |

In practice, Structured Binding Packs can produce the Pack required by Fold Expressions, whereas `template for` is suitable for performing a sequence of independent operations on individual elements.

### **Using Packs and template for Together**

These two features can be used together.

For example:

```cpp
#include <tuple>

template <typename... Types>
void process_all(const Types&... values) {
    auto tuple = std::tie(values...);

    template for (auto value : tuple) {
        process(value);
    }
}
```

In this example, a Tuple is first constructed from the Pack elements, and then an Expansion Statement iterates over its elements.

This approach is suitable for many Heterogeneous operations.

## **Interaction with std::integer_sequence**

### **Introducing std::integer_sequence**

One of the important applications of `std::integer_sequence`, introduced in C++11, has been generating numeric Sequences at compile time.

This type is commonly used to generate indices required by Template Metaprogramming.

For example:

```cpp
#include <utility>

template <std::size_t... Indices>
void process_indices(std::index_sequence<Indices...>) {
    ((process_index<Indices>()), ...);
}

int main() {
    process_indices(std::make_index_sequence<5>{});
}
```

In this example, `std::make_index_sequence` generates a Sequence containing the numbers zero through four.

This pattern is widely used, but it requires defining a Function Template or Lambda to receive the Pack.

Proposal P1789R3 addresses much of this limitation.

### **Changes Introduced by P1789R3**

The primary goal of P1789R3 is to make `std::integer_sequence` support the Structured Binding Protocol.

To achieve this, the following standard library components are added or adapted:

- Support through `std::tuple_size`
- Support through `std::tuple_element`
- Appropriate `get<Index>()` overloads

As a result, `std::integer_sequence` can be used like a Tuple of numeric values in Structured Bindings.

### **Using std::index_sequence with template for**

One important application of this change is directly iterating over indices.

For example:

```cpp
#include <utility>
#include <iostream>

int main() {
    template for (
        constexpr std::size_t index :
        std::make_index_sequence<5>{}
    ) {
        std::cout << index << '\n';
    }
}
```

In this example, the following values are independently expanded:

```plaintext
0
1
2
3
4
```

The important point is that we no longer need to define a Lambda with a Template Parameter Pack.

### **Using Structured Binding Packs with integer_sequence**

Another approach is to extract the Sequence values directly as a Pack:

```cpp
#include <utility>

int main() {
    constexpr auto [...indices] =
        std::make_index_sequence<5>();

    static_assert(sizeof...(indices) == 5);

    auto values = {indices...};
}
```

In this example, `indices` is a Pack of compile-time values.

It can therefore be used with Fold Expressions, Pack Expansion, and Template Arguments.

### **Iterating Over Multiple Sequences Simultaneously**

One important limitation of `template for` is that it does not directly provide an index corresponding to each element when iterating over multiple Sequences in parallel.

Suppose we have two Tuples and want to compare their corresponding elements.

In such cases, `std::index_sequence` provides a suitable solution.

With the support introduced by P1789R3, we can write:

```cpp
#include <tuple>
#include <utility>

template <typename... LeftTypes, typename... RightTypes>
constexpr bool equal(
    const std::tuple<LeftTypes...>& left,
    const std::tuple<RightTypes...>& right
) {
    static_assert(sizeof...(LeftTypes) == sizeof...(RightTypes));

    template for (
        constexpr std::size_t index :
        std::make_index_sequence<sizeof...(LeftTypes)>{}
    ) {
        if (std::get<index>(left) != std::get<index>(right)) {
            return false;
        }
    }

    return true;
}
```

In this example, each index is available as a compile-time value, allowing access to corresponding elements in both Tuples.

This approach is useful for comparison, Copy, Move, and similar operations on Tuples.

### **Replacing the Traditional Lambda Template Pattern**

Before C++26, one common approach to generating Packs of indices was using Lambdas with Template Parameters.

For example:

```cpp
#include <utility>

template <std::size_t Count>
void process() {
    []<std::size_t... Indices>(
        std::index_sequence<Indices...>
    ) {
        ((process_index<Indices>()), ...);
    }(std::make_index_sequence<Count>{});
}
```

In C++26, Structured Binding Packs can replace this pattern in many situations:

```cpp
#include <utility>

template <std::size_t Count>
void process() {
    constexpr auto [...indices] =
        std::make_index_sequence<Count>();

    (process_index<indices>(), ...);
}
```

The advantage is that we no longer need to define an additional Lambda or introduce another Function Scope.

However, these approaches do not provide exactly the same capabilities. The appropriate choice depends on the operation being implemented.

## **Interaction with Static Reflection**

### **Introducing Static Reflection in C++26**

One of the most important reasons Expansion Statements matter is their direct interaction with Static Reflection.

Static Reflection allows programmers to inspect information about types, class members, functions, and other language entities at compile time.

The primary proposal for this capability is P2996.

In this mechanism, Reflection Information is represented using `std::meta::info`.

For example:

```cpp
#include <meta>

struct User {
    int id;
    double score;
    bool active;
};

constexpr auto user_info = ^^User;
```

In this example, the `^^` operator creates a Reflection of the specified type.

Reflection APIs can then be used to retrieve information about the members of a type.

One important application is generating repetitive operations for the members of a Class.

### **Iterating Over Struct Members**

Suppose we have a Struct containing several different members and want to print the name and value of each member.

With traditional approaches, we would generally need to implement this operation manually for every member.

Reflection and Expansion Statements allow us to use the following pattern instead:

```cpp
#include <meta>
#include <iostream>

struct User {
    int id;
    double score;
    bool active;
};

template <typename T>
void print_members(const T& object) {
    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        std::cout
            << identifier_of(member)
            << '\n';
    }
}

int main() {
    User user{100, 95.5, true};

    print_members(user);
}
```

The steps in this example are:

- The `^^T` operator produces Reflection information for the type.
- `nonstatic_data_members_of` retrieves the non-static members of the class.
- `define_static_array` converts the result into a Static Array suitable for expansion.
- `template for` iterates over the available Reflection values.
- `identifier_of` retrieves the name of each member.

The Reflection API names and signatures must match the final standard version and the implementation of the standard library being used.

Also note that `std::meta::access_context` and the Reflection APIs are part of the new Reflection facilities. They should not be confused with older standard APIs.

### **Why define_static_array Matters**

One important technical detail in P1306R5 is the limitation concerning Non-transient constexpr Allocation.

Some Reflection APIs, such as those that retrieve class members, produce results in the form of dynamically sized containers.

Using such a result directly in an Expansion Statement may fail to satisfy the Constant Expression requirements of the expansion.

For this reason, the Reflection patterns discussed in P1306R5 use `define_static_array`.

This function allows Reflection results to be converted into a suitable Static Array.

Therefore, the following pattern is important:

```cpp
template for (
    constexpr auto member :
    define_static_array(reflection_results)
) {
    process_member(member);
}
```

This is an important consideration when working with Reflection in C++26.

### **Generating Operations for Different Types**

Reflection makes it possible to inspect different types.

Expansion Statements, in turn, allow us to generate operations that depend on each Reflection value.

For example, Reflection information for different types can be converted back into actual types:

```cpp
#include <meta>

template <typename... Types>
void process_types() {
    template for (constexpr auto reflection : {^^Types...}) {
        using CurrentType = [:reflection:];

        process_type<CurrentType>();
    }
}
```

In this example:

- `^^Types...` generates Reflection information for each type.
- `template for` iterates over the Reflection values.
- The Splicer syntax `[:reflection:]` converts each Reflection into the corresponding language entity.
- The `CurrentType` alias has a different type in each expansion.

This approach is a suitable replacement for some complex Template Metaprogramming patterns.

## **Comparison with Fold Expressions**

### **Conceptual Differences**

Fold Expressions were introduced in C++17 and are an important tool for performing operations on Parameter Packs.

For example:

```cpp
template <typename... Values>
constexpr auto sum(Values... values) {
    return (values + ...);
}
```

This function combines all Pack elements using the `+` operator.

Fold Expressions are particularly suitable for operations with a well-defined, repetitive structure.

However, they cannot address every use case supported by Expansion Statements.

For example, if we want to execute multiple independent statements for every element, a Fold Expression generally requires helper structures.

### **Comparing the Approaches**

Suppose we want to call a specific function for every element in a Pack.

Using a Fold Expression:

```cpp
template <typename... Types>
void process_all(Types... values) {
    (process(values), ...);
}
```

Using an Expansion Statement:

```cpp
template <typename... Types>
void process_all(Types... values) {
    template for (auto value : {values...}) {
        process(value);
    }
}
```

In this example, both approaches serve a similar purpose.

However, their differences become clearer in the following example:

```cpp
template <typename... Types>
void process_all(Types... values) {
    template for (auto value : {values...}) {
        using CurrentType = decltype(value);

        if constexpr (std::is_integral_v<CurrentType>) {
            process_integer(value);
        } else {
            process_other(value);
        }
    }
}
```

In this example, different operations are performed for each element.

The same logic can be implemented with a Fold Expression, but it would generally require a Lambda or additional helper structures.

### **When Fold Expressions Are More Appropriate**

Fold Expressions are generally preferable when:

- The primary goal is to combine values.
- The operation on the Pack is simple.
- There is no need to declare multiple independent entities.
- We want to calculate a result such as a sum, AND, or OR.
- We want to convert a Pack into a Function Call or Expression.

For example:

```cpp
template <typename... Values>
constexpr bool all_positive(Values... values) {
    return ((values > 0) && ...);
}
```

A Fold Expression is much more readable than an Expansion Statement for this example.

### **When Expansion Statements Are More Appropriate**

Use `template for` when:

- The body contains multiple statements.
- The type of each element matters.
- Independent declarations are required for individual elements.
- Reflection operations are involved.
- `if constexpr` is needed for each element.
- Complex structures need to be expressed without additional helper Lambdas.

Therefore, Fold Expressions and Expansion Statements are complementary tools rather than absolute replacements for one another.

## **Comparison with if constexpr**

The `if constexpr` feature was introduced in C++17 and allows compile-time elimination of branches that are not needed.

For example:

```cpp
#include <type_traits>

template <typename T>
void process(T value) {
    if constexpr (std::is_integral_v<T>) {
        process_integer(value);
    } else {
        process_other(value);
    }
}
```

In this example, the compiler instantiates only the appropriate branch based on the type of `T`.

However, `if constexpr` alone does not provide a mechanism for iterating over a Parameter Pack or Tuple.

In contrast, combining `template for` with `if constexpr` makes it possible to process different types much more easily.

```cpp
#include <type_traits>
#include <tuple>

template <typename... Types>
void process_all(Types... values) {
    auto tuple = std::tuple{values...};

    template for (auto value : tuple) {
        using CurrentType = decltype(value);

        if constexpr (std::is_integral_v<CurrentType>) {
            process_integer(value);
        } else {
            process_other(value);
        }
    }
}
```

In this structure:

- `template for` expands the elements.
- `if constexpr` selects the appropriate branch for each element.
- Each element can have a different type.

This combination is particularly useful for implementing Generic Algorithms.

## **Comparison with Recursive Templates**

### **Traditional Recursive Template Approach**

Before Expansion Statements, one common way to iterate over compile-time elements was through Recursive Templates.

For example:

```cpp
#include <tuple>
#include <utility>
#include <iostream>

template <std::size_t Index = 0, typename... Types>
void print_tuple(const std::tuple<Types...>& values) {
    if constexpr (Index < sizeof...(Types)) {
        std::cout << std::get<Index>(values) << '\n';

        print_tuple<Index + 1>(values);
    }
}
```

In this approach, a new function instantiation is created for each index.

This technique is completely valid and is still used in many C++ libraries.

However, it has some disadvantages:

- It requires defining a Recursive Function.
- It increases the number of Template Instantiations.
- It can make compiler Error Messages more complicated.
- It can make code harder to maintain.
- It may increase Template Instantiation depth in some patterns.

### **Replacing Recursion with Expansion Statements**

The same example can be written more simply:

```cpp
#include <tuple>
#include <iostream>

template <typename... Types>
void print_tuple(const std::tuple<Types...>& values) {
    template for (auto value : values) {
        std::cout << value << '\n';
    }
}
```

This approach eliminates the need for Recursive Templates.

However, it would be incorrect to conclude that Expansion Statements are always faster to compile than Recursive Templates.

Actual compile-time costs depend on the complexity of the body, the number of elements, the operations involved, and the quality of the compiler implementation.

## **Practical Applications of Expansion Statements**

### **Generating Repetitive Operations for Class Members**

One important application is generating repetitive operations for class members.

Suppose a Class contains several members and we want to reset all of them to their default values.

With traditional techniques, we would need to assign every member manually.

With Reflection, we can automate this operation.

For example:

```cpp
#include <meta>

struct Settings {
    int timeout = 0;
    double threshold = 0.0;
    bool enabled = false;
};

template <typename T>
void reset_members(T& object) {
    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        object.[:member:] = {};
    }
}
```

In this example, an independent Assignment is generated for every non-static member.

This pattern is useful for:

- Resetting State
- Copying members
- Comparing members
- Initialization
- Generating Debug operations
- Implementing Generic operations on Structs

However, this example is a general pattern. A production implementation should also consider Access Control, Const Members, Reference Members, and whether each member type supports Assignment.

### **Implementing a Serializer**

One of the most interesting applications of Reflection and Expansion Statements is generating Serializers.

Suppose we have the following Struct:

```cpp
struct User {
    int id;
    double score;
    bool active;
};
```

We want to serialize all its members into a particular format.

With traditional approaches, we would need to implement Serialization separately for every member.

With Reflection, however, we can retrieve the class members and generate an independent Serialization operation for each one.

The general pattern looks like this:

```cpp
#include <meta>
#include <string>

template <typename T>
std::string serialize(const T& object) {
    std::string result = "{";

    bool first = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (!first) {
            result += ",";
        }

        first = false;

        result += "\"";
        result += identifier_of(member);
        result += "\":";

        result += serialize_value(object.[:member:]);
    }

    result += "}";

    return result;
}
```

This example illustrates a conceptual Serializer structure and assumes that `serialize_value` has been implemented for the required types.

A production Serializer must also handle:

- String Escaping
- Encoding
- Nested Objects
- Arrays
- Optional Values
- Null Values
- Circular References
- Error Handling
- Custom Serialization Rules

Furthermore, internal Class member names should not always be used directly as output field names, because the Wire Format naming convention may be independent of internal member naming.

### **Implementing a Formatter**

Another suitable application is generating Formatters for custom types.

Suppose we want to display the members of a Struct for debugging purposes.

Reflection and Expansion Statements allow us to generate the formatting operation automatically.

```cpp
#include <meta>
#include <format>
#include <string>

template <typename T>
std::string debug_format(const T& object) {
    std::string result = "{";

    bool first = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (!first) {
            result += ", ";
        }

        first = false;

        result += std::format(
            "{} = {}",
            identifier_of(member),
            object.[:member:]
        );
    }

    result += "}";

    return result;
}
```

In this example, an independent formatting operation is generated for each member.

This pattern is suitable for building Debugging, Logging, and Diagnostic tools.

### **Implementing Validators**

Another important application is validating the members of a type.

Suppose a Struct contains several values, and we want to validate all its members.

Expansion Statements allow us to generate an independent Validation operation for each member.

```cpp
#include <meta>

template <typename T>
bool validate(const T& object) {
    bool valid = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (!validate_value(object.[:member:])) {
            valid = false;
        }
    }

    return valid;
}
```

In this example, `validate_value` must be defined for the required types.

This pattern is useful for:

- Configuration Validation
- API Input Validation
- Structured Data Validation
- Invariant Checking
- Generating Validation Code

### **Generating Copy and Compare Operations**

In some systems, every member of an Object must be compared or copied from another Object.

Expansion Statements make these operations easier to implement.

For example, using Reflection, we can develop a pattern for comparing members:

```cpp
#include <meta>

template <typename T>
bool equal_members(const T& left, const T& right) {
    bool equal = true;

    template for (
        constexpr auto member :
        define_static_array(
            nonstatic_data_members_of(
                ^^T,
                std::meta::access_context::unchecked()
            )
        )
    ) {
        if (left.[:member:] != right.[:member:]) {
            equal = false;
        }
    }

    return equal;
}
```

However, a real Comparison implementation must also account for the comparison policy, Base Classes, Member Access, and types that cannot be compared.

## **Control Flow in Expansion Statements**

### **Using break**

In Expansion Statements, `break` does not mean that the Code Generation process stops.

Instead, it transfers control to the point immediately following the last expansion.

For example:

```cpp
#include <tuple>

void process(const auto& values) {
    template for (auto value : values) {
        if (should_stop(value)) {
            break;
        }

        process_value(value);
    }
}
```

In this example, all expansions are generated at compile time, but at runtime execution may stop when `break` is reached.

Therefore, `break` does not mean that subsequent expansions are eliminated during compilation.

### **Using continue**

The `continue` statement is also supported in Expansion Statements.

It skips the remaining statements in the current expansion body and proceeds to the next expansion.

```cpp
#include <tuple>

void process(const auto& values) {
    template for (auto value : values) {
        if (!is_valid(value)) {
            continue;
        }

        process_value(value);
    }
}
```

In this example, if an element is invalid, the remaining operations for that element are skipped.

Note that `continue` is also a Runtime control-flow statement, not an instruction to prevent code generation at compile time.

### **Differences from if constexpr**

It is important to distinguish between `continue` and `if constexpr`.

- `continue` stops execution of the current expansion at runtime.
- `if constexpr` can eliminate a branch during compile-time instantiation.

For example:

```cpp
#include <type_traits>

template <typename... Types>
void process(const Types&... values) {
    auto tuple = std::tie(values...);

    template for (auto value : tuple) {
        using CurrentType = decltype(value);

        if constexpr (std::is_integral_v<CurrentType>) {
            process_integer(value);
        } else {
            process_other(value);
        }
    }
}
```

In this example, branch selection is based on the type of each expansion.

Therefore, when the goal is compile-time elimination of a branch, `if constexpr` is the appropriate tool.

## **Limitations and Important Considerations**

### **Limitations on the Number of Expansion Elements**

One of the primary requirements of Expansion Statements is that the number of input elements must be determinable at compile time.

Consequently, an ordinary Container whose size is known only at runtime cannot be used directly as an expansion source.

For example:

```cpp
#include <vector>

void process(std::vector<int>& values) {
    // This is not a valid compile-time expansion source
    // because the range size is not a constant expression.
}
```

The fact that a `std::vector` exists does not make it suitable for Expansion.

Even if the Vector elements have known values at compile time, the expansion must still satisfy all Constant Expression and Lifetime requirements.

### **Constant Evaluation Restrictions**

For Range-based expansions, the compiler must be able to determine the number of elements at compile time.

Consequently, the following conditions can make an expansion ill-formed:

- The Range cannot be evaluated as a Constant Expression.
- The number of elements cannot be determined.
- `begin` or `end` is invalid.
- The operations required to determine the size are invalid.
- An operation required during Constant Evaluation is not permitted.

These restrictions are important considerations in the design of P1306R5.

### **Restrictions on Heterogeneous Expression Lists**

As explained earlier, Expression Lists based on brace-enclosed Initializer Lists must satisfy the language rules for Type Deduction and element conversions.

Therefore, we should not expect to place arbitrary collections of unrelated types directly into `{values...}`.

For Heterogeneous iteration, Tuple-like types are generally a better choice.

### **No Direct Type-Pack Iteration**

P1306R5 does not define direct syntax for iterating over a Pack of types in the following form:

```cpp
template <typename... Types>
void process() {
    // Illustrative only: not valid expansion syntax
    // template for (typename T : {Types...}) {
    //     process_type<T>();
    // }
}
```

The reason is that `template for` is designed for expansion over expressions.

Reflection can be used to iterate over types instead.

```cpp
#include <meta>

template <typename... Types>
void process() {
    template for (constexpr auto reflection : {^^Types...}) {
        using CurrentType = [:reflection:];

        process_type<CurrentType>();
    }
}
```

In this approach, the types are first converted into Reflection Values, and each Reflection is then converted back into its corresponding type.

### **Restrictions on Expanding Reflection Containers**

An important consideration is the limitation on directly using certain Reflection results.

For example, a Reflection function may produce a dynamically sized Container such as `std::vector`.

If the result cannot be converted into a suitable Constant Expression for Expansion, the code will be invalid.

In such situations, `define_static_array` can provide an appropriate solution.

Therefore, when designing Reflection-based tools, the Container type and Constant Evaluation requirements must be considered carefully.

### **Label Restrictions**

According to P1306R5, defining an Identifier Label inside an Expansion Statement is restricted.

More specifically, an Identifier Label must not be enclosed by an Expansion Statement.

This restriction exists because of the complexity of generating repeated labels and the associated Control Flow issues.

Therefore, Expansion Statements should not be used to generate multiple labels with the same name.

### **Error Handling and Error Messages**

In Expansion Statements, every expansion is an independent instantiation of the body.

As a result, if an operation is invalid for one of the elements, a compilation error may occur when the corresponding expansion is instantiated.

For example:

```cpp
#include <tuple>

template <typename... Types>
void process(const std::tuple<Types...>& values) {
    template for (auto value : values) {
        process_value(value);
    }
}
```

If `process_value` cannot be called for one of the Tuple element types, the instantiation corresponding to that expansion will fail.

The following mechanisms can be used to manage this situation more effectively:

- Concepts
- Constraints
- `if constexpr`
- `requires` Expressions
- `static_assert`

For example:

```cpp
#include <concepts>
#include <tuple>

template <typename T>
concept Processable = requires(T value) {
    process_value(value);
};

template <typename... Types>
void process(const std::tuple<Types...>& values) {
    template for (auto value : values) {
        if constexpr (Processable<decltype(value)>) {
            process_value(value);
        }
    }
}
```

In this example, only types satisfying the Concept are processed by the valid branch.

### **Compile-Time Costs**

Although Expansion Statements can reduce the number of helper Templates, they do not eliminate compile-time costs.

The compiler must generate an independent instantiation of the body for every element.

Therefore, if a Tuple contains 1,000 elements, the compiler may generate 1,000 versions of the statement sequence.

Compile-time costs depend on several factors:

- Number of expansion elements
- Complexity of the statement body
- Number of nested Template Instantiations
- Amount of Reflection usage
- Complexity of the types
- Number of compile-time branches
- Amount of generated code

Consequently, using Expansion Statements for very large Sequences can introduce significant compile-time overhead.

### **Effects on Code Size**

Each expansion may result in independent Machine Code.

If the expansion body contains complex operations, the size of the resulting Binary may increase.

However, the compiler may simplify or eliminate some generated code through optimizations such as Inlining, Constant Folding, and Dead Code Elimination.

We should not assume that every expansion necessarily becomes independent Machine Code or that the compiler can always transform the result into a Runtime loop.

From a design perspective, a balance must be maintained between the benefits of Compile-time Specialization and the potential cost of increased Code Size.

## **Design Guidelines and Best Practices**

### **Choosing the Appropriate Tool**

When choosing between Expansion Statements and other language features, it is useful to identify the primary goal of the operation.

| Requirement                             | Recommended Tool            |
| --------------------------------------- | --------------------------- |
| Calculating the sum of elements         | Fold Expression             |
| Performing a simple operation on a Pack | Fold Expression             |
| Iterating over a Heterogeneous Tuple    | `template for`              |
| Generating independent declarations     | `template for`              |
| Compile-time type selection             | `if constexpr`              |
| Iterating over Reflection Results       | `template for`              |
| Generating a Pack of indices            | Structured Binding Pack     |
| Working with numeric Sequences          | `std::index_sequence`       |
| Iterating over a Runtime Container      | Range-based `for`           |
| Compile-time calculations               | `constexpr` and `consteval` |

### **Avoiding Unnecessary Expansions**

If the goal is simply to calculate a value, a Fold Expression is generally more readable.

For example, to calculate the sum of a Pack, prefer:

```cpp
template <typename... Values>
constexpr auto sum(Values... values) {
    return (values + ...);
}
```

rather than creating an Expansion Statement with additional helper variables.

### **Using Concepts to Constrain Types**

In Generic APIs, it is preferable to express type requirements using Concepts.

This allows invalid type combinations to be rejected earlier and can produce more appropriate compiler diagnostics.

### **Considering Value Categories**

When iterating over Tuple-like Objects, attention must be paid to the Value Categories of the elements.

In Tuple expansion, the Structured Binding rules and Reference behavior determine how each element is made available to the body.

For example, using `auto`, `auto&`, and `auto&&` can produce different behavior.

If the goal is to modify Tuple elements, an appropriate Reference declaration is essential.

```cpp
#include <tuple>

int main() {
    auto values = std::tuple{10, 20, 30};

    template for (auto& value : values) {
        value *= 2;
    }
}
```

In this example, modifications are applied directly to the Tuple elements.

However, using `auto value` creates a separate variable initialized from the element value, so modifying it does not necessarily modify the original element.

### **Considering Reflection APIs**

When developing Reflection-based tools, we should not process every Class member without considering access policies and type-related restrictions.

The following cases should be considered during final design:

- Static Members
- Private Members
- Reference Members
- Const Members
- Members with non-Serializable types
- Members with Custom Attributes
- Base Classes
- Members with Custom Validation Rules

It is preferable to design Reflection and Expansion Statements as an Infrastructure layer so that the application's main logic does not become dependent on the details of Code Generation.

## **Compiler Support Status**

Because Expansion Statements are a new C++26 feature, compiler and standard library support must be evaluated separately.

Simply using the `-std=c++26` or `-std=c++2c` option does not guarantee complete support for every feature introduced by the standard.

The following aspects should be considered when checking support:

- Compiler version
- Level of P1306R5 implementation
- Structured Binding Pack support
- P1789R3 support in the Standard Library
- Reflection support
- Compatibility of standard headers

### **Checking the Feature Test Macro**

The following macro is introduced for detecting support for Expansion Statements:

```cpp
__cpp_expansion_statements
```

This macro is introduced in Proposal P1306R5.

The value specified in the proposal is `2025XXL`, and the final value should be checked against the relevant Working Draft and compiler implementation.

The following structure can be used to check support:

```cpp
#ifndef __cpp_expansion_statements
#error "Expansion Statements are not supported"
#endif
```

Additionally, the Feature Test Macro associated with `std::integer_sequence` must be checked for the P1789R3 library functionality.

An important point is that supporting Expansion Statements does not necessarily imply support for Reflection or all the other changes introduced in the new standard library.

For checking implementation status, the following resources are useful:

- [C++26 Compiler Support Table](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [GCC C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang C++ Standards Support](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)

## **Key Proposals**

### **Introduction to P1306R5**

P1306R5, titled *Expansion Statements*, presents the final design of the `template for` feature.

Its primary goal is to provide a standardized mechanism for compile-time repetition of statements.

The most important features of this proposal include:

- Introduction of the new `template for` syntax
- Support for Expression Lists
- Support for Compile-time Ranges
- Support for Tuple-like Objects
- Independent scope for each expansion
- Support for `break` and `continue`
- Definition of Instantiation and Template Semantics
- Interaction with Static Reflection

Revision R5 was published on June 20, 2025, and submitted for Core Working Group review.

Proposal:

[P1306R5 – Expansion Statements](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1306r5.html?utm_source=chatgpt.com)

### **Introduction to P1789R3**

P1789R3, titled *Library Support for Expansion Statements*, specifies the changes required in the standard library to improve integration with the new C++26 capabilities.

Its primary focus is `std::integer_sequence`.

Before this proposal, `std::integer_sequence` was a suitable type for generating numeric Sequences at compile time, but it did not support the Structured Binding Protocol.

P1789R3 addresses this limitation by adding support for:

- `std::tuple_size`
- `std::tuple_element`
- `get<Index>()`

As a result, `std::integer_sequence` can be used as an input to Structured Bindings and Expansion Statements.

This proposal was adopted for C++26 at the 2025 Kona meeting.

Proposal:

[P1789R3 – Library Support for Expansion Statements](https://www9.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p1789r3.pdf?utm_source=chatgpt.com)

## **Summary**

Expansion Statements are one of the important C++26 changes in the areas of Compile-time Programming and Template Metaprogramming.

By introducing `template for`, this feature makes it possible to generate independent sequences of statements for elements of an Expression List, Range, or Tuple-like Object.

Its primary advantage is simplifying patterns that previously required Recursive Templates, Lambdas with Template Parameters, and complex Fold Expressions.

Furthermore, combining Expansion Statements with Static Reflection makes it possible to automatically generate operations for class members.

This is particularly valuable when developing Serializers, Formatters, Validators, Debugging tools, and Generic libraries.

P1789R3 also makes numeric Sequences easier to use alongside the new C++26 capabilities by adding Structured Binding support to `std::integer_sequence`.

However, Expansion Statements are not replacements for all existing language mechanisms.

Fold Expressions remain an appropriate choice for simple operations on Parameter Packs. `constexpr` loops also retain their usefulness for Constant Evaluation.

The best approach is to choose each feature according to the problem it solves:

- **Fold Expressions:** Combining values in a Pack.
- **if constexpr:** Selecting the appropriate compile-time branch.
- **constexpr:** Performing computations that can be evaluated at compile time.
- **Structured Binding Packs:** Extracting Packs from destructurable Objects.
- **std::integer_sequence:** Generating numeric Sequences.
- **Expansion Statements:** Generating and instantiating independent sequences of statements.
- **Static Reflection:** Inspecting program entities and generating operations based on type structure.

Overall, combining `template for`, Structured Binding Packs, and Static Reflection creates a new direction for developing Generic libraries and compile-time tools in C++.

This approach reduces many of the complexities associated with traditional Template Metaprogramming and makes it possible to write more understandable, maintainable, and structured code.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>