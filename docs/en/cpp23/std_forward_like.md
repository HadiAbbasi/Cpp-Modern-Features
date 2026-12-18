<div align="center">

[🇺🇸 English](./std_forward_like.md) | [🇮🇷 فارسی](../../fa/cpp23/std_forward_like.md)

</div>

---

# std::forward_like in C++23

`std::forward_like` is a new Standard Library feature introduced in C++23 that allows the Value Category and CV-Qualifiers of an object to be controlled based on the properties of another Type.

This feature is particularly useful when designing Generic Components, implementing advanced Lambdas, managing Members, designing Wrappers, and working with Explicit Object Parameters introduced in C++23.

To understand why this feature matters, consider a common problem in modern C++ class design: sometimes we need to return a Member or pass it to another function in a way that preserves its `const` qualification and Lvalue or Rvalue category based on the state of the Object that owns it.

In C++20 and earlier versions, implementing this behavior was not always straightforward or readable. C++23 introduces `std::forward_like` to make it possible to transfer selected properties from one Type to another Object.

## Introduction to std::forward_like

The `std::forward_like` function is defined in the standard `<utility>` header and has been available since C++23.

Its general declaration is:

```
template<class T, class U>
constexpr auto&& forward_like(U&& x) noexcept;
```

This function returns a Reference to `x` with selected properties inherited from the Type represented by `T&&`.

More precisely, two properties of `T` are used to determine the resulting Type:

- **CV-Qualification:** If `T` is `const`, the resulting Reference will also be `const`.
- **Value Category:** If `T` is an Lvalue Reference, the result will be an Lvalue Reference; otherwise, the result will be an Rvalue Reference.

An important point is that `std::forward_like` does not create a new Object. Instead, it returns a Reference to the original Object with the desired properties.

## Understanding Value Categories and CV-Qualifiers

To understand how this function works, we first need to review two fundamental C++ concepts.

### Understanding Lvalue and Rvalue

In C++, every Expression belongs to one of the following main Value Categories:

- **Lvalue:** An Expression that identifies an Object with a distinct identity and can generally be used to obtain the Object's Address.
- **Xvalue:** An Expression that identifies an Object with a distinct identity but allows its resources to be transferred.
- **Prvalue:** An Expression that produces a computed value and is generally used to initialize or construct an Object.

The overall classification is:

- Lvalue is a Glvalue.
- Xvalue is a Glvalue.
- Both Xvalue and Prvalue are Rvalues.

When working with `std::forward_like`, the main distinction is between Lvalue and Rvalue because it determines the Reference Category of the returned Expression.

### Understanding CV-Qualifiers

C++ provides two primary Qualifiers for controlling access to Objects:

- `const`: Prevents modification of an Object through the corresponding Reference or Pointer.
- `volatile`: Indicates that accesses should not be optimized like ordinary accesses by the Compiler.

In `std::forward_like`, the `const` Qualifier is examined from the Type template argument.

An important detail is that `volatile` is not transferred from the template argument to the destination Object. However, if the destination Object is already `volatile`, that property is preserved.

## How std::forward_like Works

To understand the function's behavior precisely, let's examine its two Template Parameters:

```
template<class T, class U>
constexpr auto&& forward_like(U&& x) noexcept;
```

The `T` parameter determines the properties of the returned Reference.

The `U` parameter represents the Type of the input Object. Through Type Deduction and Reference Collapsing, its existing properties are preserved.

### Rule 1: Transferring const

If the Type represented by `T` contains `const`, the returned Reference must refer to a `const` Object.

Otherwise, the existing `const` qualification of the destination Object is preserved, but no additional `const` qualification is introduced from `T`.

For example:

```
#include <iostream>
#include <type_traits>
#include <utility>

int main()
{
    int value = 100;

    auto& a = std::forward_like<int&>(value);
    auto& b = std::forward_like<const int&>(value);

    static_assert(std::is_same_v<decltype(a), int&>);
    static_assert(std::is_same_v<decltype(b), const int&>);
}
```

In this example:

- In the first case, the result is `int&`.
- In the second case, the result is `const int&`.

Notice that the original `value` variable is still of type `int`. Its original Type is not modified.

### Rule 2: Transferring Value Category

The second rule determines whether the result is an Lvalue Reference or an Rvalue Reference.

If `T` is an Lvalue Reference, the result will also be an Lvalue Reference.

Otherwise, the result will be an Rvalue Reference.

```
#include <type_traits>
#include <utility>

int main()
{
    int value = 100;

    auto& a = std::forward_like<int&>(value);

    auto&& b = std::forward_like<int>(value);

    static_assert(std::is_same_v<decltype(a), int&>);
    static_assert(std::is_same_v<decltype(b), int&&>);
}
```

In this example:

- The first result is `int&`.
- The second result is `int&&`.

Notice that even when the input argument is an Lvalue, the function can return an Rvalue Reference.

This behavior is similar to what `std::move` does, but there is an important difference that we will examine later.

## Examining the std::forward_like Behavior Table

To better understand these rules, the following table shows different combinations of the template argument and destination Types.

| Template Type `T` | Destination Type `U` | Resulting Type |
| ----------------- | -------------------- | -------------- |
| `int&`            | `int`                | `int&`         |
| `int`             | `int`                | `int&&`        |
| `const int&`      | `int`                | `const int&`   |
| `const int`       | `int`                | `const int&&`  |
| `int&`            | `const int`          | `const int&`   |
| `int`             | `const int`          | `const int&&`  |
| `const int&`      | `const int`          | `const int&`   |
| `const int`       | `const int`          | `const int&&`  |

There is an important detail in this table:

`std::forward_like` combines the `const` qualification of the template argument and the destination Object, while determining the Value Category from the template argument.

For this reason, even if the destination Type is `const`, the function cannot convert it into a non-`const` Reference.

### An Important Note About Reference Collapsing

One of the important C++ mechanisms involved in this feature is Reference Collapsing.

Its rules are:

| Reference Combination | Result |
| --------------------- | ------ |
| `T& &`                | `T&`   |
| `T& &&`               | `T&`   |
| `T&& &`               | `T&`   |
| `T&& &&`              | `T&&`  |

These rules explain why `std::forward_like` can return both Lvalue References and Rvalue References despite using `auto&&` in its return type.

## Difference Between std::forward_like and std::forward

Both functions are used to control how References are forwarded, but they serve different purposes.

### Introduction to std::forward

The `std::forward` function has been available since C++11 and is designed for Perfect Forwarding.

A simplified declaration looks like this:

```
template<class T>
constexpr T&& forward(std::remove_reference_t<T>& t) noexcept;

template<class T>
constexpr T&& forward(std::remove_reference_t<T>&& t) noexcept;
```

In this function, the template argument is typically deduced through Template Argument Deduction from a Forwarding Reference.

For example:

```
#include <iostream>
#include <utility>

void process(int&)
{
    std::cout << "Lvalue\n";
}

void process(int&&)
{
    std::cout << "Rvalue\n";
}

template<class T>
void wrapper(T&& value)
{
    process(std::forward<T>(value));
}

int main()
{
    int x = 10;

    wrapper(x);
    wrapper(20);
}
```

Output:

```
Lvalue
Rvalue
```

In this example, `std::forward` preserves the original Value Category of the argument.

### The Fundamental Difference in Design Goals

With `std::forward`, the goal is to preserve the original argument's Value Category in a function template that uses Perfect Forwarding.

With `std::forward_like`, the goal is to transfer selected properties from another Type to a destination Object.

In other words, `std::forward` makes its decision based on the Type deduced from its own argument, whereas `std::forward_like` uses a separate Type that we explicitly specify as its template argument.

For example:

```
#include <iostream>
#include <utility>

void process(int&)
{
    std::cout << "Lvalue\n";
}

void process(int&&)
{
    std::cout << "Rvalue\n";
}

int main()
{
    int value = 100;

    process(std::forward<int&>(value));

    process(std::forward_like<int>(value));
}
```

Output:

```
Lvalue
Rvalue
```

In the first statement, the template argument is `int&`, so the result is an Lvalue Reference.

In the second statement, the template argument is `int`, so the result is an Rvalue Reference.

### Comparing Their Use Cases

| Feature                               | `std::forward`     | `std::forward_like`                                    |
| ------------------------------------- | ------------------ | ------------------------------------------------------ |
| Standard                              | C++11              | C++23                                                  |
| Primary Purpose                       | Perfect Forwarding | Transferring Reference properties from a template Type |
| Template Argument                     | Typically deduced  | Explicitly specified                                   |
| Transfers Value Category              | Yes                | Yes                                                    |
| Adds const from the template argument | No                 | Yes                                                    |
| Common Use Cases                      | Wrappers           | Members and Objects dependent on an Owner              |

## Difference Between std::forward_like and std::move

Another important distinction is the comparison between this feature and `std::move`.

The `std::move` function has been available since C++11 and converts an Object into an Rvalue.

In fact, this function is essentially equivalent to a `static_cast` to an Rvalue Reference:

```
static_cast<std::remove_reference_t<T>&&>(value);
```

For example:

```
#include <iostream>
#include <utility>

void process(int&)
{
    std::cout << "Lvalue\n";
}

void process(int&&)
{
    std::cout << "Rvalue\n";
}

int main()
{
    int value = 100;

    process(std::move(value));

    process(std::forward_like<int&>(value));
}
```

Output:

```
Rvalue
Lvalue
```

In the example above:

- `std::move` always presents the Object as an Rvalue.
- `std::forward_like<int&>` presents it as an Lvalue Reference.

Therefore, unlike `std::move`, `std::forward_like` can produce both Lvalues and Rvalues.

It can also add `const` to the destination Reference.

An important point is that neither of these functions performs a Move operation by itself. They only change the Value Category of an Expression so that an appropriate Overload can be selected when one exists.

## Examining a Real Problem in Class Design

One of the most important use cases for `std::forward_like` becomes apparent when we need to expose a class Member to other code based on the state of the Object that owns it.

Suppose we have the following class:

```
#include <string>
#include <utility>

class Message
{
private:
    std::string content;

public:
    Message(std::string value)
        : content(std::move(value))
    {
    }

    std::string& get() &
    {
        return content;
    }

    const std::string& get() const &
    {
        return content;
    }

    std::string&& get() &&
    {
        return std::move(content);
    }

    const std::string&& get() const &&
    {
        return std::move(content);
    }
};
```

In this class, we have defined four different Overloads for the `get` function.

The reason is that we want the function's behavior to change according to the state of its owning Object.

For example:

```
Message message("Hello");

std::string& a = message.get();

std::string&& b = std::move(message).get();
```

In the first case, since the Object is an Lvalue, the result is also an Lvalue Reference.

In the second case, since the Object is an Rvalue, the result is an Rvalue Reference.

This design is perfectly valid. However, in classes with many Members or in complex Wrappers, writing and maintaining multiple Overloads can become repetitive and difficult.

In such situations, `std::forward_like` can provide a simpler solution.

## Using std::forward_like to Transfer Owner Properties to a Member

Suppose that instead of directly associating a Member with its Owner, we want to forward an independent Member according to the state of another Object.

For example:

```
#include <iostream>
#include <string>
#include <type_traits>
#include <utility>

int main()
{
    std::string content = "Hello";

    auto& a = std::forward_like<std::string&>(content);

    auto&& b = std::forward_like<std::string>(content);

    static_assert(
        std::is_same_v<decltype(a), std::string&>
    );

    static_assert(
        std::is_same_v<decltype(b), std::string&&>
    );
}
```

In this example, `content` is an independent Object.

However, by selecting the template argument, we can determine the desired behavior of the returned Reference.

This is precisely the idea that makes the feature useful in advanced class design, Lambdas, and Wrappers.

## Using std::forward_like with Explicit Object Parameters

One of the most important features related to `std::forward_like` is Explicit Object Parameter, introduced in C++23.

This feature allows us to receive the Object corresponding to `this` as an explicit function parameter.

For example:

```
#include <iostream>

class Widget
{
public:
    void print(this auto&& self)
    {
        if constexpr (
            std::is_lvalue_reference_v<decltype(self)>
        )
        {
            std::cout << "Lvalue Object\n";
        }
        else
        {
            std::cout << "Rvalue Object\n";
        }
    }
};

int main()
{
    Widget widget;

    widget.print();

    std::move(widget).print();
}
```

Output:

```
Lvalue Object
Rvalue Object
```

In this example, unlike the traditional approach, `this` is received as an explicit parameter.

This feature makes it possible to write Generic Member Functions that can determine the state of their owning Object.

### Combining Explicit Object Parameters with std::forward_like

Now suppose we have a Lambda that receives a variable through Copy Capture.

We want the captured variable to be presented as an Lvalue when the Lambda is invoked as an Lvalue. However, if the Lambda is invoked as an Rvalue, we want that same variable to be presented as an Rvalue to the destination function.

This is exactly one of the primary use cases for `std::forward_like`.

```
#include <iostream>
#include <string>
#include <type_traits>
#include <utility>

void process(std::string&)
{
    std::cout << "Lvalue message\n";
}

void process(std::string&&)
{
    std::cout << "Rvalue message\n";
}

int main()
{
    auto callback = [message = std::string("Hello")]
                    (this auto&& self)
    {
        process(
            std::forward_like<decltype(self)>(message)
        );
    };

    callback();

    std::move(callback)();
}
```

Output:

```
Lvalue message
Rvalue message
```

Let's examine the behavior of this example in more detail.

In the first invocation:

```
callback();
```

The Lambda is an Lvalue, so the `self` parameter has an Lvalue Reference Type.

Consequently:

```
std::forward_like<decltype(self)>(message)
```

returns the `message` variable as an Lvalue Reference.

However, in the second invocation:

```
std::move(callback)();
```

The Lambda is invoked as an Rvalue.

Therefore, `self` has an Rvalue Reference Type, and `std::forward_like` presents the `message` variable as an Rvalue Reference as well.

This behavior allows us to design Lambdas that expose their internal resources appropriately according to their own Value Category.

This capability can be particularly useful when designing Callbacks, one-shot operations, Retry mechanisms, and Resource Management.

## Using std::forward_like in Wrapper Design

Another use case is designing Wrappers that need to transfer the state of an original Object to its internal References.

Suppose we have a Wrapper that stores another Object.

We want access to the internal Object to behave according to the state of the Wrapper itself.

```
#include <iostream>
#include <string>
#include <type_traits>
#include <utility>

class StringWrapper
{
private:
    std::string value;

public:
    explicit StringWrapper(std::string text)
        : value(std::move(text))
    {
    }

    template<class Self>
    decltype(auto) get(this Self&& self)
    {
        return std::forward_like<Self>(self.value);
    }
};

int main()
{
    StringWrapper wrapper("Hello");

    static_assert(
        std::is_same_v<
            decltype(wrapper.get()),
            std::string&
        >
    );

    static_assert(
        std::is_same_v<
            decltype(std::move(wrapper).get()),
            std::string&&
        >
    );
}
```

In this example, we have defined only one `get` function.

However, this function can exhibit different behaviors according to the state of the Object.

- If the Wrapper is an Lvalue, the Member is returned as an Lvalue Reference.
- If the Wrapper is an Rvalue, the Member is returned as an Rvalue Reference.
- If the Wrapper is `const`, the Member is also exposed as `const`.

As a result, we do not need to define multiple separate Overloads for different cases.

An important point is that this example uses `Self` to deduce the Type of the Object and then uses `std::forward_like` to transfer those same properties to the Member.

## Forwarding Actual Members vs. Forwarding Independent Objects

In C++, there is a subtle detail that is essential to understanding the professional use of `std::forward_like`.

Suppose a class contains an actual Member:

```
#include <string>
#include <utility>

class Data
{
public:
    std::string value;

    template<class Self>
    decltype(auto) get(this Self&& self)
    {
        return std::forward_like<Self>(self.value);
    }
};
```

In this example, `value` is an actual Member of the owning Object.

For such Members, C++ provides other mechanisms as well.

For example, in the traditional approach, we can use the following expression:

```
std::forward<decltype(object)>(object).value
```

This expression performs Member Access directly on the forwarded Object.

However, the primary advantage of `std::forward_like` becomes more apparent when the target Object cannot be accessed directly through Member Access.

Such Objects are referred to as Far Objects in the proposal associated with this feature.

Examples include:

- Variables captured by Lambdas.
- Objects stored independently through a Wrapper.
- Resources contained within another structure.
- Data originating from an independent Object but required to follow the Value Category of another owning Object.

In these situations, `std::forward_like` can transfer the Owner's properties to another Object.

## Understanding the Merge Model in std::forward_like

During the design of this feature, three different models for determining Reference Casting behavior were considered:

- Merge Model
- Tuple Model
- Language Model

Ultimately, the Merge Model was selected for `std::forward_like`.

The reason for this choice is that many of the intended use cases require the `const` qualification of the Owner and Member to be combined, while determining the resulting Value Category from the Owner.

### Understanding the Merge Model

Under this model:

- The `const` qualification of the template argument and destination Object is combined.
- The resulting Value Category is determined by the template argument.
- If the Owner is an Lvalue, the result is an Lvalue.
- If the Owner is an Rvalue, the result is an Rvalue.

For example:

| Owner        | Member        | Result        |
| ------------ | ------------- | ------------- |
| `int&`       | `int&&`       | `int&`        |
| `int&&`      | `int&`        | `int&&`       |
| `const int&` | `int&&`       | `const int&`  |
| `int&&`      | `const int&`  | `const int&&` |
| `const int&` | `const int&&` | `const int&`  |

This table demonstrates one of the important differences between the Merge Model and ordinary Reference Collapsing.

The goal is not to merge the Value Categories of the Owner and Member. Instead, the Owner determines the resulting Value Category, while the `const` qualification is considered from both sides.

## Examining a Conceptual Implementation

To better understand how this function works, we can examine a simple conceptual implementation.

However, in real-world projects, we should use the standard library implementation.

```
#include <type_traits>
#include <utility>

template<class T, class U>
constexpr auto&& forward_like(U&& x) noexcept
{
    constexpr bool add_const =
        std::is_const_v<std::remove_reference_t<T>>;

    if constexpr (std::is_lvalue_reference_v<T&&>)
    {
        if constexpr (add_const)
        {
            return std::as_const(x);
        }
        else
        {
            return static_cast<U&>(x);
        }
    }
    else
    {
        if constexpr (add_const)
        {
            return std::move(std::as_const(x));
        }
        else
        {
            return std::move(x);
        }
    }
}
```

In this implementation:

- First, we check whether `T` is `const`.
- Then, we check whether `T&&` becomes an Lvalue Reference after Reference Collapsing.
- Finally, we return the appropriate Reference based on these two properties.

This implementation is designed for ordinary use cases involving Referenceable Types and is not a complete replacement for the declaration and constraints of the standard function.

The important point is that the actual standard implementation is provided in the `<utility>` header, so there is no need to implement it ourselves.

## Limitations and Important Considerations

Despite its various applications, using `std::forward_like` requires attention to several important details.

### It Does Not Perform a Move Operation Directly

The `std::forward_like` function does not perform an independent Move operation.

For example:

```
std::string value = "Hello";

auto&& result = std::forward_like<std::string>(value);
```

In this example, `result` has the Type `std::string&&`.

However, `value` still exists, and its contents have not been transferred merely because this function was called.

A Move operation occurs only when the returned Reference is used in an operation that actually transfers the Object's resources.

### The Possibility of Copying const Objects

An important detail of Move Semantics is that Move Constructors are generally designed for non-`const` Types.

For example:

```
#include <iostream>
#include <string>
#include <utility>

int main()
{
    const std::string value = "Hello";

    auto&& result =
        std::forward_like<const std::string>(value);

    std::string copy = std::move(result);
}
```

In this example, `result` has the Type `const std::string&&`.

However, `std::string` typically provides a Move Constructor with the following signature:

```
std::string(std::string&&);
```

This Constructor cannot accept a `const std::string&&`.

Consequently, when initializing `copy`, the Copy Constructor is generally selected.

Therefore, we should not assume that converting an Object into an Rvalue Reference always results in the Move Constructor being invoked.

### volatile Is Not Transferred from the Template Argument

The `std::forward_like` function does not transfer the `volatile` Qualifier from the template argument to the destination Object.

For example:

```
#include <type_traits>
#include <utility>

int main()
{
    int value = 10;

    auto&& result =
        std::forward_like<volatile int>(value);

    static_assert(
        std::is_same_v<decltype(result), int&&>
    );
}
```

In this example, `volatile` is present in the template argument, but it is not transferred to the resulting Type.

In contrast, if the destination Object is already `volatile`, that property is preserved.

### Pay Attention to Object Lifetime and Dangling References

One of the important risks of using References is creating Dangling References.

The `std::forward_like` function does not manage the Lifetime of the destination Object.

For example:

```
#include <string>
#include <utility>

std::string&& create()
{
    std::string value = "Hello";

    return std::forward_like<std::string>(value);
}
```

This code is dangerous because the function returns a Reference to a local variable that is destroyed when the function finishes executing.

Therefore, when using `std::forward_like`, we must manage the Lifetime of the destination Object correctly.

### It Does Not Change the Original Object's Type

This function does not change the original Type of an Object.

For example, if we have an Object of type `int`, using `std::forward_like<const int&>` does not convert that Object into `const int`.

It only returns a Reference of type `const int&` to that Object.

## Common Mistakes When Using std::forward_like

There are several common mistakes that should be avoided when working with this feature.

**Mistake 1: Assuming std::forward_like is the same as std::move.**

These two functions do not behave identically. `std::move` always produces an Rvalue, whereas `std::forward_like` can produce either an Lvalue or an Rvalue.

**Mistake 2: Assuming this function performs a Move operation.**

This function only casts the Reference. The actual transfer of resources depends on the subsequent operation.

**Mistake 3: Assuming that const from the template argument is always transferred directly to the Object.**

If the destination Object is already `const`, that qualification is preserved even when the template argument is not `const`.

**Mistake 4: Ignoring the Lifetime of the destination Object.**

This function can produce different Reference Categories, but it provides no guarantee that the destination Object will remain valid.

**Mistake 5: Using it unnecessarily in simple code.**

If we only need an ordinary Lvalue Reference or Rvalue Reference, using `std::forward` or `std::move` may be more readable.

## Checking the Feature-Test Macro

To check whether the standard library supports this feature, we can use the following Feature-Test Macro:

```
#include <iostream>
#include <utility>

int main()
{
#ifdef __cpp_lib_forward_like

    std::cout << "std::forward_like is supported\n";

#else

    std::cout << "std::forward_like is not supported\n";

#endif
}
```

The Feature-Test Macro value associated with this feature is:

```
__cpp_lib_forward_like == 202207L
```

Keep in mind that support for a language standard and support for its Standard Library features are not necessarily available at the same time.

Therefore, even if a Compiler supports C++23, we should also check the version of the Standard Library being used.

## Summary

`std::forward_like` is a useful Standard Library feature introduced in C++23 that allows selected properties of one Type to be transferred to a Reference to another Object.

This function is particularly useful when designing Generic Classes, Wrappers, advanced Lambdas, and components that use Explicit Object Parameters.

Its most important characteristics include:

- Transferring the Value Category from the template argument to the destination Object.
- Adding `const` when it is present in the template argument.
- Preserving existing `const` qualification on the destination Object.
- Supporting both Lvalue References and Rvalue References.
- Eliminating the need for multiple Overloads in some Generic designs.
- Making it possible to forward variables that are not directly Members of an Object.

Ultimately, it is important to understand that `std::forward_like` is not a replacement for `std::forward` or `std::move`. It is a complementary tool designed to solve a different problem.

When designing advanced C++ libraries and Components, this feature can make complex Reference Forwarding code more readable, concise, and maintainable.

## References

- [cppreference – std::forward_like](https://en.cppreference.com/w/cpp/utility/forward_like)
- [WG21 – P2445R1: std::forward_like](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2445r1.pdf)
- [cppreference – C++23](https://en.cppreference.com/w/cpp/23)
- [cppreference – Compiler Support for C++23](https://en.cppreference.com/w/cpp/compiler_support/23)

Correct the technical claims about volatileClarify the forwarding reference deduction rules

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>