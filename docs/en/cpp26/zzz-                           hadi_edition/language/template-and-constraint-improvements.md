<div align="center">

[🇺🇸 English](./template-and-constraint-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/template-and-constraint-improvements.md)

</div>

---

# **Template and Constraint Improvements in C++26**

## **Introduction**

The C++26 standard introduces significant changes to the Template system, the Constraints mechanism, Overload ordering, and features related to Variadic Templates.

Some of these changes are designed to enhance the capabilities of Generic Programming, while others address limitations found in previous standards, particularly C++20 and C++23, when working with `Concepts`, `Fold Expressions`, and `Template Template Parameters`.

It is important to understand that these changes do not all belong to the same category:

- Some introduce new language features.
- Some refine existing language rules.
- Others correct ambiguous or undesirable previous behavior.
- Some are related to the Standard Library rather than the Core Language itself.

In this article, we will examine these changes, from fundamental concepts to advanced applications, and provide practical examples for each.

## **Important Changes to Template Parameters**

### **Introducing Concept Template Parameters**

One of the longstanding limitations of the C++ Template system was that although we could accept a Template as a Template Parameter, this capability was effectively limited to Class Templates and Alias Templates.

For example, the following code is perfectly valid:

```cpp
template<template<typename> typename Container>
struct Storage {
    Container<int> values;
};

template<typename T>
using Vector = std::vector<T>;

Storage<Vector> storage;
```

In this example, `Container` is a Template Template Parameter that can accept a Template.

However, in previous standards, we could not accept a `Concept` as a Template Parameter in the same way.

To better understand this limitation, suppose we have defined the following Concept:

```cpp
#include <concepts>

template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;
```

Now, suppose we want to design a generic Template that receives the Concept used to validate a data type from outside.

In C++20 and C++23, this was not directly possible.

The proposal **P2841R7 – Concept and variable-template template-parameters** addresses this limitation and introduces the ability to accept a Concept as a Template Parameter in C++26.

The general syntax for declaring such a parameter is:

```cpp
template<
    template<typename T> concept C
>
struct Validator {
    template<typename T>
    static constexpr bool check = C<T>;
};
```

We can now pass the desired Concept directly to the Template:

```cpp
#include <concepts>

template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

template<
    template<typename T> concept C
>
struct Validator {
    template<typename T>
    static constexpr bool check = C<T>;
};

using NumericValidator = Validator<Numeric>;

static_assert(NumericValidator::check<int>);
static_assert(NumericValidator::check<double>);
static_assert(!NumericValidator::check<std::string>);
```

In this example, `C` is a Concept Template Parameter.

Consequently, `Validator` is no longer dependent on a specific Concept and can work with different Concepts.

#### **Why Is This Feature Important?**

This feature offers several important advantages:

- Reduces the dependency of generic Templates on specific Concepts.
- Improves the reusability of Generic Components.
- Enables the design of Frameworks that receive validation policies externally.
- Reduces the need for intermediate structures to pass Concept behavior.
- Makes it possible to design more customizable APIs.

For example, a Library can independently receive a data type and the Concept used to validate it.

#### **Limitations and Important Considerations**

Accepting a Concept as a Template Parameter does not mean that any Concept, regardless of its number of parameters, can be substituted.

The Template Parameter structure must be compatible with the expected Template Parameter form.

Also, this feature does not mean that an ordinary Boolean value can be accepted as a Concept. The parameter being received must be a Concept.

### **Introducing Variable Template Template Parameters**

Another important change introduced by P2841R7 is the ability to accept a `Variable Template` as a Template Parameter.

As a reminder, a Variable Template allows us to define variables whose values depend on Template Parameters:

```cpp
template<typename T>
inline constexpr bool IsPointer = false;

template<typename T>
inline constexpr bool IsPointer<T*> = true;
```

In this example, the value of `IsPointer<T>` is determined by the type `T`.

In previous standards, if we wanted to pass such a Variable Template to another Template, we generally had to use an intermediate Class Template.

For example:

```cpp
template<typename T>
inline constexpr bool IsPointer = false;

template<typename T>
inline constexpr bool IsPointer<T*> = true;

template<typename T>
struct IsPointerWrapper {
    static constexpr bool value = IsPointer<T>;
};

template<template<typename> typename Trait>
struct TypeInspector {
    template<typename T>
    static constexpr bool check = Trait<T>::value;
};

using PointerInspector = TypeInspector<IsPointerWrapper>;
```

In this approach, `IsPointerWrapper` is used solely to convert a Variable Template into a structure that another Template can accept.

However, C++26 makes this intermediate wrapper unnecessary by introducing Variable Template Template Parameters.

The general syntax for declaring such a parameter is:

```cpp
template<
    template<typename T> auto V
>
struct TypeInspector {
    template<typename T>
    static constexpr bool check = V<T>;
};
```

We can now pass the Variable Template directly:

```cpp
template<typename T>
inline constexpr bool IsPointer = false;

template<typename T>
inline constexpr bool IsPointer<T*> = true;

template<
    template<typename T> auto V
>
struct TypeInspector {
    template<typename T>
    static constexpr bool check = V<T>;
};

using PointerInspector = TypeInspector<IsPointer>;

static_assert(!PointerInspector::check<int>);
static_assert(PointerInspector::check<int*>);
```

In this example, `V` directly refers to the desired Variable Template.

An important point is that `auto` in this structure is simply a syntactic indicator for introducing a Variable Template Parameter. It should not be confused with an ordinary Non-Type Template Parameter whose type is declared as `auto`.

#### **Comparison with Previous Approaches**

| Feature                       | Previous Approach              | C++26 Approach |
| ----------------------------- | ------------------------------ | -------------- |
| Accepting a Concept           | Required an alternative design | Direct         |
| Accepting a Variable Template | Usually required a Wrapper     | Direct         |
| API design complexity         | Higher                         | Lower          |
| Reusability                   | More limited                   | Greater        |

### **Difference Between Concept Template Parameters and Type Template Parameters**

These three structures should not be confused:

```cpp
template<typename T>
struct TypeParameter {};

template<template<typename> typename T>
struct TypeTemplateParameter {};

template<template<typename> concept C>
struct ConceptTemplateParameter {};
```

In these examples:

- `TypeParameter` accepts a Type Template Parameter.
- `TypeTemplateParameter` accepts a Template that can work with a type.
- `ConceptTemplateParameter` accepts a Concept used to constrain types.

This distinction is important when designing Generic APIs because each parameter type conveys a different kind of information to the Template.

### **Understanding Template Parameter Initialization**

One of the more subtle topics in the Template system is how Template Parameters are initialized.

This topic became particularly important when C++20 introduced support for using Class Types as Non-Type Template Parameters.

For example:

```cpp
struct Point {
    int x;
    int y;

    constexpr Point(int x, int y)
        : x(x), y(y) {}
};

template<Point P>
struct Position {};

using Origin = Position<Point{0, 0}>;
```

In this example, an object of type `Point` is used as a Template Argument.

However, an important question arises:

When an object of a Class Type is passed as a Template Argument, exactly what steps are performed to convert it into a Template Parameter Object?

This is not merely a simple Constructor-related issue because the address of a Template Parameter Object can also be examined under certain circumstances.

The proposal **P2308R1 – Template parameter initialization** addresses this issue and clarifies the Initialization rules.

#### **What Was the Main Problem?**

In the previous design, the standard's description of converting a Template Argument into the type of a Template Parameter was not sufficient to cover every Initialization detail.

This was particularly problematic for Class Types because:

- Initialization may involve conversion to a Constructor Parameter.
- The Constructor may be `explicit`.
- List Initialization may affect the selected conversion path.
- A Template Parameter Object is an object with a distinct identity whose address can be examined.
- The Initialization result must be consistent with the concept of Template Argument Equivalence.

#### **The Proposed Solution**

P2308R1 proposes that, for Class-Type Template Parameters, a Temporary of the required type is first created.

The Template Parameter Object is then initialized using that value.

Conceptually, the process looks like this:

**Template Argument**

The value passed to the Template.

**Temporary Object**

Creation of a temporary object of the Template Parameter type.

**Template Parameter Object**

Copy Initialization while preserving Template Argument Equivalence.

The goal of this design is to prevent inconsistent behavior caused by examining object addresses and to ensure that Initialization produces consistent results under different circumstances.

For example, when a non-trivial Constructor exists, the result of a Template Argument should not depend on which Initialization path an implementation chooses to create the Template Parameter Object.

#### **Practical Example with a Constructor**

```cpp
struct Number {
    int value;

    constexpr Number(int v)
        : value(v) {}

    constexpr Number(const Number& other)
        : value(other.value) {}
};

template<Number N>
struct Constant {};

using Five = Constant<Number{5}>;
```

In this example, `Number{5}` is used as a Template Argument.

The type `Number` is a Class Type, and its value must satisfy the requirements for a valid Constant Template Parameter.

An important point is that a Template Parameter Object should not be confused with an ordinary local variable.

This object is governed by specific rules in the standard, and its Initialization must satisfy the requirements of Template Argument Equivalence.

#### **When Should You Pay Attention to This?**

This topic is particularly important when designing:

- Compile-Time Configurations.
- Class-Type Non-Type Template Parameters.
- Templates that use constant objects to determine behavior.
- Template Argument Equivalence checks.
- Code involving `constexpr` and `explicit` Constructors.

Note that P2308R1 should not be considered a new Syntax for declaring Template Parameters. Its primary significance lies in refining the Core Language rules governing Initialization.

## **Improvements to Constraints and Fold Expressions**

### **Introducing Constraint Ordering in Fold Expressions**

One of the important changes in C++26 concerns how Constraints involving Fold Expressions are compared and ordered.

To understand this change, we first need to examine the concept of Constraint Ordering.

Since C++20, the introduction of Concepts and Requires Clauses has made it possible to constrain Templates based on specific conditions.

For example:

```cpp
#include <concepts>

template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

template<typename T>
    requires Numeric<T>
void process(T value) {}
```

In this example, the function can only be used with types that satisfy the `Numeric` condition.

However, sometimes we have multiple Overloads, each with different constraints.

In such situations, the Compiler must determine which Overload has more specific or more specialized constraints.

This problem is related to a concept known as Constraint Subsumption.

### **The Problem with Fold Expressions in Previous Standards**

Suppose we have defined the following two Concepts:

```cpp
#include <concepts>

template<typename T>
concept Integral = std::integral<T>;

template<typename T>
concept SignedIntegral = Integral<T> && std::signed_integral<T>;
```

Logically, any type that satisfies `SignedIntegral` must also satisfy `Integral`.

Now, let's define two Variadic functions:

```cpp
template<typename... Ts>
    requires (Integral<Ts> && ...)
void process(Ts...);

template<typename... Ts>
    requires (SignedIntegral<Ts> && ...)
void process(Ts...);
```

Our intention is for the second function to have more restrictive constraints than the first.

In other words, if all arguments are Signed Integral types, the second Overload should be selected.

However, in previous standards, Fold Expressions were treated as a single Atomic Constraint when determining Constraint Ordering.

As a result, the Compiler could not examine the relationship between the Constraints inside the Fold Expression for Subsumption in the expected way.

This could cause two Overloads with a clear logical relationship to become incomparable under Constraint Ordering.

### **The P2963R3 Solution**

The proposal **P2963R3 – Ordering of constraints involving fold expressions** addresses this behavior.

C++26 introduces a concept called `Fold-Expanded Constraint`.

Instead of treating a Fold Expression merely as a single Atomic Constraint, its structure is examined more appropriately during Constraint Normalization and Subsumption.

This allows the Compiler to recognize relationships between the Constraints inside the Fold Expression.

For example:

```cpp
#include <concepts>

template<typename T>
concept Integral = std::integral<T>;

template<typename T>
concept SignedIntegral =
    Integral<T> && std::signed_integral<T>;

template<typename... Ts>
    requires (Integral<Ts> && ...)
void process(Ts...);

template<typename... Ts>
    requires (SignedIntegral<Ts> && ...)
void process(Ts...);
```

Now, when the function is called with arguments that are all Signed Integral types, the Constraint associated with the second Overload can be recognized as more specific.

```cpp
int main() {
    process(10, 20, 30);
}
```

In this example, the second Overload is selected because its Constraints are more restrictive than those of the first Overload.

This change is particularly important when designing Generic and Variadic APIs.

### **Understanding Fold-Expanded Constraints**

To understand this change more precisely, we need to distinguish between two types of Fold Expressions.

**Logical AND Fold**

```cpp
template<typename... Ts>
    requires (std::integral<Ts> && ...)
void process(Ts...);
```

This Constraint is satisfied when every element in the Pack satisfies the specified condition.

For an empty Pack, the result of Logical AND is `true`.

**Logical OR Fold**

```cpp
template<typename... Ts>
    requires (std::integral<Ts> || ...)
void process(Ts...);
```

This Constraint is satisfied when at least one element in the Pack satisfies the specified condition.

For an empty Pack, the result of Logical OR is `false`.

In C++26, the rules for Fold-Expanded Constraints are explicitly defined for these two operators.

\| Fold Type | Result for an Empty Pack | Satisfaction Condition |\
\|---|---|---|\
\| `&&` | `true` | All elements satisfy the condition |\
\| `||` | `false` | At least one element satisfies the condition |

However, this table only describes the logical behavior of Fold Expressions. The validity of the complete Constraint still depends on successful Substitution and other language rules.

### **Understanding Subsumption Rules in C++26**

One important aspect of P2963R3 is that Subsumption involving Fold-Expanded Constraints does not occur without restrictions.

For one Fold-Expanded Constraint to Subsume another, specific conditions must be satisfied.

These include:

- Both Folds must use the same operator.
- The Constraints inside the Folds must satisfy the required Subsumption relationship under the Atomic Constraint rules.
- Corresponding Template Parameters must satisfy the required Equivalence conditions.

For example, we cannot assume that every Fold using `&&` is necessarily stronger than every Fold using `||`.

Similarly, we should not conclude that two Atomic Constraints are equivalent merely because their Concepts look syntactically similar.

### **The Importance of Constraint Normalization**

Understanding Constraint Normalization is essential for correctly understanding Subsumption.

In C++20, Constraints can be constructed through:

- Atomic Constraints
- Concept Expressions
- Logical AND
- Logical OR
- Requires Expressions

The Compiler must transform Constraints into an analyzable structure to examine them.

For example:

```cpp
template<typename T>
concept Small = sizeof(T) <= 4;

template<typename T>
concept IntegralSmall =
    std::integral<T> && Small<T>;
```

In this example, `IntegralSmall` is constructed by combining two Constraints.

Constraint Normalization prepares the structure of this combination for examining logical relationships and Subsumption.

The changes introduced by P2963R3 also ensure that Fold Expressions appearing within this structure have more clearly defined behavior.

### **Impact on Overload Resolution**

One of the most important results of this change is the ability to select Overloads more accurately in APIs based on Variadic Constraints.

Consider the following example:

```cpp
#include <concepts>

template<typename... Ts>
    requires (std::integral<Ts> && ...)
void execute(Ts...);

template<typename... Ts>
    requires (std::signed_integral<Ts> && ...)
void execute(Ts...);

int main() {
    execute(1, 2, 3);
}
```

In C++26, the second Overload is selected because it has more specific constraints.

However, in previous standards, these two Constraints could not necessarily be ordered through their Fold Expressions, potentially resulting in an Ambiguous Call during Overload Resolution.

An important point is that P2963R3 is not merely a syntactic change. It affects how functions are selected at Compile Time.

### **Impact on Compiler Diagnostics**

This change is also important for error diagnostics.

In Variadic code, a Pack may contain several different types, and only one of them may fail to satisfy the required Constraint.

For example:

```cpp
#include <concepts>

template<typename... Ts>
    requires (std::integral<Ts> && ...)
void calculate(Ts...);

int main() {
    calculate(10, 20, 3.14);
}
```

In this example, `double` does not satisfy the `std::integral` Constraint.

Therefore, the Constraint is not satisfied, and the function cannot be selected.

The new Fold-Expanded Constraint rules also make it possible to diagnose problems related to Pack Expansion more precisely.

For example, if different Packs in a Fold Expression have different numbers of elements, the Compiler can provide more precise information about why the Expansion is invalid.

This is particularly useful in complex Templates and general-purpose Libraries.

## **Other Changes Related to the Template Language**

### **Introducing the Oxford Variadic Comma**

One of the smaller but interesting changes in C++26 concerns how Ellipsis Parameters are written in Variadic functions.

The proposal **P3176R1 – The Oxford variadic comma** aims to deprecate the old Syntax in which no comma was placed before the Ellipsis Parameter.

To understand this topic, we first need to distinguish between two types of Variadic Parameters.

#### **Difference Between Function Parameter Packs and Ellipsis Parameters**

C++ provides two different mechanisms for accepting a variable number of arguments.

**Method 1: Variadic Templates**

```cpp
template<typename... Ts>
void process(Ts... args) {}
```

In this approach, `Ts...` is a Template Parameter Pack.

The Compiler can determine the types and number of arguments and use the Type System to process them.

**Method 2: C-style Variadic Functions**

```cpp
void process(int count, ...);
```

In this approach, `...` is an Ellipsis Parameter used to accept a variable number of arguments.

This mechanism has limitations in terms of Type Safety and generally requires facilities such as `va_list` to extract the arguments.

#### **The Problem with the Old Syntax**

In previous standards, it was also possible to write an Ellipsis Parameter without a preceding comma.

For example:

```cpp
void process(int count...);
```

This Syntax has historically existed in C++.

However, the problem is that Variadic Templates were introduced in C++11, bringing a similar Syntax for Parameter Packs.

For example:

```cpp
template<typename... Ts>
void process(Ts... args);
```

Now, two different concepts have very similar Syntax.

Even Generic Lambdas can exhibit this potential confusion:

```cpp
auto first = [](auto... args) {};

auto second = [](auto args...) {};
```

In this example:

- `first` is a Generic Variadic Lambda.
- `second` is a Generic Lambda with an Ellipsis Parameter.

These two structures are semantically different.

#### **The Change in C++26**

Proposal P3176R1 establishes the use of a comma before an Ellipsis Parameter as the standard and recommended Syntax, while deprecating the old form without a comma.

| Syntax                                    | Status     |
| ----------------------------------------- | ---------- |
| `void f(int, ...);`                       | Valid      |
| `void f(...);`                            | Valid      |
| `void f(int...);`                         | Deprecated |
| `void f(int x...);`                       | Deprecated |
| `void f(auto... args);`                   | Valid      |
| `template<typename... Ts> void f(Ts...);` | Valid      |

Note that this change is a Deprecation, not a complete removal of the feature.

Therefore, existing code does not automatically become Ill-formed in C++26 merely because it uses this Syntax.

#### **Recommended Coding Practice**

Always use the comma-based Syntax in new code:

```cpp
#include <cstdarg>

void printValues(int count, ...) {
    va_list args;
    va_start(args, count);

    for (int i = 0; i < count; ++i) {
        int value = va_arg(args, int);
    }

    va_end(args);
}
```

However, when designing new C++ APIs, Variadic Templates are generally a better choice because they preserve the type information of their arguments.

### **Integrating std::integer_sequence with Structured Bindings**

Another important change concerns the Standard Library.

The proposal **P1789R3 – Library Support for Expansion Statements** enables direct use of `std::integer_sequence` with Structured Bindings and Expansion Statements.

To understand the significance of this change, we first need to review the purpose of `std::integer_sequence`.

#### **Introducing std::integer_sequence**

Since C++14, `std::integer_sequence` has been available for representing a sequence of constant values at Compile Time.

This structure is commonly used to create Index Packs and perform Compile-Time operations on Tuples.

For example:

```cpp
#include <utility>

using Sequence = std::integer_sequence<int, 10, 20, 30, 40>;
```

In this example, we have created a sequence containing four constant values.

The Standard Library also provides the following structures for generating numeric sequences:

```cpp
#include <utility>

using Sequence = std::make_integer_sequence<int, 5>;

using Indexes = std::make_index_sequence<5>;
```

The type of `Indexes` is equivalent to:

```cpp
std::index_sequence<0, 1, 2, 3, 4>
```

Even before C++26, this feature was extremely useful for implementing complex Templates.

However, there was one limitation.

#### **The Previous Limitation**

`std::integer_sequence` already stored a collection of constant values, but it did not directly support the Tuple Protocol required for Structured Bindings.

For example, the following code could not be used in previous standards:

```cpp
#include <utility>

int main() {
    auto [a, b, c, d] =
        std::index_sequence<0, 1, 2, 3>{};
}
```

The reason for this limitation was that `std::integer_sequence` lacked the components required for Tuple-like Decomposition.

To support Structured Bindings, three main components must be provided:

- Specialization of `std::tuple_size`
- Specialization of `std::tuple_element`
- A `get<I>` function to extract each element

#### **The Change in C++26**

In C++26, these components are added to the Standard Library for `std::integer_sequence`.

As a result, we can directly decompose numeric sequences using Structured Bindings:

```cpp
#include <utility>

int main() {
    auto [a, b, c, d] =
        std::make_index_sequence<4>();

    static_assert(a == 0);
    static_assert(b == 1);
    static_assert(c == 2);
    static_assert(d == 3);
}
```

In this example, the variables `a`, `b`, `c`, and `d` receive the corresponding values from the sequence.

This change is particularly useful for Compile-Time code because we no longer need complex Helper Templates to extract values from an `integer_sequence`.

#### **Introducing get for integer_sequence**

In C++26, a `get<I>` function is also added to extract a specific element from the sequence.

For example:

```cpp
#include <utility>

using Sequence = std::integer_sequence<int, 10, 20, 30>;

static_assert(std::get<0>(Sequence{}) == 10);
static_assert(std::get<1>(Sequence{}) == 20);
static_assert(std::get<2>(Sequence{}) == 30);
```

This function makes the selected value available for Compile-Time use.

An important point is that `std::integer_sequence` is not an ordinary object containing several data members. Its values are part of the type's Template Arguments.

The `get` function also determines the selected value based on its Index at Compile Time.

#### **Relationship with Expansion Statements**

The significance of this change becomes clearer when examined alongside Expansion Statements.

Expansion Statements are one of the new C++26 features that make it possible to repeat operations at Compile Time.

For example, their general structure looks like this:

```cpp
template<typename... Ts>
void process(Ts&&... args) {
    template for (constexpr auto index : std::views::iota(0, sizeof...(Ts))) {
        // Compile-time expansion
    }
}
```

This example is intended only to illustrate the idea of Expansion Statements. Practical use requires satisfying the relevant Expansion Statement requirements and Range constraints.

One important application of `integer_sequence` is providing a collection of Indices for such operations.

For example, by combining Structured Binding and Expansion Statements, we can extract and process the values of an Index Sequence at Compile Time.

The following example uses the Structured Binding Pack introduced by P1061R10 and an Expansion Statement:

```cpp
#include <utility>
#include <cstddef>

int main() {
    auto [...indices] = std::make_index_sequence<4>{};

    template for (constexpr auto index : indices) {
        static_assert(index < 4);
    }
}
```

In this example:

- `std::make_index_sequence<4>` generates a sequence of four Indices.
- The Structured Binding Pack makes the sequence values available as a Pack.
- `template for` expands the operation for the Pack elements at Compile Time.

This combination is particularly important for Compile-Time tools, code generation, and processing Tuple-like structures.

**Note:** P1789R3 is a Standard Library change. Expansion Statements and Structured Binding Packs were standardized through separate language proposals. Therefore, these features should not all be attributed to P1789R3 itself.

### **Improving Class Template Argument Deduction for Template Template Parameters**

Another important change in the area of Templates is the proposal **P3865R3 – Class template argument deduction (CTAD) for type template template parameters**.

This proposal was accepted in 2026 to modify the Core Language rules.

To understand the problem, we first need to examine two concepts:

- Class Template Argument Deduction
- Type Template Template Parameters

#### **Reviewing CTAD**

Since C++17, the Compiler has been able to deduce the Template Parameter types of a Class Template from its Constructor Arguments in many situations.

For example:

```cpp
#include <vector>

std::vector values{10, 20, 30};
```

In this example, we do not need to specify the Template Argument type manually.

The Compiler deduces `std::vector<int>` from the Constructor Arguments.

This feature is known as CTAD.

#### **The CTAD Problem with Template Template Parameters**

Now suppose we accept a Template as a Template Parameter:

```cpp
template<template<typename> class X>
void process() {
    X value(10);
}
```

And we have the following Class Template:

```cpp
template<typename T>
struct Container {
    Container(T) {}
};
```

Now we want to call the function with this Template:

```cpp
process<Container>();
```

The question is whether the Compiler should be able to deduce the type of `value` as `Container<int>`.

The main problem here was the previous CTAD rules for Template Template Parameters.

On the other hand, a Template Template Parameter does not necessarily have to match the exact structure of the supplied Template. The supplied Template may have additional parameters.

For example:

```cpp
template<typename... Ts>
struct Container {
    Container(Ts...) {}
};

template<template<typename> class X>
void process() {
    X value(10);
}
```

In this example, `X` accepts only one Type Template Parameter, whereas `Container` has a Parameter Pack.

Therefore, if the Compiler performed CTAD directly on `Container` without considering the restrictions of the Template Template Parameter, it could deduce a type that is incompatible with the form of the Template Parameter.

#### **The P3865R3 Solution**

This proposal defines the rules necessary for performing CTAD in these situations.

In this design, the Template Template Parameter is modeled using an appropriate Alias Template so that its restrictions and Default Template Arguments are taken into account during Deduction.

For example:

```cpp
template<typename T>
struct Container {
    Container(T) {}
};

template<template<typename> class X>
void process() {
    X value(10);
}

template void process<Container>();
```

With the new rules, the Compiler can deduce the appropriate type in this situation.

However, this process is not simply a matter of replacing the name `X` with `Container`. Default Template Arguments, the number of deducible parameters, and the Deducible Check also affect the result.

#### **The Importance of Default Template Arguments**

One important detail of P3865R3 is how Default Template Arguments are handled.

For example:

```cpp
template<typename T = int>
struct Container {
    Container(int) {}
};

template<template<typename = long> class X>
void process() {
    X value{10};
}

template void process<Container>();
```

In this example, the Template Template Parameter has a Default Argument of `long`, whereas `Container` itself has a default value of `int`.

During CTAD, the Default Argument defined in the Template Template Parameter must be taken into account in its appropriate context.

Therefore, the expected result in this example is `Container<long>`.

This is important when designing Generic Libraries that accept different Templates through Template Template Parameters.

#### **Important Limitations**

CTAD in these situations does not mean that every accepted Template can be deduced without restrictions.

For example, if the supplied Template requires additional arguments that cannot be represented by the Template Template Parameter, Deduction may fail.

Default Template Arguments and Non-Type Template Parameters can also affect the Deduction process.

The goal of P3865R3 is to make CTAD behavior in these situations well-defined and predictable.

## **Practical Examples and Design Patterns**

### **Designing a Constrained Generic API**

One of the best applications of the new Template features in C++26 is designing APIs that are both flexible and subject to clearly defined type constraints.

Suppose we want to design a system for processing collections of data.

This system should be able to:

- Receive the Container type externally.
- Receive the Concept used to validate its elements.
- Process only valid types.

The following example combines Concept Template Parameters and Template Template Parameters:

```cpp
#include <concepts>
#include <vector>
#include <list>

template<typename T>
concept Numeric =
    std::integral<T> ||
    std::floating_point<T>;

template<
    template<typename> class Container,
    template<typename T> concept Constraint
>
struct DataProcessor {
    template<typename T>
        requires Constraint<T>
    void process(const Container<T>& values) {
        for (const auto& value : values) {
            // Process the value
        }
    }
};

int main() {
    DataProcessor<std::vector, Numeric> processor;

    std::vector<int> values{1, 2, 3};

    processor.process(values);
}
```

In this design, `Container` and `Constraint` are two independent parameters.

This allows us to change the Container structure and validation policy without modifying the main implementation.

For example, we can use `std::list` instead of `std::vector` or define another Concept for validation.

This pattern is particularly useful when designing Frameworks and Generic Libraries.

### **Understanding Variadic Templates and Pack Expansion**

Variadic Templates are one of the fundamental building blocks of Generic Programming in C++.

Using Parameter Packs, we can manage an unspecified number of types or values at Compile Time.

For example:

```cpp
template<typename... Ts>
struct TypeList {};
```

Here, `Ts` is a Type Parameter Pack.

We can now perform operations on all its elements:

```cpp
#include <type_traits>

template<typename... Ts>
constexpr bool AllIntegral =
    (std::is_integral_v<Ts> && ...);

static_assert(AllIntegral<int, short, long>);
static_assert(!AllIntegral<int, double, long>);
```

In this example, a Fold Expression is used to check all elements in the Pack.

However, with the changes introduced by P2963R3, the relationships between Constraints based on such Fold Expressions can also be examined more accurately during Subsumption.

This is particularly important when designing Variadic Overloads.

### **Understanding Changes in Overload Selection**

One of the most important points to consider when migrating older projects to C++26 is the possibility of changes in Overload Resolution results.

Consider the following example:

```cpp
#include <concepts>

template<typename T>
concept Basic = std::integral<T>;

template<typename T>
concept Advanced = Basic<T> && std::signed_integral<T>;

template<typename... Ts>
    requires (Basic<Ts> && ...)
void execute(Ts...);

template<typename... Ts>
    requires (Advanced<Ts> && ...)
void execute(Ts...);

int main() {
    execute(10, 20, 30);
}
```

In this example:

- The first Overload accepts all Integral types.
- The second Overload accepts only Signed Integral types.

Therefore, the second Overload has more restrictive constraints.

In C++26, the new Fold-Expanded Constraint rules make it possible to recognize the Subsumption relationship between these two Constraints.

As a result, the second Overload is selected.

An important point is that when upgrading a project from C++23 to C++26, we should not assume that all Overloads will be selected exactly as before.

In particular, projects that make extensive use of Concepts and Variadic Templates should review the following:

- Overloads that contain Fold Expressions.
- Concepts constructed from other Concepts.
- Functions with multiple Requires Clauses.
- Templates that receive multiple Parameter Packs.
- Cases that were previously Ambiguous.

### **Important Considerations When Designing and Using the New Features**

The C++26 changes provide more possibilities for designing Generic APIs, but using these features does not always result in better designs.

Several important points should be considered:

**1. Use complex Template Parameters only when necessary.**

If a Template can be designed using an ordinary Type Parameter, there is no need to introduce a Concept Template Parameter or Variable Template Template Parameter.

**2. Use Concepts to express semantic constraints.**

Reusable Concepts improve API readability and allow type constraints to be defined in a single location.

**3. Do not rely too heavily on superficial similarities when reasoning about Constraint Subsumption.**

Two Constraints that appear logically similar do not necessarily have equivalent Atomic Constraints.

**4. Keep complex Fold Expressions as simple as possible.**

The more complex the Constraint structure becomes, the more difficult it is to examine Overload Resolution behavior.

**5. Use the newer Syntax when working with C-style Variadic Functions.**

Writing a comma before the Ellipsis Parameter helps avoid ambiguity.

**6. Use new Standard Library features alongside language features.**

Support for Structured Bindings in `std::integer_sequence` can simplify many older Helper implementations.

**7. Pay attention to the difference between Compiler Support and Standard Support.**

The standardization of a feature does not mean that all Compilers and Standard Libraries immediately support it.

For practical use, you should check the support status of the Compiler and Library you are using.

## **Limitations and Compiler Support Considerations**

When working with C++26 features, we must distinguish between three different stages:

- Acceptance of a Proposal by WG21.
- Publication of the final ISO standard.
- Implementation of the feature by a Compiler and Standard Library.

These three stages do not necessarily happen simultaneously.

Furthermore, some features belong to the Core Language, while others depend on the Standard Library.

For example:

| Feature                                    | Type of Change   |
| ------------------------------------------ | ---------------- |
| Concept Template Parameters                | Core Language    |
| Variable Template Template Parameters      | Core Language    |
| Template Parameter Initialization          | Core Language    |
| Fold Expression Constraint Ordering        | Core Language    |
| Oxford Variadic Comma                      | Core Language    |
| CTAD for Type Template Template Parameters | Core Language    |
| Structured Bindings for integer_sequence   | Standard Library |

You can use the following resources to check implementation status:

- [cppreference – Compiler Support](https://en.cppreference.com/w/cpp/compiler_support?utm_source=chatgpt.com)
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [MSVC C++ Conformance](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance?utm_source=chatgpt.com)

## **Summary**

The Template and Constraint changes in C++26 can be summarized across several main areas:

| Topic                                 | Main Benefit                                                  |
| ------------------------------------- | ------------------------------------------------------------- |
| Concept Template Parameters           | Directly accepting a Concept as a Template Parameter          |
| Variable Template Template Parameters | Directly accepting a Variable Template                        |
| Template Parameter Initialization     | Clarifying Initialization rules for Class-Type Parameters     |
| Fold Expression Ordering              | Improving Constraint Subsumption and Overload Resolution      |
| Oxford Variadic Comma                 | Deprecating the old Ellipsis Parameter Syntax without a comma |
| integer_sequence                      | Support for Structured Bindings and Expansion Statements      |
| CTAD                                  | Improved CTAD support for Type Template Template Parameters   |

Overall, these changes aim to enhance Generic Programming, reduce the need for additional Wrappers, improve Template reusability, and make Overload Resolution more predictable.

## **WG21 References and Papers**

The following papers are the primary sources for studying the technical details and original proposals discussed in this document.

| Proposal                                                                                                      | Title                                                                          |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [P2841R7](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2841r7.pdf?utm_source=chatgpt.com)        | Concept and variable-template template-parameters                              |
| [P2308R1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2308r1.html?utm_source=chatgpt.com)       | Template parameter initialization                                              |
| [P2963R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2963r3.pdf?utm_source=chatgpt.com)        | Ordering of constraints involving fold expressions                             |
| [P3176R1](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3176r1.html?utm_source=chatgpt.com)           | The Oxford variadic comma                                                      |
| [P1789R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p1789r3.pdf?utm_source=chatgpt.com)        | Library Support for Expansion Statements                                       |
| [P3865R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3865r3.pdf?utm_source=chatgpt.com#page=2) | Class template argument deduction (CTAD) for type template template parameters |

**Historical Note:** P3865R3 was published in 2026 and accepted at the March 2026 meeting for incorporation into the standard Working Paper. P1789R3 is also a Library proposal accepted for C++26. Therefore, when studying the history of these changes, consider the Revision number and acceptance date of each Proposal.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>