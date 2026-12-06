<div align="center">

[🇺🇸 English](./forward_like.md) | [🇮🇷 فارسی](../../fa/cpp23/forward_like.md)

</div>

# `std::forward_like`

One of the interesting features introduced in C++23 is `std::forward_like`.

It allows you to **propagate the&#x20;**`const`**,&#x20;**`volatile`**, and reference properties of one type to another expression**.

It is available in the `<utility>` header:

```cpp
#include <utility>
```

Let's understand why we need it and how to use it step by step.

##  First, understand the problem

Consider the following class:

```cpp
#include <iostream>

class Widget {
public:
    void process() & {
        std::cout << "Lvalue\n";
    }

    void process() && {
        std::cout << "Rvalue\n";
    }
};
```

We have two overloads:

- `process() &` is called for lvalues.
- `process() &&` is called for rvalues.

Now, let's write a template function:

```cpp
template<typename T>
void wrapper(T&& value) {
    value.process();
}
```

What is the problem?

Even if we pass an rvalue to this function, the expression `value` inside the function is an lvalue!

Therefore:

```cpp
Widget w;

wrapper(w);        // Lvalue
wrapper(Widget{}); // Also Lvalue!
```

We can solve this problem using `std::forward`:

```cpp
template<typename T>
void wrapper(T&& value) {
    std::forward<T>(value).process();
}
```

Now, the original value category is preserved.

But there is another problem...

##  The problem with forwarding class members

Consider the following class:

```
class Container {
public:
    Widget value;

    Widget& get() & {
        return value;
    }

    const Widget& get() const& {
        return value;
    }

    Widget&& get() && {
        return std::move(value);
    }
};
```

Suppose we want to write a function that returns a class member while preserving the cv-qualifiers and value category of the original object.

For example:

```cpp
Container c;
const Container cc;

auto& a = c.value;
auto& b = cc.value;
```

If we want a generic function that automatically propagates the properties of the original object to its member, we need to handle `const` and lvalue/rvalue categories.

This is where `std::forward_like` comes in.

##  Understanding std::forward_like

The general syntax is:

```
std::forward_like<T>(value);
```

This function propagates the cv-qualifiers and reference category of `T` to the expression represented by `value`.

### Example 1: Lvalue forwarding

```cpp
#include <iostream>
#include <utility>
#include <type_traits>

int main() {
    int x = 10;

    auto&& a = std::forward_like<int&>(x);

    static_assert(
        std::is_same_v<decltype(a), int&>
    );
}
```

In this example:

- `T = int&`
- `x` is an lvalue.
- The result is `int&`.

### Example 2: Converting an lvalue expression into an rvalue expression

```cpp
int x = 10;

auto&& a = std::forward_like<int&&>(x);

static_assert(
    std::is_same_v<decltype(a), int&&>
);
```

Although `x` is an lvalue, `std::forward_like<int&&>` casts it to an xvalue.

### Example 3: Propagating const

```cpp
int x = 10;

auto&& a = std::forward_like<const int&>(x);

static_assert(
    std::is_same_v<decltype(a), const int&>
);
```

Here, `const` is also propagated.

##  Difference between std::forward and std::forward_like

| Feature                                             | `std::forward` | `std::forward_like` |
| --------------------------------------------------- | -------------- | ------------------- |
| Preserves lvalue/rvalue category                    | Yes            | Yes                 |
| Propagates const                                    | Based on T     | Based on T          |
| Designed for perfect forwarding                     | Yes            | No                  |
| Applies one type's properties to another expression | No             | Yes                 |

The important distinction is:

- `std::forward` is designed for perfect forwarding.
- `std::forward_like` is designed to apply the cv-qualifiers and value category of one type to another expression.

##  A real-world application in classes

One of the most useful applications of `std::forward_like` is forwarding class members while preserving the properties of the containing object.

Consider this example:

```cpp
#include <iostream>
#include <utility>
#include <type_traits>

class MyClass {
private:
    int value = 42;

public:
    template<typename Self>
    static decltype(auto) get_value(Self&& self) {
        return std::forward_like<Self>(self.value);
    }
};
```

Let's use it:

```cpp
int main() {
    MyClass obj;

    static_assert(
        std::is_same_v<
            decltype(MyClass::get_value(obj)),
            int&
        >
    );

    static_assert(
        std::is_same_v<
            decltype(MyClass::get_value(std::move(obj))),
            int&&
        >
    );

    const MyClass cobj;

    static_assert(
        std::is_same_v<
            decltype(MyClass::get_value(cobj)),
            const int&
        >
    );
}
```

What happens here?

- If `self` is an lvalue, the member is returned as an lvalue reference.
- If `self` is a const lvalue, the member is returned as a const lvalue reference.
- If `self` is an rvalue, the member is returned as an rvalue reference.

In other words, `std::forward_like` makes the value category and cv-qualifiers of a member consistent with those of its containing object.

##  Practice exercise

Before looking at the answers, try to predict the type of each variable.

```cpp
#include <utility>
#include <type_traits>

int main() {
    int x = 10;

    auto&& a = std::forward_like<int&>(x);
    auto&& b = std::forward_like<int&&>(x);
    auto&& c = std::forward_like<const int&>(x);
    auto&& d = std::forward_like<const int&&>(x);

    // What are their types?
}
```

---

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>