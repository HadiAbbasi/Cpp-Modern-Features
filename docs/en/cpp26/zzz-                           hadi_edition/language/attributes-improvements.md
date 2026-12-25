<div align="center">

[🇺🇸 English](./attributes-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/attributes-improvements.md)

</div>

---

# Attribute Improvements in C++26

## Introduction

Attributes were introduced in C++11 to provide additional information about declarations, statements, and other language constructs without requiring new keywords.

This information can be used by compilers to produce diagnostics, control warnings, perform optimizations, or express constraints and assumptions made by the programmer.

For example, the following standard attributes have been available in previous versions of the language:

```cpp
[[nodiscard]]
[[maybe_unused]]
[[deprecated]]
[[fallthrough]]
[[likely]]
[[unlikely]]
[[no_unique_address]]
[[noreturn]]
```

Despite the apparent simplicity of this syntax, the interpretation, validation, and support of attributes have not always been entirely consistent across compilers.

Two important topics in this area are addressed in C++26:

- The ability to apply an independent attribute to each element of a `Structured Binding`.
- Clearer rules for standard attributes, particularly the distinction between ignoring their syntax and ignoring their semantics.

These topics are related to two important WG21 papers: `P0609R3` and `P2552R3`.

The two papers differ in scope and standardization status. `P0609R3` proposes a direct syntax change for structured bindings. In contrast, `P2552R3` examines the design and interpretation of standard attributes. It also discusses how some of the ambiguities addressed by the paper have been resolved through C++23 Core Issues.

## Understanding Attribute Syntax

### What Is an Attribute in C++?

In C++, an attribute provides additional information about a language construct.

The general syntax is:

```cpp
[[attribute_name]]
```

Attributes can also take arguments:

```cpp
[[deprecated("Use another function instead")]]
void oldFunction();
```

Namespaces can be used in attribute names to avoid naming conflicts:

```cpp
[[vendor::attribute_name]]
```

In this syntax, `vendor` is an attribute namespace and `attribute_name` is the attribute's name.

Attributes should not be confused with keywords or independent language features. For example, despite its similar appearance, `alignas` is an alignment-specifier, not an attribute.

### Attribute Placement and Applicability

Each attribute is valid only in the contexts specified for it by the standard.

This property is commonly described in terms of *appertainment*.

For example, the following attribute applies to a function:

```cpp
[[nodiscard]]
int calculateResult();
```

The following attribute, on the other hand, is applied to a variable:

```cpp
[[maybe_unused]]
int unusedValue = 42;
```

Some attributes also apply to statements:

```cpp
void process(int value)
{
    switch (value)
    {
        case 1:
            prepare();
            [[fallthrough]];

        case 2:
            execute();
            break;
    }
}
```

In this example, `[[fallthrough]]` is placed on a null statement. It tells the compiler that falling through from one `case` to the next is intentional.

Therefore, whether an attribute is valid depends on more than whether its name is recognized. Its placement, permitted arguments, and other restrictions defined for it also matter.

### Standard Attributes vs. Vendor-Specific Attributes

Attributes can be divided into two important groups based on where they are defined.

**Standard attributes**

These attributes are defined by the language standard. Their names, syntax, and usage rules are specified by WG21.

Examples include:

```cpp
[[nodiscard]]
[[maybe_unused]]
[[deprecated]]
```

**Compiler-specific attributes**

These attributes are introduced by compiler vendors and are generally used for capabilities specific to a particular implementation.

Examples include:

```cpp
[[gnu::unused]]
[[clang::annotate("thread_safe")]]
[[msvc::no_unique_address]]
```

These attributes are not part of the language's standard attribute set, and their behavior may differ between compilers.

Using namespaces for vendor-specific attributes helps reduce the likelihood of name collisions with standard attributes.

## Understanding Attribute Ignorability

### What Does Ignorability Mean?

An important design property of attributes is that their effects are intended to be optional to a significant extent.

This means that a compiler may choose not to apply the effect specified by an attribute without necessarily making the program ill-formed.

However, the term `Ignorable Attribute` can have different meanings.

`P2552R3` examines this topic from three perspectives:

- `Syntactic Ignorability`
- `Semantic Ignorability`
- The behavior of `__has_cpp_attribute`

This distinction matters because ignoring an attribute's syntax is fundamentally different from ignoring its effect.

### Syntactic Ignorability

`Syntactic Ignorability` concerns whether a compiler can ignore an attribute without checking its syntax.

Suppose a compiler does not support a standard attribute semantically.

Can it simply skip parsing the attribute's arguments and move on?

The position emphasized by `P2552R3` is no.

A compiler must check the syntax of standard attributes, even if it decides not to implement their semantic effects.

For example, the following code is invalid:

```cpp
[[nodiscard("Invalid argument", 42)]]
int calculate();
```

The code is invalid because this form does not conform to the permitted argument syntax for `nodiscard`.

The attribute's placement must also be checked:

```cpp
void process()
{
    [[fallthrough]] int value = 10;
}
```

In this example, `fallthrough` is used in an inappropriate location.

Therefore, even if a compiler cannot or chooses not to implement the effect of a standard attribute, it must not treat invalid attribute syntax as acceptable.

This distinction is especially important for attributes whose arguments contain expressions.

For example, the standard `assume` attribute, introduced in C++23, can be used as follows:

```cpp
void calculate(int value)
{
    [[assume(value > 0)]];
}
```

If the expression inside this attribute is syntactically invalid, the compiler must diagnose it.

Consequently, ignoring the optimization effect of `assume` does not mean that the compiler is allowed to ignore the syntax of its expression.

### Semantic Ignorability

`Semantic Ignorability` concerns the extent to which a compiler may choose not to apply the semantic effect of a standard attribute.

An important point is that removing an attribute does not always leave a program's observable behavior unchanged.

Consider the following attribute:

```cpp
struct Empty
{
};

struct Data
{
    [[no_unique_address]] Empty object;
    int value;
};
```

Using `[[no_unique_address]]` allows the compiler to treat the subobject `object` as potentially overlapping.

As a result, the size of `Data` may be affected by whether the attribute is implemented.

If the compiler ignores this attribute semantically, the size of the structure may be different.

Therefore, it is not correct to say that removing any standard attribute necessarily has no effect on a program's observable behavior.

`P2552R3` describes a more precise rule:

> If a program is well-formed, removing all occurrences of a standard attribute may change the program's observable behavior, but only if the behavior resulting from removing that attribute is also one of the behaviors permitted for the original program.

This rule aims to preserve implementation freedom without permitting behavior that would violate the standard.

### Ignorability Does Not Guarantee Identical Program Behavior

To understand this distinction more clearly, consider the following attribute:

```cpp
[[noreturn]]
int terminate()
{
    return 0;
}
```

The presence of `[[noreturn]]` means that the function must not return normally.

If the function returns a value despite this attribute, the program has undefined behavior.

Therefore, removing the attribute can change the program's status.

This does not contradict the concept of Semantic Ignorability. In this case, the program's behavior with the attribute already violates the constraints specified by the standard.

Consequently, Ignorability should not be interpreted as a guarantee that a program behaves identically with and without an attribute.

### ODR-Use and Attributes

An important technical point discussed in `P2552R3` is the relationship between parsing an attribute and the concept of `ODR-use`.

When an attribute argument contains an expression, examining that expression can cause entities used in it to become ODR-used.

This can have further effects, such as template instantiation or lambda capture.

For example:

```cpp
template <typename T>
struct Validator
{
    static_assert(sizeof(T) > 1);

    bool valid() const
    {
        return true;
    }
};

int main()
{
    [[assume(Validator<char>{}.valid())]];
}
```

In this example, examining the expression inside `assume` can cause `Validator<char>` to be instantiated.

As a result, the `static_assert` fails.

This matters even if the compiler does not implement the optimization effect of the attribute.

Therefore, two concerns must be distinguished:

- Checking the syntax and language requirements of an attribute.
- Applying the attribute's intended semantic effect and optimization.

Ignoring the second does not necessarily permit ignoring the first or the effects of ODR-use.

### The Three Ignorability Rules in P2552R3

`P2552R3` presents three main rules for the design and interpretation of standard attributes.

| Rule | Meaning |
|---|---|
| First Rule | The syntax of a standard attribute is not ignorable. |
| Second Rule | The semantic effect of an attribute may be optional, but the resulting behavior must still be permitted by the standard. |
| Third Rule | `__has_cpp_attribute` should reflect actual semantic support, not merely recognition of the syntax. |

These three rules focus, respectively, on parsing, program behavior, and feature detection.

**Standardization status:** The first two rules were accepted for C++23 through Core Issues `CWG2538` and `CWG2695`. `P2552R3` also proposes an approach for the third rule. However, the proposal's wording should not be presented as an independent, definitive C++26 requirement without checking the final standard wording.

### The Behavior of __has_cpp_attribute

The C++ preprocessor provides a feature-test operator named `__has_cpp_attribute`.

This operator is used to check compiler support for an attribute.

For example:

```cpp
#if __has_cpp_attribute(nodiscard)
#define PROJECT_NODISCARD [[nodiscard]]
#else
#define PROJECT_NODISCARD
#endif
```

In this example, if the compiler supports the attribute, the macro expands to `[[nodiscard]]`.

An important point raised by `P2552R3` is that merely being able to parse an attribute should not be treated as equivalent to supporting its semantics.

For example, a compiler may recognize the name of a standard attribute and check its syntax without implementing any useful effect for it.

In such a situation, a positive result from `__has_cpp_attribute` could be misleading because the programmer might assume that the compiler actually provides the expected behavior.

The third rule proposed by `P2552R3` emphasizes this distinction: feature detection should indicate implementation of an attribute's optional semantics, not merely the ability to recognize and parse it.

However, the details of this operator's return value should be checked against the final standard wording and the documentation for the compiler being used. For critical capabilities, do not rely solely on the presence of `__has_cpp_attribute`; test the compiler's actual behavior as well.

## Attribute Improvements for Structured Bindings

### Introduction to Structured Bindings

Structured bindings were introduced in C++17 and provide a concise syntax for extracting multiple values from an object.

For example:

```cpp
#include <tuple>

std::tuple<int, double, char> getData()
{
    return {42, 3.14, 'A'};
}

int main()
{
    auto [id, score, grade] = getData();
}
```

In this example, the names `id`, `score`, and `grade` are bound to the corresponding elements of the object returned by `getData`.

Structured bindings can be used with several kinds of types, including:

- Arrays.
- Tuple-like types such as `std::tuple` and `std::pair`.
- Class types that satisfy the requirements for member-based structured bindings.

### Attribute Limitations Before C++26

Before the relevant change, an attribute could be placed at the declaration level of a structured binding:

```cpp
[[maybe_unused]]
auto [id, score, grade] = getData();
```

However, an attribute in this position applies to the hidden variable associated with the structured binding, not independently to each binding.

To understand this behavior, it helps to be familiar with the internal structure of a structured binding.

For a structured binding, the standard introduces a uniquely named hidden variable that holds the value of the initializer.

The identifiers introduced in the declaration are then bound to the corresponding components of that variable.

Therefore, an attribute placed at the beginning of the declaration applies to the hidden entity.

This behavior is useful in some situations, but it does not provide a way to apply an independent attribute to each binding.

### Introducing P0609R3

The proposal `P0609R3`, titled *Attributes for Structured Bindings*, was authored by Aaron Ballman.

Its primary goal is to allow an attribute to be placed after the identifier of each structured binding.

An important motivation for this change is support for compiler-specific attributes used to improve diagnostics and static analysis.

For example, some compilers provide attributes for specifying thread-safety properties or other characteristics of a variable.

Before this change, it was not possible to apply such an attribute to a specific binding in a structured binding declaration.

### The New Syntax for Individual Bindings

With the proposed change, each identifier in a structured binding list can have its own `attribute-specifier-seq`.

The general form is:

```cpp
auto [first, second [[vendor::attribute]], third] = getData();
```

In this example, the attribute applies only to the binding named `second`.

This does not apply the attribute to the entire structured binding. Instead, it extends attribute placement to the level of each individual binding.

### Declaration-Level Attributes vs. Binding-Level Attributes

In C++26, it is important to distinguish between two attribute locations.

**Declaration-level attribute**

```cpp
[[maybe_unused]]
auto [id, score, grade] = getData();
```

This attribute applies to the hidden variable associated with the structured binding.

**Binding-level attribute**

```cpp
auto [id, score [[maybe_unused]], grade] = getData();
```

In this case, the attribute applies to the binding named `score` itself.

These two locations have different purposes and apply to different entities.

Therefore, if the goal is to specify a property of a particular binding, the new syntax is the more appropriate choice.

## Using maybe_unused with Structured Bindings

### Support for the Standard maybe_unused Attribute

One important result of `P0609R3` is the expansion of the permitted locations for `[[maybe_unused]]`.

This attribute can be applied independently to each structured binding.

For example:

```cpp
#include <tuple>

std::tuple<int, int, int> getValues()
{
    return {10, 20, 30};
}

int main()
{
    auto [first, second [[maybe_unused]], third] = getValues();

    return first + third;
}
```

In this example, the binding `second` is not used.

By applying `[[maybe_unused]]` to it, we tell the compiler that leaving this binding unused is intentional.

This can prevent an unused-variable warning.

### Difference from an Attribute on the Entire Declaration

In previous versions, we could write:

```cpp
[[maybe_unused]]
auto [first, second, third] = getValues();
```

However, this attribute applied to the hidden variable associated with the structured binding.

As a result, it was not intended to mark one specific element independently.

With the new syntax, we can identify only the binding we want:

```cpp
auto [first, second [[maybe_unused]], third] = getValues();
```

This approach is more readable and precise because it communicates the programmer's intent more accurately.

### Use in Range-Based for Loops

One practical application of this capability is using structured bindings in a `range-based for` loop.

For example:

```cpp
#include <map>
#include <string>

int main()
{
    std::map<int, std::string> users{
        {1, "Alice"},
        {2, "Bob"}
    };

    for (const auto& [id, name [[maybe_unused]]] : users)
    {
        // Process only the identifier
        process(id);
    }
}
```

In this example, the program uses only `id`, and the binding corresponding to `name` is intentionally unused.

The new attribute placement allows us to mark that specific binding without marking the entire declaration as unused.

### Using Only Part of a Function's Return Value

Suppose a function returns several related values, but a particular context requires only some of them.

```cpp
#include <tuple>

std::tuple<int, bool, double> inspect()
{
    return {100, true, 4.5};
}

void process()
{
    auto [count, status [[maybe_unused]], ratio] = inspect();

    use(count);
    use(ratio);
}
```

In this example, `status` is not needed in this context.

Instead of removing it from the return structure or using unnecessary workarounds, we can express our intent with an attribute.

## Which Attributes Are Applicable to Structured Bindings?

### Attribute Applicability Restrictions

An important point in `P0609R3` is that allowing attributes on individual bindings does not mean that all standard attributes automatically become valid for structured bindings.

Each attribute must still be appropriate for the target entity according to its semantics and appertainment rules.

In its examination of existing standard attributes, `P0609R3` identifies `[[maybe_unused]]` as the clearest standard use case for bindings.

Some attributes, such as the following, do not have an appropriate meaning when applied to a binding:

```cpp
[[noreturn]]
[[nodiscard]]
[[fallthrough]]
[[likely]]
[[unlikely]]
[[no_unique_address]]
[[assume]]
```

For example, `[[noreturn]]` applies to a function, not to a binding that names one component of an object.

Similarly, `[[no_unique_address]]` is defined for non-static data members. The addition of the new syntax does not, by itself, extend it to structured bindings.

Therefore, the new syntax makes it possible to use vendor-specific attributes and suitable standard attributes such as `[[maybe_unused]]`, while the applicability restrictions of each attribute remain in force.

### Using Vendor-Specific Attributes

One of the main motivations for `P0609R3` is support for compiler-specific attributes.

For example, suppose a compiler provides the following hypothetical attribute for static analysis:

```cpp
auto [data, metadata [[vendor::nonstring]]] = getData();
```

In this example, the attribute is applied to the binding named `metadata`.

This capability can be useful with static-analysis tools, thread-safety analysis, and checks for data-access contracts.

However, `vendor::nonstring` in this example is only an illustrative vendor-specific attribute. It should not be treated as a standard attribute or one that is supported by all compilers.

## Syntax Details and Language Rules

### The attributed-identifier Structure

For a more precise description of the grammar, `P0609R3` introduces the concept of an `attributed-identifier`.

Its conceptual structure is:

```cpp
identifier attribute-specifier-seqopt
```

A list of identifiers can also consist of multiple `attributed-identifier` elements.

As a result, each identifier can have its own optional attributes.

The following example demonstrates this structure:

```cpp
auto [
    first [[maybe_unused]],
    second,
    third [[vendor::annotation]]
] = getData();
```

In this example, `first` and `third` each have an independent attribute, while `second` is declared without one.

### Retaining Declaration-Level Attributes

The new change does not remove the previous syntax.

An attribute can still be placed at the beginning of a structured binding:

```cpp
[[maybe_unused]]
auto [first, second] = getData();
```

It is also possible to combine a declaration-level attribute with a binding-level attribute:

```cpp
[[maybe_unused]]
auto [
    first,
    second [[maybe_unused]]
] = getData();
```

In this example, the two attributes do not apply to the same entity: the first applies to the hidden variable, while the second applies to the binding named `second`.

Using both should be based on an actual need. In most cases, a local attribute is sufficient when the intention is to mark one specific binding.

### Use in Structured Binding Declarations

The new capability applies to structured binding declarations and is not intended to change the underlying semantics of structured bindings.

The rules for determining the number of elements and extracting them from arrays, tuple-like types, and classes continue to follow the existing language rules.

In other words, this change only extends the ability to specify attributes for the introduced names; it does not change the decomposition algorithm.

## Feature Detection and Compiler Compatibility

### Checking Feature Support

When using new language capabilities, make sure that the appropriate language standard is enabled and that the compiler supports the feature.

`P0609R3` also considers updating the feature-test macro associated with structured bindings.

The macro is:

```cpp
__cpp_structured_bindings
```

Different values of this macro can be used to identify the level of structured-binding support.

The exact feature-test macro value should be obtained from the final standard and the compiler's documentation. A value included in a particular revision of a proposal is not necessarily the value ultimately published.

### Checking the Feature with a Feature-Test Macro

A general pattern for checking the feature version looks like this:

```cpp
#if defined(__cpp_structured_bindings) && \
    __cpp_structured_bindings >= 202411L

// Use the updated structured binding syntax

#endif
```

The example value above should be checked against the value specified by the final standard and the compiler in use. Do not treat it as an independent guarantee of support across all compilers.

Also note that checking a feature-test macro does not replace verifying actual compiler support in the build system.

### Using Vendor-Specific Attributes Portably

If a project must be built with multiple compilers, vendor-specific attributes should not be used without checking their support.

A common approach is to define compiler-compatible macros:

```cpp
#if defined(__clang__)
#define PROJECT_ANNOTATION [[clang::annotate("special")]]
#elif defined(__GNUC__)
#define PROJECT_ANNOTATION [[gnu::unused]]
#else
#define PROJECT_ANNOTATION
#endif
```

This example illustrates the general structure of the approach; it does not guarantee that the semantics of these two attributes are equivalent.

In a real project, each branch should be designed according to the required behavior and the documentation for the relevant compiler.

For attributes that affect correctness, memory layout, or thread safety, simply removing the attribute for other compilers may not be an appropriate solution.

## Practical Considerations

### Choosing the Appropriate Attribute Location

When using the new structured-binding syntax, first determine which entity the attribute is intended to apply to.

If the target is the hidden variable associated with the entire declaration, use declaration-level syntax:

```cpp
[[maybe_unused]]
auto [x, y] = getValues();
```

If only one binding should be marked, use the new syntax:

```cpp
auto [x, y [[maybe_unused]]] = getValues();
```

This distinction makes the intent of the code clearer.

### Avoiding Unnecessary Attributes

Attributes should not be applied broadly merely to suppress warnings.

For example, if a binding is genuinely expected to be used in calculations, it is better to investigate why it is unused.

`[[maybe_unused]]` is appropriate when non-use is intentional, such as when a function or algorithm consumes only some of the extracted data depending on the configuration.

### Accounting for Semantic Differences Between Compilers

Even standard attributes may not have identical optional effects across different compiler implementations.

This is especially important for attributes that affect optimization or layout.

For example, with `[[no_unique_address]]`, do not assume that a class will have the same size across all compilers and ABIs.

If a project depends on a particular layout, test it with appropriate tools on every supported target.

### Avoiding Confusion Between Syntax Recognition and Actual Support

A compiler recognizing an attribute's name does not necessarily mean that it implements the attribute's semantics.

This is one of the main topics addressed by `P2552R3`.

For example, if a compiler parses an attribute but does not apply its expected effect, successful compilation alone is not sufficient evidence of support.

For portable projects, consider compiler documentation, feature-test macros, and behavioral tests together.

## Before-and-After Comparison

| Topic | Before the Change | After the Change |
|---|---|---|
| Attribute at the structured-binding level | Could be applied to the declaration and hidden variable | Still supported |
| Independent attribute for each binding | Not provided by the standard syntax | Supported by the new syntax |
| `[[maybe_unused]]` on a specific binding | No direct support | Supported |
| Vendor-specific attribute on a binding | Restricted by the syntax | Can be placed after an individual identifier |
| Validation of standard attributes | Some wording ambiguities remained | Rules concerning syntax and semantics are clearer |

## Common Mistakes and Limitations

### Assuming That Every Attribute Is Valid for a Binding

Adding `attributed-identifier` to the grammar does not mean that every standard attribute can be applied to every binding.

Each attribute remains subject to its own applicability and semantic restrictions.

### Assuming That a Declaration-Level Attribute Applies to Every Binding

An attribute at the beginning of a structured binding applies to the hidden variable.

This is different from applying an attribute independently to each binding.

Therefore, to mark a specific binding, place the attribute after that identifier.

### Assuming That Unknown Attributes Are Always Accepted Without Diagnostics

The behavior of an unknown attribute depends on the attribute category and the applicable standard or implementation rules.

For non-standard attributes, the standard gives implementations more freedom, and an unknown attribute may be ignored.

However, this rule should not be generalized to standard attributes.

### Relying on a Vendor-Specific Attribute Without a Fallback

Using a vendor-specific attribute may cause the code to produce a warning on another compiler, fail to provide the expected effect, or require different settings.

For this reason, vendor-specific attributes should preferably be placed behind macros or compatibility layers, and their expected behavior should be documented.

### Using maybe_unused to Hide a Design Problem

If a binding is not supposed to be unused, marking it with `[[maybe_unused]]` does not solve the underlying problem.

This attribute expresses intent; it is not a substitute for fixing the program logic.

## Recommendations for Professional Projects

The following practices are useful when maintaining attribute usage in C++ projects:

- Prefer standard attributes over compiler-specific attributes whenever possible.
- Use `[[maybe_unused]]` only when leaving an entity unused is genuinely intentional.
- For structured bindings, place an attribute as close as possible to the entity it is intended to affect.
- Check the language version and appropriate feature-test macro when using new capabilities.
- Document the behavior of vendor-specific attributes in the project.
- Add dedicated CI tests for attributes that affect layout or correctness.
- Do not assume that an attribute being parsed means its semantics are implemented.
- Manage compiler warnings deliberately, and do not suppress them without investigation.

## Summary

The attribute-related improvements in C++26 can be considered from two perspectives.

First, `P0609R3` makes it possible to apply an independent attribute to each element of a structured binding. This is particularly useful for `[[maybe_unused]]` and vendor-specific attributes used in static analysis and diagnostics.

Second, `P2552R3` clarifies the distinction between ignoring the syntax of a standard attribute and ignoring its semantics. This distinction matters for correct attribute design, compiler feature detection, and the development of portable code.

The most important point for developers is not to treat attributes as merely decorative annotations. Their placement, syntax, optional semantics, and level of compiler support all play a role in the resulting program behavior.

Using these capabilities deliberately can make code clearer, improve diagnostic quality, and enable better interaction with static-analysis tools and different compilers.

## WG21 Papers and References

The following resources are recommended for studying the exact wording and standardization details:

- [P0609R3 — Attributes for Structured Bindings](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0609r3.pdf): The proposal to extend attribute syntax for structured bindings.
- [P2552R3 — On the ignorability of standard attributes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2552r3.pdf): An examination of the three aspects of Ignorability and the behavior of `__has_cpp_attribute`.
- [CWG Issue 2538](https://cplusplus.github.io/CWG/issues/2538.html): An examination of the ambiguity concerning whether the syntax of standard attributes can be ignored.
- [WG21 Papers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/): The repository of C++ language standardization papers and proposals.


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>