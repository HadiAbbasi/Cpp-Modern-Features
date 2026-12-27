<div align="center">

[🇺🇸 English](./reflection.md) | [🇮🇷 فارسی](../../fa/cpp26/reflection.md)

</div>

---

# **Reflection in C++26**

## **Introduction**

Reflection is one of the most significant additions to C++26. It enables programs to inspect their own structure, retrieve information about types and declarations, and generate code based on that information at compile time.

In previous C++ versions, facilities such as `type_traits`, `constexpr`, template metaprogramming, and concepts provided powerful compile-time programming capabilities. However, these facilities had an important limitation: programs could not generically inspect the structure of declarations defined in source code.

For example, in previous versions of the language, there was no standard, general-purpose mechanism for extracting the names, types, and other properties of all data members belonging to a `struct`. Developers typically had to define this information manually, use macros, or write repetitive code for each type.

Reflection addresses many of these limitations.

With this feature, developers can:

- Extract information about types, classes, functions, and variables at compile time.
- Inspect the members of a class or struct.
- Retrieve declaration names, types, and properties.
- Extract information about base classes and enum enumerators.
- Generate new declarations based on existing reflection information.
- Create new types at compile time.
- Implement tools such as serializers, validators, object mappers, and registration systems without manually defining metadata.

An important distinction is that Reflection in C++26 is primarily a **compile-time or static reflection** facility. It should not be confused with runtime reflection systems found in languages such as Java or C#.

## **Understanding Reflection in C++**

### **What Is Reflection?**

Reflection is the ability of a program to inspect information about its own structure.

For example, consider the following type:

```cpp
struct Person {
    int id;
    std::string name;
    int age;
};
```

Using Reflection, we can extract information such as:

| Property               | Value         |
| ---------------------- | ------------- |
| Type name              | `Person`      |
| Number of data members | 3             |
| First member name      | `id`          |
| First member type      | `int`         |
| Second member name     | `name`        |
| Second member type     | `std::string` |
| Third member name      | `age`         |
| Third member type      | `int`         |

In previous C++ versions, there was no standard, general-purpose way to extract all this information.

C++26 Reflection makes this possible.

### **Static Reflection vs. Runtime Reflection**

Reflection can operate at compile time or runtime, depending on the programming language and its design.

**Static Reflection**

Static Reflection extracts information about a program's structure during compilation.

Its main characteristics include:

- Reflection information is available at compile time.
- Extracted information can be used in `consteval` and `constexpr` contexts.
- New declarations can be generated based on existing information.
- Runtime metadata storage is generally unnecessary.
- Many checks can be performed before the program executes.

**Runtime Reflection**

Runtime Reflection allows a program to inspect types and objects while it is executing.

For example, some languages allow programs to retrieve an object's property names at runtime or invoke a method based on its name.

C++26 does not provide this kind of unrestricted, general-purpose runtime reflection system.

| Feature                                | Static Reflection in C++26     | Runtime Reflection                 |
| -------------------------------------- | ------------------------------ | ---------------------------------- |
| Execution phase                        | Compile time                   | Runtime                            |
| Type structure inspection              | Yes                            | Yes                                |
| Declaration generation                 | Yes, with language constraints | Depends on the language and system |
| Runtime metadata overhead              | Generally none                 | May exist                          |
| Inspection of unknown runtime objects  | No                             | Generally yes                      |
| Inspection of program type information | Yes                            | Yes                                |

### **Why Was Reflection Added to C++?**

One of the primary goals of Reflection is to reduce duplicated information and manually generated code.

For example, suppose we have a serialization system that converts every data member of a struct into JSON.

Without Reflection, we typically need to write something like this:

```cpp
struct Person {
    int id;
    std::string name;
    int age;
};

void serialize(const Person& person, Json& json) {
    json["id"] = person.id;
    json["name"] = person.name;
    json["age"] = person.age;
}
```

In this approach, the structure of the type and its serialization logic are manually synchronized.

If a new member is added to `Person`, the serialization function must also be updated.

Reflection makes it possible to discover members automatically and perform operations based on their metadata.

This is particularly valuable in large projects, where the number of types and data structures can be substantial.

## **The C++26 Reflection Model**

### **Understanding Reflection Values**

The central concept in the Reflection model is an object that represents information about an entity in a program.

This object is known as a Reflection Value.

A Reflection Value represents information about an entity such as:

- A type
- A variable
- A function
- A namespace
- A class member
- A base class
- An enumerator
- A function parameter

A Reflection Value is not the entity itself. Instead, it provides information about that entity.

For example, reflecting a class produces a Reflection Value that can be used to inspect information about that class.

### **Understanding std::meta::info**

The primary Reflection Value type in C++26 is:

```cpp
std::meta::info
```

It belongs to the following namespace:

```cpp
std::meta
```

The type is available through the following header:

```cpp
#include <meta>
```

An important design decision is that different kinds of entities share a common representation type.

Instead of defining separate types for class reflection, function reflection, and variable reflection, C++ uses `std::meta::info` to represent all of them.

For example:

```cpp
constexpr std::meta::info type_info = ^^Person;
```

In this example, `type_info` is a Reflection Value representing the type `Person`.

An important detail is that `std::meta::info` has an opaque internal representation.

Developers should not depend on how this representation is implemented internally.

It should also not be confused with `std::type_info` or `std::type_index`.

| Feature                | `std::meta::info`                                | `std::type_info`         |
| ---------------------- | ------------------------------------------------ | ------------------------ |
| Standard               | C++26                                            | C++98                    |
| Primary purpose        | Static Reflection                                | Runtime Type Information |
| Declaration inspection | Yes                                              | No                       |
| Member extraction      | Yes                                              | No                       |
| Declaration generation | Through splicing and other Reflection facilities | No                       |
| Nature                 | Compile-time Reflection Value                    | Runtime Type Information |

### **The Reflection Operator ^^**

The primary language mechanism for producing a Reflection Value is the `^^` operator.

This operator is called the Reflection Operator.

It converts an entity or construct into a Reflection Value.

For example:

```cpp
struct Employee {
    int id;
    std::string name;
};

constexpr std::meta::info employee_info = ^^Employee;
constexpr std::meta::info id_info = ^^Employee::id;
constexpr std::meta::info name_info = ^^Employee::name;
```

In this example:

- `^^Employee` reflects the type.
- `^^Employee::id` reflects the first data member.
- `^^Employee::name` reflects the second data member.

The `^^` operator is a dedicated language operator. It should not be considered an ordinary function or template.

Furthermore, the resulting Reflection Value does not automatically provide the entity's textual name. The corresponding facilities in `std::meta` must be used to retrieve that information.

### **The Relationship Between Entities and Reflection Values**

Understanding the distinction between an original entity and its Reflection Value is essential.

Consider the following declaration:

```cpp
struct Product {
    int id;
};
```

In this example:

- `Product` is a type and an entity in the program.
- `Product::id` is a data member.
- `^^Product` is a Reflection Value.
- `^^Product::id` is another Reflection Value.

A Reflection Value allows us to inspect information about the original entity.

However, it is not itself an object of the original type.

For example:

```cpp
constexpr std::meta::info info = ^^Product;
```

This does not create an object of type `Product`.

Instead, it represents Reflection information associated with that type.

## **Splicing and Reflection Expressions**

### **Understanding Splicing**

Reflection does more than expose information about program entities. It also makes it possible to reuse that information when forming new language constructs.

This capability is called Splicing.

Splicing allows a Reflection Value to be converted into a valid C++ construct.

The splicing operator uses the following syntax:

```cpp
[: reflection_expression :]
```

For example:

```cpp
struct Original {
    int value;
};

constexpr std::meta::info original_type = ^^Original;

using Alias = [:original_type:];
```

In this example, the Reflection Value representing `Original` is spliced into a type context.

As a result, `Alias` refers to the original type.

This mechanism is one of the most important parts of Reflective Metaprogramming.

### **Reflection vs. Splicing**

These concepts complement each other but serve different purposes.

| Facility        | Purpose                                                        |
| --------------- | -------------------------------------------------------------- |
| Reflection      | Extract information about entities                             |
| Splicing        | Use Reflection Values to form language constructs              |
| Metafunction    | Process and transform Reflection Values                        |
| Code Generation | Generate declarations or types based on Reflection information |

For example, we can first reflect a class, then extract its members, and finally use splicing to incorporate extracted types into new declarations.

### **Splicing in Expressions**

Splicing is not limited to type generation.

In permitted contexts, it can also be used with functions, variables, and other language constructs.

For example:

```cpp
constexpr std::meta::info function_info = ^^some_function;

auto result = [:function_info:](42);
```

In this example, the Reflection Value representing a function is used in an expression.

However, not every Reflection Value can be used in every context. Whether splicing is valid depends on the entity's kind, the surrounding context, and the language's grammar rules.

### **Splicing in Declarations**

One important application of splicing is using Reflection Values in new declarations.

For example:

```cpp
struct Original {
    int value;
};

constexpr std::meta::info original_type = ^^Original;

using Alias = [:original_type:];
```

Here, a type alias is defined using the Reflection Value of an existing type.

This approach is useful for generic code generation.

### **Splicing Limitations**

Splicing is not a general-purpose mechanism for inserting arbitrary text into source code.

It can only form valid and permitted language constructs from Reflection Values.

For example:

- It cannot generate arbitrary source-code fragments.
- A Reflection Value cannot be used in every grammar context.
- Certain constructs, such as constructor reflection, have specific restrictions.
- Scope, name lookup, and declaration rules still apply.

## **The Meta Library in C++26**

### **The Meta Header**

The standard Reflection library uses the following header:

```cpp
#include <meta>
```

It provides its facilities in the following namespace:

```cpp
std::meta
```

Many Reflection operations are designed as `consteval` functions.

Consequently, they must be evaluated at compile time.

### **Library Organization**

The `std::meta` library provides several categories of functionality:

| Category                  | Purpose                                  |
| ------------------------- | ---------------------------------------- |
| Reflection Creation       | Producing Reflection Values              |
| Type Queries              | Inspecting type properties               |
| Declaration Queries       | Inspecting declarations                  |
| Member Queries            | Extracting members                       |
| Name Queries              | Retrieving entity names                  |
| Source Queries            | Inspecting source information            |
| Type Transformation       | Transforming and creating types          |
| Reflection Extraction     | Extracting values from Reflection Values |
| Code Generation           | Defining new types and declarations      |
| Reflection Error Handling | Handling Reflection errors               |

### **Extracting Names with identifier_of**

One important Reflection operation retrieves an entity's name.

For this purpose, `std::meta::identifier_of` is used.

For example:

```cpp
#include <meta>
#include <string_view>

struct Person {
    int age;
};

consteval std::string_view get_type_name() {
    return std::meta::identifier_of(^^Person);
}

static_assert(get_type_name() == "Person");
```

The `identifier_of` function returns the identifier associated with an entity.

Examples include:

- A class name
- A variable name
- A function name
- A member name

An important distinction is that `identifier_of` does not provide a complete textual representation of a declaration.

For cases requiring a more descriptive textual representation, `display_string_of` can be used.

### **Retrieving Types with type_of**

The `type_of` function retrieves the type associated with a Reflection Value.

For example:

```cpp
#include <meta>

struct User {
    int id;
    double score;
};

constexpr std::meta::info id_type =
    std::meta::type_of(^^User::id);
```

In this example, the Reflection Value representing the type of the `id` member is retrieved.

Since `id` has type `int`, the resulting Reflection Value represents the type `int`.

This capability is particularly useful when constructing generic types and implementing serializers.

### **Extracting Declarations with members_of**

One of the most important Reflection queries is `members_of`.

This function extracts member declarations from a scope.

For example:

```cpp
#include <meta>
#include <vector>

struct Person {
    int id;
    double salary;

    void print() const;
};

consteval auto get_members() {
    return std::meta::members_of(
        ^^Person,
        std::meta::access_context::current()
    );
}
```

The result is a collection of Reflection Values.

This collection can contain different kinds of declarations belonging to the specified scope.

An important detail is that `members_of` does not necessarily return only data members.

More specialized queries should be used when only data members are required.

### **Extracting Data Members**

The following function extracts non-static data members:

```cpp
std::meta::nonstatic_data_members_of
```

Static data members can be extracted using:

```cpp
std::meta::static_data_members_of
```

For example:

```cpp
#include <meta>

struct Configuration {
    int width;
    int height;

    static int default_width;

    void reset();
};

consteval auto get_data_members() {
    return std::meta::nonstatic_data_members_of(
        ^^Configuration,
        std::meta::access_context::current()
    );
}
```

In this example, only non-static data members are extracted.

This distinction is important because static data members are not subobjects of individual instances of the class.

### **Extracting Base Classes**

Inheritance can be inspected using the `bases_of` function.

For example:

```cpp
#include <meta>

struct Entity {
    int id;
};

struct Person : Entity {
    std::string name;
};

consteval auto get_bases() {
    return std::meta::bases_of(
        ^^Person,
        std::meta::access_context::current()
    );
}
```

This function provides information about the base classes of a type.

Reflection Values representing base classes can be used to inspect inheritance relationships.

This capability is useful when implementing serialization systems, object mappers, and type-analysis tools.

### **Extracting Enumerators**

The `enumerators_of` function is used to inspect the enumerators of an enum.

For example:

```cpp
#include <meta>

enum class Status {
    Pending,
    Running,
    Completed,
    Failed
};

consteval auto get_enumerators() {
    return std::meta::enumerators_of(^^Status);
}
```

This function returns Reflection Values representing the enum's enumerators.

Using this information, we can:

- Extract enumerator names.
- Inspect enumerator values.
- Implement enum-to-string conversion.
- Build validation systems.
- Generate enum metadata.

### **Inspecting Functions and Parameters**

Reflection in C++26 provides facilities for inspecting function declarations.

This capability is particularly useful for tools such as:

- Dependency Injection
- RPC Frameworks
- Binding Generators
- Command Registration
- Logging Frameworks

For example, we can reflect a function:

```cpp
#include <meta>

int calculate(int x, double y);

constexpr std::meta::info function_info =
    ^^calculate;
```

In this example, `function_info` represents information about the function.

Function Parameter Reflection facilities can then be used to inspect its parameters.

This capability, combined with name, type, and other parameter properties, makes automatic binding and API generation possible.

### **Inspecting Declaration Properties**

Reflection is not limited to retrieving names and types.

Various facilities are available for inspecting declaration properties.

For example, we can determine:

- Whether an entity is a type.
- Whether an entity is a function.
- Whether an entity is a data member.
- Whether a member is static.
- Whether a member is mutable.
- Whether a function is virtual.
- Whether a member has a particular access level.
- Whether a declaration belongs to a particular namespace or scope.

Dedicated predicates in `std::meta` are available for many of these checks.

For example:

```cpp
#include <meta>

struct Example {
    int value;
    static int count;

    virtual void execute();
};

static_assert(std::meta::is_type(^^Example));

static_assert(
    std::meta::is_nonstatic_data_member(^^Example::value)
);

static_assert(
    std::meta::is_static_data_member(^^Example::count)
);

static_assert(
    std::meta::is_function(^^Example::execute)
);
```

These predicates are useful when implementing generic metaprogramming utilities.

### **Inspecting Source Information**

Reflection can also expose information about where declarations are defined in source code.

The following operation is used for this purpose:

```cpp
std::meta::source_location_of
```

Additionally, declaration scope and relationships can be inspected using:

```cpp
std::meta::parent_of
```

These facilities are useful for building:

- Code Analysis Tools
- Diagnostic Generators
- Debugging Tools
- Metadata Extraction Systems
- Static Validation Tools

It is important to distinguish source information from runtime information. Reflection is not intended to provide a complete debugger or a general-purpose runtime symbol-resolution system.

## **Reflection Ranges and Declaration Traversal**

### **Understanding Reflection Ranges**

Many Reflection operations return collections of Reflection Values rather than a single Reflection Value.

For example:

```cpp
std::meta::members_of(...)
```

and:

```cpp
std::meta::enumerators_of(...)
```

These operations generally return ranges that can be traversed.

As a result, they can be used with range-based for loops.

For example:

```cpp
#include <meta>
#include <iostream>

struct Point {
    int x;
    int y;
    int z;
};

consteval void inspect_point() {
    auto members = std::meta::nonstatic_data_members_of(
        ^^Point,
        std::meta::access_context::current()
    );

    for (std::meta::info member : members) {
        auto name = std::meta::identifier_of(member);
        auto type = std::meta::type_of(member);

        // Perform compile-time analysis
    }
}
```

This example demonstrates how to traverse a Reflection Range.

Since the operations involved execute at compile time, these ranges should not be treated as ordinary runtime containers.

### **Filtering Reflection Values**

In many applications, inspecting every declaration is unnecessary.

For example, we might only need non-static data members.

Alternatively, we might want to select only members whose types are `int`.

These operations can be implemented by combining Reflection queries with range algorithms.

For example:

```cpp
#include <meta>
#include <ranges>

struct Record {
    int id;
    double value;
    int count;

    void reset();
};

consteval auto get_integer_members() {
    auto members = std::meta::nonstatic_data_members_of(
        ^^Record,
        std::meta::access_context::current()
    );

    return members
        | std::views::filter([](std::meta::info member) {
            return std::meta::type_of(member) == ^^int;
        });
}
```

In this example, only members whose type is `int` are selected.

An important detail is that Reflection operations must be compatible with constant evaluation.

The lifetime and type of the returned range must also be considered when designing its usage.

### **Comparing Reflection Values**

Reflection Values can be compared using comparison operators.

For example:

```cpp
#include <meta>

struct User {
    int id;
};

static_assert(^^User == ^^User);

static_assert(^^User::id == ^^User::id);

static_assert(^^User != ^^int);
```

Reflection Value comparisons follow the identity rules defined by the standard.

They should not be treated as equivalent to comparing type-name strings.

Two different entities may have identical names while their Reflection Values are not equal.

Furthermore, `std::meta::info` is a general-purpose type for representing and comparing Reflection Values. Its internal representation should not be used to make implementation-dependent decisions.

## **Advanced Meta Library Facilities**

### **Inspecting Access Control**

Access control is an important consideration when working with Reflection.

In ordinary C++, member access is controlled through three primary access levels:

- `public`
- `protected`
- `private`

Reflection should not be considered a mechanism for bypassing these rules.

The following type is used to manage access contexts:

```cpp
std::meta::access_context
```

This type specifies the context in which access is evaluated.

For example:

```cpp
std::meta::access_context::current()
```

specifies the current access context.

Consequently, the results of some Reflection queries depend on the access context.

For example:

```cpp
#include <meta>

class Account {
private:
    int balance;

public:
    int get_balance() const {
        return balance;
    }
};

consteval auto inspect_account() {
    return std::meta::members_of(
        ^^Account,
        std::meta::access_context::current()
    );
}
```

In this example, Reflection access must follow the applicable access rules.

We should not assume that Reflection allows every part of a program to access all private members.

This is particularly important when designing general-purpose frameworks based on Reflection.

### **Handling Type Aliases**

C++ allows aliases to be defined for existing types.

For example:

```cpp
using Identifier = unsigned long;
```

Reflection of an alias and Reflection of its underlying type can provide different information about their declarations.

The following function can be used to obtain the underlying type without the alias:

```cpp
std::meta::dealias
```

For example:

```cpp
#include <meta>

using Identifier = unsigned long;

constexpr std::meta::info alias_info = ^^Identifier;

constexpr std::meta::info underlying_info =
    std::meta::dealias(alias_info);
```

This operation is useful for type analysis and building generic type systems.

An important distinction is that an alias and its underlying type are not conceptually identical declarations. An alias is itself a declaration, even though it does not introduce a new type.

### **Extracting Values with extract**

Sometimes we need to obtain an actual value or type from a Reflection Value.

The following function template is provided for this purpose:

```cpp
std::meta::extract<T>
```

It extracts the requested value from a Reflection Value.

For example:

```cpp
#include <meta>

constexpr auto value_info = std::meta::reflect_constant(42);

constexpr int value =
    std::meta::extract<int>(value_info);

static_assert(value == 42);
```

In this example, the constant value `42` is reflected and then extracted using the specified type.

An important detail is that `extract<T>` is not valid for every Reflection Value and every arbitrary type `T`.

The requested type and the Reflection Value must be compatible.

Invalid usage can cause constant evaluation to fail.

### **Reflecting Constants**

An important Reflection capability is the ability to reflect constants.

The following function is used for this purpose:

```cpp
std::meta::reflect_constant
```

For example:

```cpp
#include <meta>

constexpr int maximum_size = 100;

constexpr auto info =
    std::meta::reflect_constant(maximum_size);
```

This capability is useful for transferring constant information into a metaprogramming system.

Other operations are also available for reflecting objects and functions:

```cpp
std::meta::reflect_object
std::meta::reflect_function
```

These functions are useful when Reflection information about an object or function is required and reflecting an identifier alone is insufficient.

## **Code Generation with Reflection**

### **Understanding Reflective Metaprogramming**

One of the most important advantages of Reflection in C++26 is the ability to combine structural inspection with the generation of new declarations.

This approach is known as Reflective Metaprogramming.

Traditional metaprogramming generally relied on templates to generate types and perform compile-time computations.

Reflection provides additional capabilities.

For example, it enables us to:

- Inspect the members of a class.
- Extract the name and type of each member.
- Generate new declarations.
- Define new aggregates.
- Generate APIs based on the structure of existing types.

These facilities can reduce the need for many complex macros and repetitive boilerplate code.

### **Introducing define_aggregate**

One important Reflection capability is creating new aggregates.

The following operation is used for this purpose:

```cpp
std::meta::define_aggregate
```

It allows an aggregate to be defined based on member specifications.

The following function is used to describe data members:

```cpp
std::meta::data_member_spec
```

For example:

```cpp
#include <meta>

struct Generated;

consteval {
    std::meta::define_aggregate(
        ^^Generated,
        {
            std::meta::data_member_spec(
                ^^int,
                {.name = "id"}
            ),
            std::meta::data_member_spec(
                ^^double,
                {.name = "value"}
            )
        }
    );
}
```

In this example, the aggregate named `Generated` is defined using its data member specifications.

Structurally, the result contains two members:

```cpp
struct Generated {
    int id;
    double value;
};
```

This second declaration is shown only to illustrate the resulting structure. It is not manually written again in the Reflection example.

Using `define_aggregate` requires compliance with the language rules concerning declarations, scope, completeness, and type generation.

### **Generating Static Strings with define_static_string**

In some applications, Reflection produces information as strings or ranges during constant evaluation.

However, it may be necessary to convert this information into objects with static storage duration.

The following facility is provided for this purpose:

```cpp
std::define_static_string
```

This function belongs to the `std` namespace, not `std::meta`.

For example:

```cpp
#include <meta>
#include <string_view>

consteval auto make_name() {
    return std::define_static_string(
        std::string_view{"GeneratedName"}
    );
}

constexpr auto name = make_name();
```

This facility is useful for converting strings generated during constant evaluation into data with suitable storage duration.

For example, type and member names can be extracted and converted into data used by metadata structures.

### **Generating Static Arrays with define_static_array**

The following function can be used to produce arrays with static storage duration:

```cpp
std::define_static_array
```

It accepts a range and converts its contents into an array with suitable storage duration.

For example:

```cpp
#include <meta>
#include <array>

consteval auto make_values() {
    constexpr std::array values{
        10,
        20,
        30,
        40
    };

    return std::define_static_array(values);
}
```

This facility is useful when a collection of Reflection Values or metadata has been generated at compile time and needs to be converted into data with an appropriate lifetime.

### **Generating Static Objects with define_static_object**

Another capability converts an object into an object with suitable static storage.

The corresponding function is:

```cpp
std::define_static_object
```

For example:

```cpp
#include <meta>

struct Metadata {
    int id;
    bool enabled;
};

consteval auto make_metadata() {
    return std::define_static_object(
        Metadata{
            .id = 42,
            .enabled = true
        }
    );
}
```

This function is particularly useful when generating compile-time metadata.

The differences between the three primary facilities are summarized below:

| Function               | Purpose                  |
| ---------------------- | ------------------------ |
| `define_static_string` | Generate a static string |
| `define_static_array`  | Generate a static array  |
| `define_static_object` | Generate a static object |

An important detail is that these functions belong to the `std` namespace. They should not be confused with functions in `std::meta`.

## **Practical Applications of Reflection**

### **Example: Inspecting an Aggregate**

One common application of Reflection is inspecting the members of an aggregate.

Consider the following type:

```cpp
#include <meta>
#include <string>

struct Employee {
    int id;
    std::string name;
    double salary;
};
```

We can extract member information using Reflection:

```cpp
#include <meta>
#include <iostream>
#include <string>

struct Employee {
    int id;
    std::string name;
    double salary;
};

consteval void inspect_employee() {
    auto members = std::meta::nonstatic_data_members_of(
        ^^Employee,
        std::meta::access_context::current()
    );

    for (auto member : members) {
        auto name = std::meta::identifier_of(member);
        auto type = std::meta::type_of(member);

        // Inspect member metadata
    }
}
```

In this example, information about all three members is extracted.

This approach can serve as the foundation for implementing systems such as:

- Object Inspectors
- Serializers
- Validators
- ORMs
- Automatic Mappers

### **Example: Converting Enums to Strings**

Enum-to-string conversion is an excellent application of Reflection.

In previous C++ versions, mappings between enum values and strings generally had to be defined manually.

A traditional implementation looks like this:

```cpp
enum class Status {
    Pending,
    Running,
    Completed
};

constexpr std::string_view to_string(Status status) {
    switch (status) {
        case Status::Pending:
            return "Pending";

        case Status::Running:
            return "Running";

        case Status::Completed:
            return "Completed";
    }

    return "Unknown";
}
```

Reflection makes it possible to implement this functionality more generically.

```cpp
#include <meta>
#include <string_view>

enum class Status {
    Pending,
    Running,
    Completed
};

consteval auto get_status_names() {
    auto enumerators =
        std::meta::enumerators_of(^^Status);

    std::array<std::string_view, 3> names{};

    std::size_t index = 0;

    for (auto enumerator : enumerators) {
        names[index++] =
            std::meta::identifier_of(enumerator);
    }

    return names;
}
```

This example extracts the names of the enumerators.

To convert an enum value into a string at runtime, we can generate a lookup table.

An important detail is that the array size must match the number of enumerators. A generic implementation should derive the element count from the Reflection Range rather than hardcoding the value `3`.

Additionally, for enums with non-contiguous underlying values, lookup should be based on the actual enumerator values rather than their indices.

### **Example: Designing a Generic Serializer**

One of the most important applications of Reflection is implementing a generic serializer.

Consider the following type:

```cpp
struct User {
    int id;
    std::string name;
    int age;
};
```

The goal is to serialize this type without manually implementing a separate serialization function for every type.

The general design of a Reflection-based serializer is:

1. Obtain the Reflection Value representing the type.
2. Extract its data members.
3. Iterate over the members.
4. Extract each member's name and type.
5. Read the member's value from the object.
6. Convert the value into the output format.

When reading a member's value, the Reflection Value representing the data member can be used with expression splicing.

For example, the general structure of a serializer might look like this:

```cpp
#include <meta>
#include <string>
#include <string_view>

struct User {
    int id;
    std::string name;
    int age;
};

template <typename T>
void serialize(const T& object) {
    constexpr auto type_info = ^^T;

    constexpr auto members =
        std::meta::nonstatic_data_members_of(
            type_info,
            std::meta::access_context::current()
        );

    for (auto member : members) {
        auto name = std::meta::identifier_of(member);

        auto value = object.[:member:];

        // Serialize name and value
    }
}
```

This example uses expression splicing to access a data member.

An important detail is that a generic serializer must handle different types appropriately.

For example:

- Arithmetic types
- Strings
- Enums
- Containers
- Nested structs
- Optional values
- Pointers

It must also define policies for situations involving circular references, ownership, and private members.

Reflection provides structural information, but designing the serialization format remains the developer's responsibility.

### **Example: Designing a Validation Framework**

Reflection can also be used to implement validation frameworks.

Suppose we have the following type:

```cpp
struct Customer {
    int id;
    int age;
    double credit;
};
```

The goal is to inspect member properties and execute appropriate validation rules.

For example:

- `id` must be greater than zero.
- `age` must fall within a specified range.
- `credit` must not be negative.

Using Reflection, we can extract member names and types and design a generic validation framework.

However, Reflection does not define business rules by itself.

Annotations can be used to specify these rules.

### **Introducing Annotations**

One capability related to Reflection is Annotations, proposed in P3394R4.

Annotations allow metadata to be attached to declarations.

This metadata can then be retrieved through Reflection.

For example:

```cpp
#include <meta>

struct User {
    [[=std::meta::annotate("primary_key")]]
    int id;

    [[=std::meta::annotate("required")]]
    std::string name;
};
```

In this example, annotations are attached to data members.

This metadata can be used for:

- Validation
- Serialization
- Database Mapping
- API Generation
- Dependency Injection

Annotations can be extracted using the following operation:

```cpp
std::meta::annotations_of
```

For annotations with a specific type, the following operation is also available:

```cpp
std::meta::annotations_of_with_type
```

To determine whether a Reflection Value represents an annotation, the following predicate can be used:

```cpp
std::meta::is_annotation
```

An important distinction is that an annotation is not equivalent to an ordinary attribute.

Annotations are part of the metadata model that can be inspected through Reflection.

Furthermore, annotation metadata does not automatically create runtime behavior. The framework must define how this information is consumed.

### **Example: Automatic Registration**

Another important application of Reflection is automatic registration.

Suppose several commands are defined in a program:

```cpp
void create_user();
void delete_user();
void update_user();
```

In a traditional implementation, registration might need to be written manually:

```cpp
registry.add("create_user", create_user);
registry.add("delete_user", delete_user);
registry.add("update_user", update_user);
```

This approach introduces duplicated information in large projects.

Reflection makes it possible to extract function information and generate registration data at compile time.

A framework can use function metadata to construct the registry automatically.

For example, functions with a particular annotation could be selected and registered automatically.

This approach is useful for:

- Command Dispatchers
- Event Handler Registries
- Plugin Metadata
- RPC Endpoint Registration
- Test Registration

An important limitation is that Static Reflection does not automatically provide a dynamic plugin-loading system.

Runtime plugin loading still requires facilities such as operating-system APIs, dynamic libraries, and an appropriate ABI.

## **Function Parameter Reflection**

### **Introducing P3096R12**

One important development in C++26 Reflection is the ability to inspect function parameters.

This capability is addressed by the following proposal:

**P3096R12 — Function Parameter Reflection in Reflection for C++26**

Before this extension, inspecting function declarations alone was insufficient for many frameworks because they also needed information about function parameters.

For example, an RPC framework may need the following information:

- Parameter names
- Parameter types
- Parameter ordering
- Number of parameters
- Parameter annotation metadata

Consider the following function:

```cpp
int calculate(
    int width,
    int height,
    double scale
);
```

A framework can use Reflection to extract information about its parameters.

This is particularly important for automatic API and binding generation.

### **Application in Dependency Injection**

Dependency Injection frameworks generally need to inspect constructors or functions to determine which dependencies must be provided.

For example:

```cpp
class UserService {
public:
    UserService(Database& database, Logger& logger);
};
```

Using parameter reflection, a framework can extract the following information:

- `Database&`
- `Logger&`

It can then retrieve the required dependencies from a container based on their types.

Reflection does not implement or manage the dependency container itself. Instead, it provides the information needed to build such functionality.

### **Application in Binding Generation**

Binding generators need to convert information about C++ function parameters into declarations and interfaces in another language.

For example, suppose we want to expose a C++ function to another programming language.

Reflection can be used to:

- Extract the function name.
- Inspect the return type.
- Identify its parameters.
- Extract each parameter's type.
- Generate metadata.

As a result, a substantial portion of the binding code can be generated automatically.

## **WG21 Standardization Proposals**

Reflection in C++26 is the result of several independent but related proposals submitted to WG21.

Understanding these proposals is useful for learning the architecture of Reflection and distinguishing its core functionality from subsequent extensions.

### **P2996R13**

**P2996R13 — Reflection for C++26**

This proposal is the foundation of the Reflection model in C++26.

Its main capabilities include:

- Introducing the Reflection Operator using `^^`.
- Introducing the Splicer using the `[: ... :]` syntax.
- Introducing `std::meta::info`.
- Defining various Reflection operations.
- Extracting information about types and declarations.
- Inspecting members and base classes.
- Inspecting enum enumerators.
- Extracting names and source information.
- Providing type-transformation facilities.
- Enabling the definition of new aggregates.

This proposal establishes the core architecture of Static Reflection in C++26.

It was approved at the Sofia meeting in June 2025 and incorporated into the working draft.

[Read P2996R13](https://wg21.link/p2996r13?utm_source=chatgpt.com)

### **P3096R12**

**P3096R12 — Function Parameter Reflection in Reflection for C++26**

This proposal extends Reflection capabilities to function parameters.

Its primary goals include:

- Extracting parameter information.
- Inspecting parameter types.
- Supporting Dependency Injection use cases.
- Supporting Binding Generation.
- Improving debugging and logging capabilities.

This proposal was also accepted in June 2025.

[Read P3096R12](https://wg21.link/p3096r12?utm_source=chatgpt.com)

### **P3293R3**

**P3293R3 — Splicing a base class subobject**

This proposal addresses splicing of base class subobjects.

This capability is important when designing tools that work with inheritance and base classes.

For example, some generic frameworks need to inspect base classes structurally and use their Reflection Values in permitted contexts.

This proposal was accepted in June 2025.

[Read P3293R3](https://wg21.link/p3293r3?utm_source=chatgpt.com)

### **P3394R4**

**P3394R4 — Annotations for Reflection**

This proposal introduces the Annotation mechanism into the Reflection model.

Its primary goal is to provide a way to attach metadata to declarations and retrieve that metadata through Reflection.

Important applications include:

- Serialization Metadata
- Required Field Specifications
- Database Mapping
- Validation Rules
- API Generation
- Binding Generation

This proposal was accepted in June 2025.

[Read P3394R4](https://wg21.link/p3394r4?utm_source=chatgpt.com)

### **P3491R3**

**P3491R3 — define_static\_**

This proposal introduces three important facilities for converting data generated during constant evaluation into objects with static storage duration:

- `std::define_static_string`
- `std::define_static_array`
- `std::define_static_object`

These facilities are important for generating metadata and managing the lifetime of compile-time data.

This proposal was accepted in June 2025.

[Read P3491R3](https://wg21.link/p3491r3?utm_source=chatgpt.com)

### **P3560R2**

**P3560R2 — Error Handling in Reflection**

This proposal addresses error handling in Reflection operations.

One of its important design decisions is using exceptions to report Reflection errors during constant evaluation.

As a result, Reflection errors can be reported using the following type:

```cpp
std::meta::exception
```

This proposal was accepted in June 2025.

[Read P3560R2](https://wg21.link/p3560r2?utm_source=chatgpt.com)

### **P3795R2**

**P3795R2 — Miscellaneous Reflection Cleanup**

This proposal addresses refinements and cleanup of Reflection APIs.

Its goal is to resolve remaining inconsistencies and deficiencies across the accepted proposals.

Topics covered include:

- Improving Reflection predicates.
- Providing more direct access to scope information.
- Improving the API related to `data_member_spec`.
- Harmonizing annotations for function parameters.
- Completing several required metafunctions.
- Unifying error-handling mechanisms.

An important detail is that P3795R2 is a later cleanup proposal. Not every change proposed in it should automatically be considered part of the finalized C++26 feature set without checking its standardization status.

For developers, consulting the latest revision and official WG21 status is essential.

[Read P3795R2](https://wg21.link/p3795r2?utm_source=chatgpt.com)

## **Reflection Error Handling**

### **Understanding Reflection Exceptions**

Reflection operations can fail under certain conditions.

For example:

- Requesting a type from a Reflection Value representing a function.
- Extracting information that is not defined for the requested entity.
- Using an invalid Reflection Value in a metafunction.
- Requesting an operation that is incompatible with the access context.

A dedicated exception type is provided for handling these errors:

```cpp
std::meta::exception
```

This type belongs to the `std::meta` namespace.

### **Handling Errors with try and catch**

Since Reflection operates at compile time, Reflection exceptions are also handled during constant evaluation.

For example:

```cpp
#include <meta>

consteval bool is_valid_type(std::meta::info info) {
    try {
        return std::meta::is_class_type(info);
    }
    catch (const std::meta::exception&) {
        return false;
    }
}
```

In this example, if the Reflection operation encounters an error, the exception is handled and `false` is returned.

This approach is useful when building generic Reflection utilities.

An important distinction is that compile-time exceptions should not be confused with runtime exceptions.

Furthermore, the availability of exception handling during constant evaluation does not mean that every runtime exception operation is valid in every compile-time context.

### **Inspecting Error Information**

The `std::meta::exception` type provides facilities for inspecting error information.

These include:

```cpp
what()
u8what()
from()
```

These operations are used to retrieve the error message and information about the operation that produced the error.

For example:

```cpp
#include <meta>

consteval bool inspect_type(std::meta::info info) {
    try {
        return std::meta::is_class_type(info);
    }
    catch (const std::meta::exception& error) {
        auto message = error.what();

        // Handle the reflection error
        return false;
    }
}
```

A professional implementation can use the available error information to define different behaviors for different failure conditions.

### **Reflection Errors vs. Compilation Errors**

Not every Reflection error is necessarily a syntax error.

Some errors occur while evaluating a metafunction during constant evaluation.

These errors may be handled using `std::meta::exception`.

However, if the source code is invalid according to the language rules, an exception cannot make that program valid.

It is therefore important to distinguish between:

- Syntax Errors
- Type Errors
- Constant Evaluation Failures
- Reflection Exceptions
- Linker Errors

## **Reflection Limitations and Important Considerations**

### **Access Control Limitations**

Reflection does not eliminate access-control rules.

If a member has private access, inspecting or using it must follow the rules associated with `access_context` and the relevant context.

Therefore, Reflection should not be assumed to provide unrestricted access to every private member from every part of a program.

This is particularly important when designing general-purpose frameworks.

### **ODR Considerations**

One Definition Rule, or ODR, is an important consideration when working with Reflection.

In C++, definitions of the same entity must comply with the language's ODR requirements.

Reflection does not provide an exemption from these rules.

For example, if Reflection is used to generate new declarations in multiple translation units, the generated declarations must remain compatible with ODR requirements.

This is especially important in:

- Header-only Libraries
- Template Libraries
- Modules
- Generated Types
- Inline Functions

### **Linkage Considerations**

Reflection can extract information about declarations, but this does not eliminate linkage rules.

For example, declarations with external linkage must still comply with the language's linkage requirements.

Similarly, generating a declaration at compile time does not automatically guarantee that all linker requirements have been satisfied.

Code generators should account for:

- External Linkage
- Internal Linkage
- Namespace Scope
- ODR
- Name Collisions
- Declaration Visibility

### **Reflection and Modules**

Reflection is also important when working with C++ Modules.

In module-based projects, developers must distinguish between declarations that are accessible and declarations that are merely present in an implementation.

Reflection should not be considered a mechanism for unrestricted access to the implementation details of another module.

Reachability and visibility play important roles in Reflection operations involving modules.

### **Translation Unit Boundaries**

Reflection is not a mechanism for unrestricted inspection of every source file in a project.

The information available to Reflection depends on translation-unit rules, declaration reachability, and the relevant context.

Therefore, Reflection in one translation unit should not be assumed to automatically expose every declaration defined in other translation units.

When designing large Reflection-based tools, project architecture, modules, and declaration-sharing mechanisms must be considered carefully.

### **Compile-Time Costs**

Reflection generally does not introduce significant runtime overhead. However, this does not mean it is free.

Reflection operations execute at compile time and can increase compilation costs.

For example, if a generic serializer is generated for thousands of types, each containing many members, Reflection processing can significantly increase compilation time.

Factors that affect compilation cost include:

- Number of Reflection queries.
- Number of inspected types.
- Metafunction complexity.
- Number of generated declarations.
- Template instantiation depth.
- Volume of compile-time data.

To reduce costs, developers should:

- Avoid unnecessarily repeating Reflection queries.
- Avoid unnecessary metafunctions.
- Restrict Reflection processing to the types that actually require it.
- Prefer simple and predictable designs.
- Control the number of generated declarations.

### **Code Generation Limitations**

Reflection is not an advanced preprocessor.

It does not allow developers to insert arbitrary text into source code.

Code generation is performed through language constructs defined by the standard.

For example:

- Splicing for using Reflection Values.
- `define_aggregate` for defining aggregates.
- `data_member_spec` for specifying data members.

These mechanisms are fundamentally different from generating raw source-code text.

### **Reflection vs. Macros**

Macros operate during the preprocessing stage.

Reflection, on the other hand, operates within the compile-time language model and works with structural information about declarations.

| Feature                      | Macros                           | Reflection                          |
| ---------------------------- | -------------------------------- | ----------------------------------- |
| Execution phase              | Preprocessing                    | Compile time                        |
| Type awareness               | Limited                          | Yes                                 |
| Member extraction            | No standard structural mechanism | Yes                                 |
| Declaration name extraction  | Based on tokens                  | Yes                                 |
| Type safety                  | Limited                          | Greater                             |
| Code generation              | Token expansion                  | Splicing and declaration generation |
| Language structure awareness | Token level                      | Language entity level               |

Reflection is a suitable replacement for many complex macros.

However, macros remain useful for certain preprocessing tasks, conditional compilation, and token-level manipulation.

### **Reflection vs. Template Metaprogramming**

Template Metaprogramming has existed since C++98 and has become significantly more powerful in newer language versions.

However, Template Metaprogramming alone did not provide a general-purpose way to inspect declarations defined in source code.

Reflection reduces this limitation.

| Feature                                  | Template Metaprogramming | Reflection |
| ---------------------------------------- | ------------------------ | ---------- |
| Compile-time processing                  | Yes                      | Yes        |
| Type inspection                          | Yes                      | Yes        |
| Class declaration inspection             | Limited and non-generic  | Yes        |
| Generic member-name extraction           | No                       | Yes        |
| Type generation                          | Yes                      | Yes        |
| Declaration generation based on metadata | Limited                  | Yes        |

The best approach in modern projects is to combine these capabilities.

Reflection can extract structural information, while Template Metaprogramming remains useful for processing types and implementing generic logic.

### **Runtime Reflection Limitations**

A common misconception is that Reflection in C++26 provides all the capabilities of reflection systems in languages such as Java and C#.

This is incorrect.

Standard Reflection in C++26 is primarily designed for compile-time operations.

For example, it does not provide a general-purpose mechanism to:

- Retrieve the names of all types loaded at runtime.
- Traverse all objects currently present in memory.
- Invoke an arbitrary unknown function based on a user-provided string.
- Create new types dynamically in the same way as dynamic runtime systems.
- Inspect the structure of external objects without a predefined contract.

If such capabilities are required, other mechanisms must be used, such as registries, dynamic loading, or runtime metadata systems.

## **Compiler and Implementation Considerations**

### **Compiler Support**

Since Reflection is a new C++26 feature, compiler support may evolve at different rates.

Furthermore, support for individual Reflection facilities may vary across compiler versions.

It is therefore important to distinguish between:

- Features accepted into the standard.
- Features present in the working draft.
- Experimental compiler features.
- Compiler-specific extensions.
- Features that have not yet been implemented.

The presence of a feature in a WG21 proposal does not automatically mean that every compiler fully supports it.

### **Checking Feature Test Macros**

Feature test macros can be used to check support for standard library features.

For Reflection, the relevant library feature test macro is:

```cpp
__cpp_lib_reflection
```

For example:

```cpp
#include <meta>
#include <version>

#if defined(__cpp_lib_reflection)

    // Reflection support is available

#else

    #error Reflection is not supported

#endif
```

The exact feature test macro value should be checked against the relevant standard version and compiler implementation.

### **Using Compiler Explorer**

Compiler Explorer can be used to experiment with Reflection code.

It allows developers to compile code with different compilers and inspect compilation results.

Experimental Reflection implementations can be explored through projects such as:

- [Bloomberg Clang Reflection](https://github.com/bloomberg/clang-p2996?utm_source=chatgpt.com)
- [Compiler Explorer](https://godbolt.org/?utm_source=chatgpt.com)

An important detail is that experimental compiler implementations may differ from the latest standard revision.

Therefore, code that works with an experimental compiler is not necessarily guaranteed to work unchanged with every future compiler.

## **Design Recommendations for Professional Projects**

### **Choosing Appropriate Reflection Use Cases**

Reflection provides the greatest value when structural type information is needed to generate generic behavior.

Suitable use cases include:

- Generic Serializers
- Object Mappers
- ORMs
- Validation Frameworks
- RPC Frameworks
- Binding Generators
- Automatic Registration
- Metadata Extraction

However, if a simple type only requires a small utility function, introducing Reflection may add unnecessary complexity.

### **Separating Metadata from Business Logic**

Metadata and business logic should ideally remain separate.

For example, an annotation can indicate that a member should participate in serialization. However, the actual validation or conversion logic should be implemented in the appropriate framework layer.

This separation improves maintainability.

### **Designing Public APIs**

When designing public libraries based on Reflection, the following questions should be addressed:

- In which access context is Reflection performed?
- Which members are accessible for inspection?
- How are private members handled?
- Are static members included?
- Are base classes traversed?
- How are nested types handled?
- How are Reflection errors handled?
- Must metadata also be available at runtime?

### **Managing Version Compatibility**

Since Reflection is a new feature, public libraries should consider providing alternatives for compilers without complete support.

For example:

- Use Reflection with supporting compilers.
- Use explicit metadata with older language versions.
- Use external code generation when necessary.
- Provide a shared API for both implementation paths.

This approach prevents a library from becoming dependent on a single compiler.

## **Summary**

Reflection in C++26 is one of the most important additions to the language. It extends the Static Metaprogramming model by allowing programs to extract information about types, functions, members, enums, and other declarations at compile time.

The most important components of this system include:

- `std::meta::info` for representing Reflection Values.
- `^^` for creating Reflection Values.
- `[: ... :]` for splicing.
- `std::meta` for querying and processing Reflection information.
- `define_aggregate` for defining new aggregates.
- `define_static_string` for generating static strings.
- `define_static_array` for generating static arrays.
- `define_static_object` for generating static objects.
- Annotations for attaching metadata to declarations.
- `std::meta::exception` for handling Reflection errors.

These capabilities can reduce the need for many macros and repetitive code while simplifying the implementation of powerful tools such as serializers, ORMs, validators, RPC frameworks, and binding generators.

However, Reflection is not a complete replacement for runtime reflection, dynamic loading, or all preprocessing tools.

Professional use also requires careful consideration of access control, ODR, linkage, modules, constant evaluation, and compilation costs.

Ultimately, the most significant change introduced by Reflection in C++26 is that C++ is evolving from a language with powerful compile-time computation and type-generation capabilities into a language that also supports **structured inspection and generation of actual program declarations at compile time**.

## **References**

The following resources are recommended for further study and for examining the official standardization details.

### **Official WG21 Papers**

- [P2996R13 — Reflection for C++26](https://wg21.link/p2996r13?utm_source=chatgpt.com)
- [P3096R12 — Function Parameter Reflection in Reflection for C++26](https://wg21.link/p3096r12?utm_source=chatgpt.com)
- [P3293R3 — Splicing a base class subobject](https://wg21.link/p3293r3?utm_source=chatgpt.com)
- [P3394R4 — Annotations for Reflection](https://wg21.link/p3394r4?utm_source=chatgpt.com)
- [P3491R3 — define_static\_](https://wg21.link/p3491r3?utm_source=chatgpt.com)
- [P3560R2 — Error Handling in Reflection](https://wg21.link/p3560r2?utm_source=chatgpt.com)
- [P3795R2 — Miscellaneous Reflection Cleanup](https://wg21.link/p3795r2?utm_source=chatgpt.com)

### **Additional Resources**

- [WG21 — C++ Standards Committee](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)
- [Bloomberg Clang P2996 Implementation](https://github.com/bloomberg/clang-p2996?utm_source=chatgpt.com)
- [Compiler Explorer](https://godbolt.org/?utm_source=chatgpt.com)
- [cppreference — C++ Reference](https://en.cppreference.com/?utm_source=chatgpt.com)

**Recommended reading order:** Start with P2996R13 to understand the Reflection architecture. Then study P3096R12, P3293R3, P3394R4, P3491R3, and P3560R2 to explore the additional capabilities. Finally, review P3795R2 to understand subsequent API refinements and cleanup.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>