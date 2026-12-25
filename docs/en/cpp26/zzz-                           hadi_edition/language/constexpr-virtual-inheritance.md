<div align="center">

[🇺🇸 English](./constexpr-virtual-inheritance.md) | [🇮🇷 فارسی](../../fa/cpp26/constexpr-virtual-inheritance.md)

</div>

---


# `constexpr`**&#x20;Support for Virtual Inheritance in C++26**

## **Introduction**

One of the long-standing limitations of C++ was that classes using `virtual inheritance` could not be fully evaluated as `constant expressions`. This restriction applied even when all class members, constructors, and operations used during compile-time evaluation satisfied the requirements for `constexpr`.

This limitation was particularly significant when designing classes that use multiple inheritance, because `virtual inheritance` is one of the language's primary mechanisms for managing shared Base Subobjects in complex inheritance hierarchies, especially the `Diamond Inheritance` pattern.

The standardization proposal **P3533R2 – constexpr virtual inheritance** addresses this limitation and enables classes containing `virtual base class` subobjects to participate in compile-time computations.

This feature is part of C++26. It removes a structural restriction from the `constexpr` rules, making it possible to extend `constexpr` usage to more complex class hierarchies.

The most important benefits of this change include:

- The ability to define and use `constexpr` constructors and destructors in classes containing Virtual Bases.
- The ability to construct objects with Virtual Inheritance at compile time.
- The ability to correctly destroy such objects during Constant Evaluation.
- The ability to access Virtual Base members in compile-time computations.
- The ability to use Diamond Inheritance hierarchies in `constexpr` objects.
- Providing a foundation for expanding `constexpr` support in parts of the Standard Library, particularly Streams.

An important point is that this change does not eliminate all Constant Evaluation restrictions. Operations must still comply with the rules for `core constant expression`. Therefore, the presence of Virtual Inheritance alone does not guarantee that every function or operation involving it can be evaluated at compile time.

## **Understanding Virtual Inheritance and the Constant Evaluation Problem**

### **Virtual Inheritance Structure**

In C++, virtual inheritance is used to prevent multiple independent copies of a shared Base Class from being created in a multiple-inheritance hierarchy.

To understand the problem, first consider a simple Diamond structure:

```cpp
struct Base {
    int value = 42;
};

struct Left : Base {
};

struct Right : Base {
};

struct Derived : Left, Right {
};
```

In this structure, `Derived` reaches `Base` through two different inheritance paths. Consequently, two independent Base Subobjects of type `Base` exist inside the `Derived` object.

<img src="assets/cpp26-constexpr-virtual-inheritance-01.jpg" alt="Image" />

This can cause ambiguity when accessing Base Class members:

```cpp
Derived object;

// Error: ambiguous member access
// object.value = 10;
```

Virtual Inheritance can be used to solve this problem:

```cpp
struct Base {
    int value = 42;
};

struct Left : virtual Base {
};

struct Right : virtual Base {
};

struct Derived : Left, Right {
};
```

In this case, `Derived` contains only one Virtual Base Subobject of type `Base`, which can be accessed through either inheritance path.

<img src="assets/cpp26-constexpr-virtual-inheritance-02.jpg" alt="Image" />

Therefore, the following expression is unambiguous:

```cpp
constexpr Derived object{};

static_assert(object.value == 42);
```

This example is valid for Constant Evaluation in C++26. In previous standards, the mere presence of a Virtual Base prevented this structure from being used in Constant Evaluation.

### **The Previous&#x20;**`constexpr`**&#x20;Restriction**

Before C++26, the standard's `constexpr` rules imposed a specific restriction on classes containing Virtual Bases.

Under this restriction, the constructor and destructor of a class containing a Virtual Base could not be `constexpr-suitable`.

This restriction was not related merely to the complexity of a function's implementation or its member initialization. It was a language-level restriction.

For example, the following code was not valid in C++23:

```cpp
struct Base {
    int value = 10;
};

struct Derived : virtual Base {
    constexpr Derived() = default;
};

constexpr Derived object{};
```

Even if the constructor performed no complex operations and all members could be initialized at compile time, the presence of a Virtual Base prevented the class from satisfying the requirements for this kind of Constant Evaluation.

The important point was that this restriction did not depend solely on the complexity of Virtual Inheritance operations at runtime. The class structure itself prevented the use of `constexpr`.

### **Why Virtual Bases Are More Complex at Compile Time**

The primary reason for this restriction was the difference between how Virtual Bases and ordinary Base Classes are managed.

With ordinary inheritance, each inheritance path creates an independent Base Subobject. With virtual inheritance, however, a Virtual Base must be constructed only once in the entire Most-Derived Object.

This introduces special responsibilities during Construction and Destruction.

#### **Virtual Base Ownership Management**

Consider the following inheritance structure:

```cpp
struct Base {
    int value = 10;
};

struct Left : virtual Base {
};

struct Right : virtual Base {
};

struct Derived : Left, Right {
};
```

The class `Derived` is responsible for constructing and destroying the Virtual Base.

If an object is constructed directly from `Left`, `Left` is responsible for initializing the Virtual Base. However, if an object is constructed from `Derived`, `Derived` becomes responsible for its initialization.

Therefore, constructors of intermediate classes cannot independently make the final decision about Virtual Base initialization.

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
    constexpr Right() : Base(20) {}
};

struct Derived : Left, Right {
    constexpr Derived() : Base(100) {}
};
```

When an object of type `Derived` is constructed, the value of the Virtual Base is determined by the constructor of `Derived`:

```cpp
constexpr Derived object{};

static_assert(object.value == 100);
```

In this case, the `Base` initializers in the constructors of `Left` and `Right` are ignored for the final Virtual Base initialization.

This behavior is part of the ordinary construction rules of C++ and is not a new feature introduced by C++26.

#### **Construction Order of Base Subobjects**

Construction order is particularly important in structures involving Virtual Inheritance.

The general rules are as follows:

- Virtual Bases are constructed first, in depth-first, left-to-right traversal order of the declared Base Classes.
- Direct Base Classes are then constructed in the order specified in the Base-Specifier List.
- Non-Static Data Members are constructed next, in their declaration order within the class.
- Finally, the constructor body is executed.

For example:

```cpp
struct VBase {
    constexpr VBase() = default;
};

struct BaseA : virtual VBase {
    constexpr BaseA() = default;
};

struct BaseB : virtual VBase {
    constexpr BaseB() = default;
};

struct Derived : BaseA, BaseB {
    constexpr Derived() = default;
};
```

When an object of type `Derived` is constructed, the Virtual Base `VBase` is constructed first, followed by `BaseA` and `BaseB`, and finally the members belonging to `Derived` are initialized.

During Destruction, the overall order is reversed.

This order must also be correctly maintained during Constant Evaluation because the constructor or destructor of each Subobject may execute other operations whose results depend on that Subobject's state.

#### **Layout Differences Between Ordinary and Virtual Inheritance**

With ordinary inheritance, Base Subobjects exist independently within the object structure.

With Virtual Inheritance, however, the Virtual Base Subobject is part of the final Most-Derived Object structure, and its location depends on the class's ABI and object layout.

To access a Virtual Base, the compiler may use information such as a Virtual Base Offset at runtime.

Therefore, it cannot be assumed that a Virtual Base is always located at a fixed Offset relative to every intermediate Base Subobject.

During Constant Evaluation, the compiler must also be able to identify the Virtual Base and its relationship with the Most-Derived Object without needing to perform calculations based on the physical details of the ABI.

This difference was one of the major reasons why supporting Virtual Inheritance in the Constant Evaluator was complex.

## **Changes in the C++26 Standard**

### **Introduction to P3533R2**

The standardization proposal [P3533R2 – constexpr virtual inheritance](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r2.html?utm_source=chatgpt.com) was published by Hana Dusíková on February 17, 2025.

The primary goal of this proposal was to remove the restriction concerning Virtual Bases from the `constexpr` rules.

The proposal was accepted at the WG21 meeting in June 2025, and its changes were incorporated into the C++26 Working Draft.

The most important change is that the presence of a Virtual Base is no longer, by itself, an obstacle to declaring a class's constructor and destructor as `constexpr`.

As a result, a class using Virtual Inheritance can:

- Have `constexpr` constructors.
- Have `constexpr` destructors.
- Be constructed during Constant Evaluation.
- Be destroyed during Constant Evaluation.
- Use its Virtual Bases in compile-time computations.

### **Changes to the&#x20;**`constexpr-suitable`**&#x20;Concept**

One of the important changes introduced by P3533R2 is the removal of the restriction associated with the `constexpr-suitable` concept.

Before this change, a function had to satisfy specific requirements to be structurally considered `constexpr-suitable`.

One of these requirements was that if the function was a constructor or destructor, its corresponding class must not contain any Virtual Bases.

In the updated rules, this condition has been removed.

Therefore, Virtual Inheritance is no longer considered a structural obstacle to `constexpr` constructors and destructors.

From a language-design perspective, this change is more significant than simply permitting one additional type of constructor. It moves the standard toward distinguishing between the following two concepts:

- **The ability to declare a function as&#x20;**`constexpr`**:** A function can be marked with the `constexpr` specifier.
- **The ability to perform Constant Evaluation:** A particular execution of that function in a given context must satisfy all Constant Expression restrictions.

In other words, declaring a function as `constexpr` does not mean that all its function calls can necessarily be evaluated at compile time.

For example, a function can be correctly declared as `constexpr`, but calling it with arguments that cause an operation forbidden during Constant Evaluation may prevent the call from producing a valid Constant Expression.

### **Allowing Construction During Constant Evaluation**

One of the most important new capabilities is the ability to construct objects containing Virtual Bases at compile time.

Consider the following example:

```cpp
struct Base {
    int value;

    constexpr Base(int v) : value(v) {}
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
};

struct Right : virtual Base {
    constexpr Right() : Base(20) {}
};

struct Derived : Left, Right {
    constexpr Derived() : Base(100) {}
};

constexpr Derived object{};

static_assert(object.value == 100);
```

In C++23, this structure was not valid for Constant Evaluation because of the restriction concerning Virtual Inheritance.

In C++26, however, constructing the `object` instance at compile time is permitted.

An important point is that the Virtual Base's value is still determined according to the ordinary language rules. Since `Derived` is the Most-Derived Class, the value `100` is assigned to the Virtual Base.

### **Allowing Destruction During Constant Evaluation**

Constructing an object during Constant Evaluation is only one part of the process.

For an object to participate in a valid Constant Expression, its destruction must also comply with the Constant Evaluation rules.

In structures involving Virtual Inheritance, the Virtual Base must be destroyed exactly once and at the appropriate time.

The following example demonstrates how `constexpr` destructors can be used in such a structure:

```cpp
struct Base {
    int value;

    constexpr Base(int v) : value(v) {}

    constexpr ~Base() = default;
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
    constexpr ~Left() = default;
};

struct Right : virtual Base {
    constexpr Right() : Base(20) {}
    constexpr ~Right() = default;
};

struct Derived : Left, Right {
    constexpr Derived() : Base(100) {}
    constexpr ~Derived() = default;
};

constexpr int calculate() {
    Derived object{};
    return object.value;
}

static_assert(calculate() == 100);
```

In this example, the `object` is constructed, the Virtual Base's value is read, and the object is then destroyed when its Scope ends.

The Constant Evaluator must manage the correct Destruction order in addition to executing the constructors.

An important point is that declaring a destructor as `constexpr` does not mean it will execute at compile time under all circumstances. Its execution must simply be possible in the relevant context.

### **Managing the Most-Derived Object**

The concept of the Most-Derived Object is essential to understanding how this feature works.

In a Virtual Inheritance hierarchy, the Most-Derived Class is responsible for creating and initializing Virtual Bases.

For example:

```cpp
struct Common {
    int id;

    constexpr Common(int value) : id(value) {}
};

struct A : virtual Common {
    constexpr A() : Common(1) {}
};

struct B : virtual Common {
    constexpr B() : Common(2) {}
};

struct C : A, B {
    constexpr C() : Common(3) {}
};

struct D : C {
    constexpr D() : Common(4) {}
};

constexpr D object{};

static_assert(object.id == 4);
```

In this example, `D` is the Most-Derived Class.

Consequently, the constructor of `D` is responsible for initializing the shared Virtual Base `Common`, and its final value is `4`.

This behavior works exactly as it does during ordinary program execution, including during Constant Evaluation.

### **Accessing Virtual Bases and Type Conversions**

One important aspect of this change is the ability to perform operations involving Virtual Bases during Constant Evaluation.

For example, it is possible to access a shared Virtual Base through intermediate classes and examine the identity of the shared Subobject.

The following example directly uses the core idea presented in P3533R2:

```cpp
struct Common {
    unsigned counter = 0;
};

struct Left : virtual Common {
    constexpr const unsigned& get_counter() const {
        return Common::counter;
    }
};

struct Right : virtual Common {
    constexpr const unsigned& get_counter() const {
        return Common::counter;
    }
};

struct Child : Left, Right {
    unsigned x = 0;
    unsigned y = 0;
};

constexpr Child child{};

static_assert(
    &child.Left::get_counter() ==
    &child.Right::get_counter()
);
```

In this example, both functions access the same shared Virtual Base.

Therefore, the addresses of the References returned by both functions are identical.

This example clearly demonstrates the importance of the new change because the Constant Evaluator must be able to recognize that two different inheritance paths refer to the same Subobject.

Another important point is that allowing Virtual Inheritance during Constant Evaluation does not mean that every Cast becomes permitted.

Every type conversion must still comply with the ordinary C++ rules and Constant Expression restrictions.

For example, a `static_cast` from a Virtual Base to a derived class will not become valid merely because `constexpr` is used if the corresponding conversion is not permitted by the language rules.

Similarly, support for Virtual Inheritance should not be confused with removing independent restrictions concerning `reinterpret_cast` or other operations that are forbidden in Constant Expressions.

## **Advanced Examples**

### **Evaluating Diamond Inheritance at Compile Time**

One of the direct applications of this feature is using Diamond Inheritance in classes that need to be constructed and evaluated at compile time.

The following example demonstrates a more complete structure:

```cpp
struct Entity {
    int id;

    constexpr explicit Entity(int value)
        : id(value) {}

    constexpr ~Entity() = default;
};

struct Printable : virtual Entity {
    constexpr Printable()
        : Entity(10) {}

    constexpr int get_id() const {
        return Entity::id;
    }

    constexpr ~Printable() = default;
};

struct Serializable : virtual Entity {
    constexpr Serializable()
        : Entity(20) {}

    constexpr int get_id() const {
        return Entity::id;
    }

    constexpr ~Serializable() = default;
};

struct Document : Printable, Serializable {
    int version;

    constexpr Document()
        : Entity(100),
          Printable(),
          Serializable(),
          version(1) {}

    constexpr int get_version() const {
        return version;
    }

    constexpr ~Document() = default;
};

constexpr Document doc{};

static_assert(doc.id == 100);
static_assert(doc.version == 1);
static_assert(doc.Printable::get_id() == 100);
static_assert(doc.Serializable::get_id() == 100);
```

In this structure:

- The class `Entity` is used as a Virtual Base.
- Both `Printable` and `Serializable` access the same shared `Entity`.
- The class `Document` is responsible for initializing `Entity`.
- The entire structure can participate in Constant Evaluation.

This pattern is useful for modeling objects that have multiple independent capabilities but need to maintain shared state.

### **Examining Multiple Levels of Virtual Inheritance**

The new support is not limited to a single inheritance level.

Multiple layers of classes containing Virtual Bases can be created, and the final objects can still be constructed at compile time.

```cpp
struct Root {
    int value;

    constexpr explicit Root(int v)
        : value(v) {}

    constexpr ~Root() = default;
};

struct LayerA : virtual Root {
    constexpr LayerA() : Root(1) {}
    constexpr ~LayerA() = default;
};

struct LayerB : virtual Root {
    constexpr LayerB() : Root(2) {}
    constexpr ~LayerB() = default;
};

struct LayerC : LayerA {
    constexpr LayerC() = default;
    constexpr ~LayerC() = default;
};

struct LayerD : LayerB {
    constexpr LayerD() = default;
    constexpr ~LayerD() = default;
};

struct Final : LayerC, LayerD {
    constexpr Final() : Root(99) {}
    constexpr ~Final() = default;
};

constexpr Final object{};

static_assert(object.value == 99);
```

In this example, the shared Virtual Base reaches the final class through multiple inheritance layers.

Despite the complexity of the inheritance paths, only one `Root` Subobject exists in the final object.

This example also demonstrates that intermediate class constructors are not necessarily responsible for initializing the Virtual Base. That responsibility belongs to the Most-Derived Class.

### **Using&#x20;**`constexpr`**&#x20;Member Functions in Virtual Inheritance Structures**

Another important aspect of P3533R2 is that the restriction concerning Virtual Bases should no longer prevent the use of `constexpr` member functions.

For example:

```cpp
struct Base {
    int value = 10;
};

struct Left : virtual Base {
    constexpr int get_value() const {
        return value;
    }
};

struct Right : virtual Base {
    constexpr int double_value() const {
        return value * 2;
    }
};

struct Derived : Left, Right {
};

constexpr Derived object{};

static_assert(object.get_value() == 10);
static_assert(object.double_value() == 20);
```

In this structure, the member functions of the intermediate classes access the shared Virtual Base.

This capability is useful when designing classes that obtain different behaviors through multiple Base Classes.

## **Interaction with Other&#x20;**`constexpr`**&#x20;Features**

### **Relationship with&#x20;**`constexpr`**&#x20;Constructors**

Before C++26, the presence of a Virtual Base prevented a class's constructors and destructors from being `constexpr-suitable`.

The new change removes this obstacle.

As a result, the following constructors can be defined in classes containing Virtual Bases:

- Default Constructor
- Parameterized Constructor
- Copy Constructor
- Move Constructor

However, every constructor must still comply with the ordinary `constexpr` rules.

For example, if a constructor depends on an operation that is not permitted during Constant Evaluation, simply adding `constexpr` will not make it a valid Constant Expression.

### **Relationship with&#x20;**`constexpr`**&#x20;Destructors**

Destructors also benefit from this change.

In Virtual Inheritance structures, the Virtual Base must be destroyed under the responsibility of the Most-Derived Object.

This is important for the Constant Evaluator because it must be able to track the Destruction order of Subobjects and prevent the shared Virtual Base from being destroyed multiple times.

Furthermore, if a destructor uses an operation that is not permitted during Constant Evaluation, calling it can still make the Constant Expression invalid.

### **Relationship with&#x20;**`constexpr`**&#x20;Virtual Functions**

It is important to distinguish between the following two concepts:

- `virtual inheritance`: A mechanism for sharing Base Subobjects.
- `virtual functions`: A mechanism for Dynamic Dispatch.

P3533R2 directly concerns Virtual Inheritance. It does not introduce a new capability for Virtual Functions.

The ability to declare Virtual Functions as `constexpr` has existed since C++20.

The following example demonstrates both concepts together:

```cpp
struct Base {
    constexpr virtual int get_value() const {
        return 10;
    }

    constexpr virtual ~Base() = default;
};

struct Left : virtual Base {
    constexpr int get_value() const override {
        return 20;
    }
};

struct Right : virtual Base {
};

struct Derived : Left, Right {
};

constexpr Derived object{};

static_assert(object.get_value() == 20);
```

In this example, `Base` is a Virtual Base, and `get_value` is also a Virtual Function.

However, these are two independent language features.

An important point is that Dynamic Dispatch during Constant Evaluation must also comply with the restrictions concerning Dynamic Type and the rules for `core constant expression`.

### **Relationship with&#x20;**`std::is_constant_evaluated()`

The `std::is_constant_evaluated()` function, available since C++20, can be used to determine whether an expression is being evaluated during Constant Evaluation.

This functionality is not changed by P3533R2 itself, but it remains useful when designing complex classes that use Virtual Inheritance.

For example:

```cpp
#include <type_traits>

struct Base {
    int value;

    constexpr Base()
        : value(std::is_constant_evaluated() ? 100 : 10) {}
};

struct Left : virtual Base {
    constexpr Left() = default;
};

struct Right : virtual Base {
    constexpr Right() = default;
};

struct Derived : Left, Right {
    constexpr Derived() = default;
};

constexpr Derived object{};

static_assert(object.value == 100);
```

In this example, the `Base` constructor executes during Constant Evaluation and selects the value `100`.

During ordinary program execution, the same constructor can produce a different value.

Therefore, declaring a structure as `constexpr` does not necessarily mean that all execution paths will produce identical results.

## **Practical Applications and Design**

### **Using Classes with Multiple Independent Capabilities**

In object-oriented system design, different Interfaces or Base Classes sometimes need access to the same shared state.

For example, a class may provide the following capabilities simultaneously:

- Serialization
- Validation
- Formatting
- Identification

If all these capabilities depend on a common Base Class, Virtual Inheritance can prevent multiple independent copies of the shared state from being created.

The new C++26 capability allows such structures to be constructed and evaluated at compile time as well.

### **Using Virtual Inheritance in Compile-Time Configuration**

Another application of this feature is designing structures whose configuration is determined at compile time.

For example, an inheritance hierarchy can be created in which shared information is stored in a Virtual Base while different capabilities are provided through intermediate classes.

```cpp
struct Configuration {
    int timeout;

    constexpr explicit Configuration(int t)
        : timeout(t) {}
};

struct NetworkConfig : virtual Configuration {
    constexpr NetworkConfig()
        : Configuration(30) {}
};

struct StorageConfig : virtual Configuration {
    constexpr StorageConfig()
        : Configuration(60) {}
};

struct ApplicationConfig : NetworkConfig, StorageConfig {
    constexpr ApplicationConfig()
        : Configuration(120) {}
};

constexpr ApplicationConfig config{};

static_assert(config.timeout == 120);
```

In this example, the shared configuration is stored only once in the final object.

However, if the only goal is to combine several simple values at compile time, Composition or an ordinary `struct` may provide a simpler and more maintainable design.

### **Impact on the Standard Library**

One of the important motivations behind P3533R2 was to make it possible to expand `constexpr` support in the Standard Library.

Some standard library classes, such as `std::ios_base` and related Stream structures, use Virtual Inheritance.

The previous restriction created a language-level obstacle to extending `constexpr` capabilities for these structures.

Removing this restriction provides a foundation for moving toward the following possibilities:

- Expanding `constexpr` operations in Streams.
- Enabling Constant Evaluation capabilities in `std::stringstream`.
- Providing a foundation for broader compile-time use of Stream Formatting.
- Enabling more `constexpr` capabilities in Exception types associated with `<chrono>`.
- Using `basic_istream_view` in Compile-Time Parsing scenarios.

It is important to note that P3533R2 does not directly make all these Standard Library capabilities `constexpr`.

The proposal only removes the language-level restriction concerning Virtual Inheritance. Making each Standard Library API `constexpr` still requires independent library changes and compliance with the Constant Evaluation restrictions.

## **Limitations and Important Considerations**

### **Constant Expression Restrictions Still Apply**

The most important point is that P3533R2 does not eliminate all Constant Evaluation restrictions.

For example, the following requirements must still be considered:

- Using objects with valid Lifetimes.
- Avoiding reads of uninitialized values.
- Complying with the rules concerning Dynamic Allocation.
- Complying with Pointer and Reference restrictions.
- Avoiding operations that are not permitted in Constant Expressions, such as `reinterpret_cast`.
- Ensuring that all function calls are valid in the relevant context.

Therefore, a class using Virtual Inheritance may be correctly declared with `constexpr`, while a particular operation involving that class may still be invalid during Constant Evaluation.

### **Difference Between&#x20;**`constexpr`**&#x20;and&#x20;**`consteval`

The new capability should not be confused with `consteval`.

The `constexpr` keyword allows a function to be evaluated at compile time when the required conditions are satisfied.

However, `consteval` is used to declare an Immediate Function, and calls to that function must be valid in an Immediate Context.

P3533R2 removes the Virtual Base restriction from the rules concerning `constexpr` suitability. It does not change the nature of `consteval`.

Furthermore, destructors still cannot be declared with `consteval`.

### **Virtual Inheritance and Dynamic Allocation**

Support for Virtual Inheritance does not remove all restrictions concerning memory management.

For example, if a class containing a Virtual Base uses Dynamic Allocation, its allocation and deallocation operations must comply with the Constant Evaluation rules of the relevant standard.

Dynamic Allocation during Constant Evaluation has been available since C++20, but it still has specific restrictions.

Therefore, Virtual Inheritance and Dynamic Allocation must be considered independently.

### **Difference Between Language Support and Compiler Support**

The acceptance of a feature into a standard does not mean that every compiler version will immediately support it.

To use this feature in practice, the following points should be checked:

- Compiler version.
- Whether C++26 language mode is enabled.
- The level of P3533R2 implementation completeness.
- Support for all the patterns used in the code.

Consequently, simply using an option such as `-std=c++26` does not guarantee that all Virtual Inheritance-related Constant Evaluation capabilities have been fully implemented.

### **Checking the Feature-Test Macro**

To detect compiler support for this feature, P3533R2 introduces the following Feature-Test Macro:

```cpp
__cpp_constexpr_virtual_inheritance
```

In the original P3533R2 proposal, the value of this Macro was specified as the placeholder `2025??L`.

During GCC implementation work, the value `202506L` was proposed and used for this Macro. This value should not be considered guaranteed across all implementations without checking the final standard and the compiler documentation.

An example of using the Feature-Test Macro:

```cpp
#if defined(__cpp_constexpr_virtual_inheritance) && \
    __cpp_constexpr_virtual_inheritance >= 202506L

#define HAS_CONSTEXPR_VIRTUAL_INHERITANCE 1

#else

#define HAS_CONSTEXPR_VIRTUAL_INHERITANCE 0

#endif
```

This approach is useful for managing code compatibility across different compilers.

However, the Macro's value should be checked against the official value published by the implementation being used.

### **Common Mistakes When Using This Feature**

Several common mistakes may occur when using this feature:

- Assuming that all functions in a class containing a Virtual Base automatically become evaluable at compile time.
- Assuming that declaring a constructor as `constexpr` makes every operation inside it permissible.
- Forgetting that the Most-Derived Class is responsible for initializing the Virtual Base.
- Assuming that intermediate class constructors can initialize the Virtual Base when constructing the final object.
- Confusing Virtual Inheritance with Virtual Functions.
- Assuming that all Casts involving Virtual Bases are permitted in Constant Expressions.
- Assuming that all `constexpr` capabilities related to Streams are immediately enabled in the Standard Library following the acceptance of P3533R2.

### **Design Recommendations**

Despite the new support, Virtual Inheritance should still be used according to actual design requirements.

This mechanism is useful for sharing a single Base Subobject across multiple inheritance paths. However, it introduces complexity in constructors, Destruction, Object Layout, and the overall class structure.

When designing classes suitable for Constant Evaluation, the following practices are recommended:

- Use simple and predictable constructors whenever possible.
- Properly manage Virtual Base initialization in the Most-Derived Class.
- Ensure that destructors do not use operations that are forbidden during Constant Evaluation.
- Consider Composition as a simpler alternative to inheritance when appropriate.
- Verify class behavior using `static_assert` and compile-time tests.
- Minimize dependencies on ABI details and Object Layout in logic intended for compile-time evaluation.

## **Comparing Behavior Across C++ Versions**

The following table illustrates the differences in Virtual Inheritance support during Constant Evaluation:

| Feature                                                                     | C++23 and Earlier       | C++26                                         |
| --------------------------------------------------------------------------- | ----------------------- | --------------------------------------------- |
| Defining Virtual Inheritance                                                | Allowed                 | Allowed                                       |
| Defining a `constexpr` constructor in a class containing a Virtual Base     | Not allowed             | Allowed                                       |
| Defining a `constexpr` destructor in a class containing a Virtual Base      | Not allowed             | Allowed                                       |
| Constructing an object containing a Virtual Base during Constant Evaluation | Not allowed             | Allowed                                       |
| Destroying such an object during Constant Evaluation                        | Not allowed             | Allowed                                       |
| Compile-time access to Virtual Bases                                        | Structurally restricted | Allowed, subject to Constant Expression rules |
| Using Diamond Inheritance during Constant Evaluation                        | Not allowed             | Allowed                                       |
| Removing other Constant Expression restrictions                             | No                      | No                                            |

The important point is that the primary difference between C++26 and previous versions is the removal of the structural restriction concerning Virtual Bases, not a change to the fundamental rules of Construction, Destruction, or Virtual Inheritance.

## **Compiler Implementation Details**

### **Required Changes to the Constant Evaluator**

Implementing this feature is not simply a matter of removing a compilation error.

The compiler must be able to represent the complete structure of an object containing Virtual Bases within its internal Constant Evaluation model.

For example, in the Clang implementation notes provided in P3533R2, objects are represented using a structure called `APValue`.

The following changes were required to support Virtual Inheritance:

- Allowing `constexpr` functions to be defined in classes containing Virtual Bases.
- Supporting Default Constructors of classes containing Virtual Bases.
- Computing the Dynamic Type of objects during Constant Evaluation.
- Extending the internal `APValue` structure to store Virtual Base information.
- Creating Virtual Base Subobjects during construction of the Most-Derived Object.
- Correctly managing the Destruction of Virtual Bases.
- Managing Zero Initialization of the final object.

These changes demonstrate that the Constant Evaluator must correctly manage the relationship between the final object and its Virtual Bases.

### **Implementation Status in Compilers**

Support for new standard features may vary across different compiler versions.

The following resources can be used to track implementation status:

- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com) for standard feature support in Clang.
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com) for standard feature support in GCC.
- [Official P3533R2 Proposal](https://wg21.link/P3533R2?utm_source=chatgpt.com) for details of the standardization proposal.

Additionally, the [GCC implementation discussion for P3533R2](https://marc.info/?l=gcc-patches\&m=175076428529164\&w=2\&utm_source=chatgpt.com) provides technical details about the effort to implement this feature in GCC.

For practical use in real-world projects, it is recommended to test a small example covering Construction, Virtual Base access, and Destruction with the exact compiler version and language-standard settings intended for the project.

## **Conclusion**

The `constexpr Virtual Inheritance` feature in C++26 is an important development in the language's compile-time programming capabilities.

Before this standard, the presence of a Virtual Base prevented the corresponding constructors and destructors from satisfying the `constexpr-suitable` requirements. This restriction applied even to classes with simple structures and members that were entirely suitable for compile-time evaluation.

The P3533R2 proposal removes this restriction and enables Virtual Inheritance to participate in Constant Evaluation.

The most important results of this change include:

- The ability to construct and destroy classes containing Virtual Bases at compile time.
- Support for Diamond Inheritance structures during Constant Evaluation.
- The ability to manage shared Virtual Bases in the Most-Derived Class.
- The ability to access Virtual Bases through different inheritance paths.
- Removal of the structural Virtual Base restriction from the `constexpr-suitable` rules.
- Providing a foundation for expanding `constexpr` support in the Standard Library.

From a language-design perspective, the significance of this change goes beyond supporting a particular inheritance mechanism. It represents a move toward reducing structural restrictions on `constexpr` and placing greater emphasis on whether the actual operations performed are valid during Constant Evaluation.

As a result, developers can use more complex object-oriented structures at compile time without being forced to redesign them solely to accommodate the previous `constexpr` restrictions.

However, the decision to use Virtual Inheritance should still be based on the software architecture's actual requirements. It should not be adopted merely because `constexpr` support has been added.

## **References and Resources**

- **Primary Standardization Proposals:**
  - [P3533R2 – constexpr virtual inheritance](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r2.html?utm_source=chatgpt.com)
  - [P3533R1 – constexpr virtual inheritance](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r1.html?utm_source=chatgpt.com)
- **Standardization Documents and Adoption Status:**
  - [WG21 Mailing – P3533R2](https://wg21.org/mailing/?utm_source=chatgpt.com)
  - [N5016 – WG21 Sofia 2025 Meeting Minutes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/n5016.pdf?utm_source=chatgpt.com)
- **C++ Language Documentation:**
  - [C++ Draft – constexpr](https://eel.is/c++draft/dcl.constexpr?utm_source=chatgpt.com)
  - [C++ Draft – Constant Expressions](https://eel.is/c++draft/expr.const?utm_source=chatgpt.com)
  - [C++ Draft – Virtual Bases](https://eel.is/c++draft/class.mi?utm_source=chatgpt.com)
  - [C++ Draft – Initialization](https://eel.is/c++draft/class.base.init?utm_source=chatgpt.com)
  - [C++ Draft – Destructors](https://eel.is/c++draft/class.dtor?utm_source=chatgpt.com)
- **Implementation Documentation:**
  - [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
  - [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
  - [GCC P3533R2 Implementation Discussion](https://marc.info/?l=gcc-patches\&m=175076428529164\&w=2\&utm_source=chatgpt.com)














---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>