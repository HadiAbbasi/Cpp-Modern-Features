<div align="center">

[🇺🇸 English](./variadic-friends.md) | [🇮🇷 فارسی](../../fa/cpp26/variadic-friends.md)

</div>

---

# **Variadic Friend Declarations in C++26**

## **Introduction**

**Variadic Friend Declarations** is a small but useful addition to C++26 that allows friendship to be granted to a collection of types through a `Parameter Pack`.

This feature, introduced through the standardization proposal **P2893R3 – Variadic Friends**, addresses a limitation in C++'s friendship mechanism: before C++26, there was no direct way to use a `Parameter Pack` to grant friendship to multiple classes.

To understand why this feature matters, let's first examine the limitations of the previous approach.

## **Understanding Friendship Limitations in Earlier C++ Versions**

In C++, the `friend` keyword allows a class or function to access the `private` and `protected` members of another class.

For example:

```cpp
class A {
    friend class B;

private:
    int value = 10;
};

class B {
public:
    void modify(A& obj) {
        obj.value = 20;
    }
};
```

In this example, class `B` can access the private members of class `A` because it is explicitly declared as a friend.

### **The Problem of Granting Friendship to Multiple Types**

Suppose we have a Class Template that needs to grant friendship to multiple classes.

In earlier C++ versions, we could grant friendship to a single type:

```cpp
template <typename T>
class AccessController {
    friend T;
};
```

However, attempting to use a Variadic Template to accept multiple types resulted in a compilation error:

```cpp
template <typename... Ts>
class AccessController {
    friend Ts...; // Error before C++26
};
```

The reason was that, before C++26, `friend` declarations did not support `Pack Expansion` for introducing multiple friend types.

Consequently, granting friendship to multiple types required alternative approaches, such as writing separate Friend Declarations or redesigning the template structure.

Variadic Friends removes this limitation.

## **Introducing Variadic Friend Declarations**

In C++26, we can use `Pack Expansion` directly in a `Friend Declaration`.

The basic syntax is:

```cpp
template <typename... Ts>
class AccessController {
    friend Ts...;
};
```

In this example, when the Class Template is instantiated, all types contained in the Parameter Pack are declared as friends.

For example:

```cpp
class A;
class B;
class C;

template <typename... Ts>
class AccessController {
    friend Ts...;

private:
    int value = 10;
};

using Controller = AccessController<A, B, C>;
```

For this specialization, the resulting friendship is equivalent to the following three declarations:

```cpp
friend A;
friend B;
friend C;
```

Therefore, classes `A`, `B`, and `C` can all access the private members of the corresponding `AccessController<A, B, C>` specialization.

An important detail is that friendship is not granted to the Class Template universally. Instead, it is granted to the types included in the Parameter Pack of each specialization.

## **Understanding Syntax and Language Rules**

### **Using Pack Expansion**

In Variadic Friends, a `Pack Expansion` is used as a `friend-type-specifier`.

This allows us to use ordinary types, template-dependent types, and even nested types.

For example:

```cpp
template <typename... Ts>
class AccessController {
    friend Ts...;
};
```

We can also introduce multiple friend types in a single declaration:

```cpp
class A;
class B;
class C;

class Controller {
    friend A, B, C;
};
```

This syntax is also valid in C++26.

One important design decision in P2893R3 was to allow multiple friend types to be introduced through a single declaration. Therefore, the feature is not limited to simply adding an ellipsis to an existing declaration.

### **Introducing Template-Dependent Friend Types**

One important application of this feature is introducing friend types derived from template-dependent types.

For example:

```cpp
template <typename T>
class AccessController {
    friend typename T::Access;
};
```

In this example, the nested type `Access` is extracted from the type supplied as the Template Argument.

With Variadic Friends, we can extend this pattern to multiple types:

```cpp
template <typename... Ts>
class AccessController {
    friend typename Ts::Access...;
};
```

In this case, the nested type `Access` of every type in the Parameter Pack is declared as a friend.

Each supplied type must have such a nested type. Otherwise, template instantiation will fail.

### **Combining Multiple Pack Expansions in One Declaration**

One interesting capability of P2893R3 is the ability to use multiple Pack Expansions in a single Friend Declaration.

For example:

```cpp
template <typename... Ts, typename... Us>
class AccessController {
    friend Ts..., Us...;
};
```

In this example, all types contained in both Parameter Packs are declared as friends.

We can also combine nested types with ordinary types:

```cpp
template <typename... Ts, typename... Us>
class AccessController {
    friend typename Ts::Access..., Us...;
};
```

Here, both the nested types obtained from the first Parameter Pack and the direct types from the second Parameter Pack are declared as friends.

## **Understanding the Difference Between Friend Classes and Friend Templates**

To use Variadic Friends correctly, we must distinguish between two different concepts:

- Granting friendship to a class or a collection of classes.
- Granting friendship to a Function Template or Class Template.

These concepts have different syntax and semantics.

### **Granting Friendship to a Class Template**

In C++, we can declare a Class Template as a friend.

For example:

```cpp
template <typename T>
class External;

class Internal {
    template <typename T>
    friend class External;
};
```

In this example, all specializations of the Class Template named `External` can access the private members of `Internal`.

However, Variadic Friends is designed to expand friend types through a Pack Expansion.

For example:

```cpp
template <typename... Ts>
class Internal {
    friend Ts...;
};
```

Unlike the previous example, the types represented by `Ts` are not necessarily Class Templates. They are types supplied as Template Arguments.

### **Granting Friendship to a Function Template**

Granting friendship to a Function Template has already been supported in C++.

For example:

```cpp
class Data {
    template <typename T>
    friend void process(T);
};
```

In this example, the Function Template can access the private members of class `Data`.

However, we should not confuse the functionality introduced by P2893R3 with Variadic Friend Functions.

This proposal introduces Pack Expansion support in Friend Type Declarations. It does not change all the restrictions associated with Friend Function Declarations.

Therefore, the following syntax should not be considered a feature introduced by P2893R3:

```cpp
template <typename... Ts>
class Data {
    friend void process(Ts...); // Not Variadic Friend Type syntax
};
```

This is a Function Declaration with a Parameter Pack and follows its own language rules.

More precisely, the primary purpose of P2893R3 is to grant friendship to multiple class types, not to generate multiple Friend Functions through a Function Template Pack.

## **Understanding Instantiation and Access Control**

### **When Friendship Takes Effect**

Friendship is determined when a Class Template is instantiated, based on the types contained in its Parameter Pack.

For example:

```cpp
class A;
class B;

template <typename... Ts>
class Container {
    friend Ts...;

private:
    int value = 100;
};

using MyContainer = Container<A, B>;
```

In this example, the specialization `Container<A, B>` grants private access to both classes `A` and `B`.

However, simply declaring friendship does not create an object or instantiate the friend types.

This declaration only changes the Access Control rules.

### **Behavior with an Empty Parameter Pack**

An important detail about Pack Expansion is that a Parameter Pack can be empty.

For example:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};

using EmptyContainer = Container<>;
```

In this case, the Pack Expansion produces no Friend Declarations.

Therefore, `Container<>` is perfectly valid and does not introduce any friend types.

### **Behavior with Non-Class Types**

Another important point is that not every type in a Parameter Pack must necessarily be a class.

According to the friendship rules, if a `friend-type-specifier` refers to a type that is not a class type, it is ignored.

For example:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};

using MyContainer = Container<int, double>;
```

This example is valid because the equivalent declarations:

```cpp
friend int;
friend double;
```

are ignored.

However, if an unknown or invalid type appears in the declaration, Name Lookup or Template Instantiation may fail.

For example:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};

// Container<UnknownType> object;
// Error: UnknownType has not been declared
```

In this example, the problem is not related to friendship. The supplied type itself cannot be resolved.

## **Practical Applications of Variadic Friends**

### **Using the Passkey Idiom**

One important application of this feature is extending the Passkey design pattern.

The Passkey idiom allows us to restrict access to a particular operation so that only a specified collection of classes can perform it.

For example, suppose we have a class that provides a sensitive operation and only a few specific classes should be able to invoke it.

A common implementation of this pattern using a single Passkey looks like this:

```cpp
class ServiceA;
class ServiceB;

template <typename T>
class Passkey {
    friend T;

    Passkey() = default;
};

class Service {
public:
    void execute(Passkey<ServiceA>) {
        // Perform the operation
    }

    void execute(Passkey<ServiceB>) {
        // Perform the operation
    }
};
```

In this design, the Passkey constructor is private, and only the friend class can invoke it.

Consequently, other classes cannot easily create a valid Passkey.

However, if we want to design a Passkey for a variable number of classes, the new feature makes the implementation simpler:

```cpp
template <typename... Ts>
class Passkey {
    friend Ts...;

    Passkey() = default;
};

class ServiceA;
class ServiceB;
class ServiceC;

class Service {
public:
    void execute(Passkey<ServiceA>) {
        // Perform the operation
    }

    void execute(Passkey<ServiceB>) {
        // Perform the operation
    }

    void execute(Passkey<ServiceC>) {
        // Perform the operation
    }
};
```

In this example, we can define a single Passkey for a collection of authorized classes.

An important point is that Passkey is only one access-control mechanism. It should not be considered an independent security system. The correctness of this pattern also depends on how constructors, public APIs, and object-creation paths are designed.

### **Using the CRTP Pattern**

Another application mentioned in P2893R3 is combining Variadic Friends with the CRTP pattern.

In CRTP, a Derived Class is passed as a Template Argument to its Base Class.

For example:

```cpp
template <typename Derived>
class Base {
public:
    void update() {
        static_cast<Derived*>(this)->privateValue += 1;
    }
};

class Derived : public Base<Derived> {
    friend class Base<Derived>;

private:
    int privateValue = 0;
};
```

In this example, the Base Class needs friendship to access the private members of the Derived Class.

Now suppose we have a Dispatcher that needs to inherit from multiple Base Classes using a Variadic Template.

In earlier C++ versions, we could use Pack Expansion for inheritance, but we could not directly use the same Pack in a Friend Declaration.

C++26 removes this limitation:

```cpp
template <typename Crtp, typename MsgT>
class Receiver {
public:
    void receive(MsgT) {
        static_cast<Crtp*>(this)->privateValue += 1;
    }
};

template <typename... MsgTs>
class Dispatcher :
    public Receiver<Dispatcher<MsgTs...>, MsgTs>...
{
    friend Receiver<Dispatcher<MsgTs...>, MsgTs>...;

private:
    int privateValue = 0;
};
```

In this example:

- Class `Dispatcher` inherits from multiple `Receiver` classes.
- Each Base Class is instantiated with a different message type.
- Each Base Class has access to the private members of `Dispatcher`.

The important point is that Variadic Friends allows the number of Friend Declarations to match the number of Base Classes in this design.

We should also remember that, in CRTP examples, the types supplied to the Base Classes and Friend Declarations must be compatible. Friendship is established only when the declared type exactly matches the intended class type.

### **Using Tuple and Product-like Abstractions**

One suitable area for using Variadic Friends is designing structures similar to `std::tuple`.

Suppose we have a generic Container that stores a variable number of types.

In such a structure, multiple internal Helper Classes or Components may need access to the Container's private members.

For example:

```cpp
template <typename... Ts>
class Tuple;

template <typename TupleType>
class TupleHelper;

template <typename... Ts>
class Tuple {
    friend TupleHelper<Tuple<Ts...>>;

private:
    // Internal tuple storage
};
```

In this example, a specific Helper has access to the Tuple.

However, if the design requires multiple different Helper types to access the Tuple, we can use Variadic Friends:

```cpp
template <typename... Ts>
class Tuple;

template <typename... Helpers>
class TupleAccess {
    friend Helpers...;

private:
    // Internal access-control mechanism
};
```

This pattern is useful when an abstraction consists of multiple components and we want to designate a collection of types as authorized parts of the system.

However, we should note that the Standard Library's `std::tuple` does not necessarily use this feature. This example simply demonstrates a design pattern for implementing Tuple-like Abstractions.

### **Using Serialization Frameworks**

In Serialization Frameworks, multiple serializers or adapters may need access to a class's private members.

For example:

```cpp
template <typename... Serializers>
class Serializable {
    friend Serializers...;

private:
    int id = 0;
    double value = 0.0;
};
```

In this design, the serializers supplied to the Template can access the private members of `Serializable`.

This approach is useful in Frameworks that provide different serializers for formats such as JSON, XML, or Binary.

However, friendship alone does not implement serialization. It only provides the necessary access to the intended components.

### **Using Non-Member Operators**

When designing certain classes, non-member operators may need friendship to access private members.

For example:

```cpp
class Number {
    friend Number operator+(const Number&, const Number&);

private:
    int value = 0;
};
```

This is a common pattern in C++.

However, Variadic Friends is not directly designed for Pack Expansion in Friend Function Declarations.

Therefore, if the goal is to generate a collection of Friend Operators, we must still use the conventional Template and Function Declaration techniques.

P2893R3 should not be considered a general replacement for Friend Function Templates.

## **Limitations and Important Considerations**

### **The Difference Between Friendship and Inheritance**

A common mistake is treating Friendship as if it were similar to Inheritance.

These two concepts are fundamentally different.

With Inheritance, a Derived Class can use the accessible members of its Base Class.

With Friendship, a specific class is granted access to the private or protected members of another class.

Furthermore, friendship is not automatically inherited by the Derived Classes of a friend.

For example:

```cpp
class A {
    friend class B;

private:
    int value = 10;
};

class B {
};

class C : public B {
public:
    void access(A& obj) {
        // obj.value = 20; // Error
    }
};
```

Even though `C` inherits from `B`, it cannot use the friendship granted to `B`.

This rule remains unchanged with Variadic Friends.

### **Friendship Is Not Automatically Extended to Base and Derived Types**

Suppose a type is declared as a friend.

This does not mean that its Base Classes or Derived Classes are also granted friendship.

Friendship is established only for the types explicitly declared.

Therefore, if multiple related types need access, they must be explicitly included in the Parameter Pack.

### **The Difference Between a Friend Declaration and Template Instantiation**

A Friend Declaration does not create or instantiate the types it introduces.

For example:

```cpp
template <typename... Ts>
class Container {
    friend Ts...;
};
```

Here, the classes contained in `Ts` are simply declared as friends.

This declaration does not create any new objects or instances of those classes.

### **The Importance of Type Matching**

When designing complex Templates, we must ensure that the type introduced in a Friend Declaration is exactly the intended type.

For example:

```cpp
template <typename T>
class Helper;

template <typename T>
class Container {
    friend Helper<T>;
};
```

In this example, only the specialization `Helper<T>` is a friend.

This is different from granting friendship to every specialization of `Helper`.

Therefore, we must not confuse friendship granted to a specific specialization with friendship granted to an entire Class Template.

## **Understanding ODR and Declaration Matching**

The `One Definition Rule (ODR)` continues to apply to Class Templates and their associated Friend Declarations.

Variadic Friends does not remove or replace these rules.

When designing Template-based Headers, we must ensure that declarations of the same Template remain consistent across different Translation Units.

Additionally, in Friend Declarations that refer to template-dependent types, we must pay attention to Name Lookup and the kind of declaration being used.

For example:

```cpp
template <typename T>
class Container {
    friend T;
};
```

This declaration uses a Type Parameter and is valid.

However, the following form is not equivalent:

```cpp
template <typename T>
class Container {
    friend class T; // Error
};
```

The reason is that `class T` is an `elaborated-type-specifier`, and its rules do not allow a Template Type Parameter to be used in this way.

Therefore, when working with Variadic Friends, we must also understand the distinction between `friend T` and `friend class T`.

## **Understanding the Feature-test Macro**

We can use the standard Feature-test Macro to check whether a Compiler supports Variadic Friends.

Its name is:

```cpp
__cpp_variadic_friend
```

Its standardized value is:

```cpp
202403L
```

For example:

```cpp
#if defined(__cpp_variadic_friend) && \
    __cpp_variadic_friend >= 202403L

    // Variadic friends are supported

#else

    // Variadic friends are not supported

#endif
```

This approach is useful when writing libraries that need to work with multiple Compiler versions.

However, the presence of the Macro alone does not guarantee that every Compiler supports every related feature without issues. For sensitive projects, it is also advisable to have compile-time tests.

## **Comparing the Old and New Approaches**

The following table summarizes the main differences between the two approaches:

| Feature                                    | Before C++26          | C++26                                |
| ------------------------------------------ | --------------------- | ------------------------------------ |
| Friend of a specific class                 | Supported             | Supported                            |
| Friend of a Class Template                 | Supported             | Supported                            |
| Multiple friend classes in one declaration | Not supported         | Supported                            |
| Pack Expansion in Friend Type Declarations | Not supported         | Supported                            |
| Multiple Pack Expansions                   | Not supported         | Supported                            |
| Template-dependent nested friend types     | Possible individually | Also possible through Pack Expansion |

## **When Should You Use Variadic Friends?**

This feature is useful when a Class Template needs to grant private access to a collection of types whose number is not fixed at design time.

The most important use cases include:

- Designing Variadic Passkeys for access control.
- Implementing CRTP-based Frameworks.
- Designing Tuple and Product-like Abstractions.
- Building Template-based Serialization Frameworks.
- Designing Containers that use multiple Helper Classes.
- Reducing Boilerplate Code in complex Templates.

On the other hand, if only one or two specific classes need private access, ordinary Friend Declarations are generally more readable.

We should also avoid using this feature merely because it is available. Granting friendship to a large number of types can weaken Encapsulation and increase dependencies between components.

## **Summary**

Variadic Friend Declarations in C++26 are a logical extension of the language's Template and Friendship mechanisms.

Previously, `Pack Expansion` was supported in many language constructs, including Inheritance and `using-declaration`, but Friend Declarations did not support this capability.

The P2893R3 proposal removes this limitation and allows multiple friend types to be introduced through a Parameter Pack.

The main benefit of this feature is reducing Boilerplate Code and simplifying the design of Class Templates that interact with collections of collaborating types.

However, it is important to remember that Variadic Friends is simply a mechanism for granting friendship to multiple types. The fundamental rules of Access Control, ODR, Name Lookup, and Template Instantiation remain unchanged.

## **References and Standardization Resources**

- **Official WG21 Proposal:** [P2893R3 – Variadic Friends](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2893r3.html?utm_source=chatgpt.com)
- **Language Documentation:** [cppreference – Friend declaration](https://cppreference.com/cpp/language/friend?utm_source=chatgpt.com)
- **Proposal Review and Standardization History:** [WG21 Mailing – P2893R3](https://wg21.org/mailing/?group=cwg\&group=direction\&group=ewg\&group=sg14\&group=sg15\&group=sg21\&group=sg6\&group=wg21\&mailing_scope=all\&sort=audience\&sort_direction=asc\&utm_source=chatgpt.com)

Standard version: C++26 | Feature-test macro: \_\_cpp_variadic_friend = 202403L

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>