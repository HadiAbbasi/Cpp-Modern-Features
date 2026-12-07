<div align="center">

[🇺🇸 English](./invoke_r.md) | [🇮🇷 فارسی](../../fa/cpp23/invoke_r.md)

</div>

# `std::invoke_r`

One of the useful features introduced in C++23 is `std::invoke_r`.

It is used to invoke a Callable and convert its return value to a specified type.

It is available in the following header:

```cpp
#include <functional>
```

To fully understand `std::invoke_r`, we first need to understand the concepts of **Callable** and `std::invoke`.

##  First, what is a Callable

In C++, a Callable is anything that can be invoked like a function.

The most common types of Callables are:

**1. Regular Functions**

```cpp
int add(int a, int b) {
    return a + b;
}
```

**2. Lambda Expressions**

```cpp
auto multiply = [](int a, int b) {
    return a * b;
};
```

**3. Function Objects**

```cpp
struct Calculator {
    int operator()(int a, int b) const {
        return a + b;
    }
};
```

**4. Pointer to Member Functions**

```cpp
struct MyClass {
    int get_value() const {
        return 42;
    }
};
```

One of the goals of `std::invoke` is to provide a uniform way to invoke all these different types of Callables.

##  Understanding std::invoke

`std::invoke` was introduced in C++17.

Example:

```cpp
#include <iostream>
#include <functional>

int add(int a, int b) {
    return a + b;
}

int main() {
    auto result = std::invoke(add, 10, 20);

    std::cout << result;
}
```

Output:

```cpp
30
```

Instead of directly calling a function:

```cpp
add(10, 20);
```

We can write:

```cpp
std::invoke(add, 10, 20);
```

But `std::invoke` has another important capability: it can also invoke member functions and access member variables.

Example:

```cpp
#include <iostream>
#include <functional>

class Person {
public:
    int age = 25;

    void say_hello() const {
        std::cout << "Hello!\n";
    }
};

int main() {
    Person p;

    std::invoke(&Person::say_hello, p);

    auto age = std::invoke(&Person::age, p);

    std::cout << age;
}
```

Output:

```txt
Hello!
25
```

##  What is the problem with std::invoke?

Suppose we have a function that returns a `double`:

```cpp
double calculate() {
    return 10.75;
}
```

Now, suppose we want to convert its result to an `int`.

Using `std::invoke`:

```cpp
int result = std::invoke(calculate);
```

This works, but the return type of `std::invoke` is still the original return type of the Callable.

The conversion to `int` happens during variable initialization.

If we want to write a generic function that explicitly specifies the return type, we need another capability.

This is where `std::invoke_r` comes in.

##  Understanding std::invoke_r in C++23

The general syntax is:

```cpp
std::invoke_r<R>(callable, args...);
```

Where:

- `R` is the desired return type.
- `callable` is a function or any other invocable object.
- `args...` are the arguments passed to the Callable.

Example:

```cpp
#include <iostream>
#include <functional>

double calculate() {
    return 10.75;
}

int main() {
    int result = std::invoke_r<int>(calculate);

    std::cout << result;
}
```

**Output:**

```txt
10
```

Notice that this time, the desired result type is specified directly using `std::invoke_r<int>`.

##  Difference between std::invoke and std::invoke_r

| Feature                                 | `std::invoke`      | `std::invoke_r` |
| --------------------------------------- | ------------------ | --------------- |
| Invokes Callables                       | Yes                | Yes             |
| Supports member functions               | Yes                | Yes             |
| Specifies the return type               | No                 | Yes             |
| Converts the result to a specified type | No, not internally | Yes             |
| Introduced in                           | C++17              | C++23           |

Let's compare them with an example:

```cpp
#include <functional>
#include <iostream>

double get_value() {
    return 42.8;
}

int main() {

    auto a = std::invoke(get_value);

    auto b = std::invoke_r<int>(get_value);

    std::cout << a << '\n'; // 42.8
    std::cout << b << '\n'; // 42
}
```

##  An important application of invoke_r in Template Programming

One interesting application of `std::invoke_r` is writing generic functions.

Suppose we want to write a function that accepts any Callable and converts its result to a specified type.

```cpp
#include <functional>
#include <iostream>
#include <utility>

template<typename R, typename F, typename... Args>
R execute(F&& func, Args&&... args) {

    return std::invoke_r<R>(
        std::forward<F>(func),
        std::forward<Args>(args)...
    );
}

int main() {

    auto lambda = [](double x) {
        return x * 2;
    };

    int result = execute<int>(lambda, 10.5);

    std::cout << result;
}
```

Output:

```txt
21
```

Let's understand what happens here:

- `F` represents the Callable type.
- `Args...` represent the argument types.
- `R` specifies the desired return type.
- `std::forward` preserves the value categories of the arguments.
- `std::invoke_r` invokes the Callable and converts its result to `R`.

##  A very important feature: void in invoke_r

One important feature of `std::invoke_r` is that we can specify `void` as the return type.

**Example:**

```cpp
#include <functional>
#include <iostream>

int calculate() {
    std::cout << "Calculating...\n";
    return 100;
}

int main() {

    std::invoke_r<void>(calculate);

}
```

Output:

```txt
Calculating...
```

In this case, the function is executed, but its return value is discarded.

This feature is particularly useful in Generic Programming.

##  Limitations of std::invoke_r

Not every conversion is allowed.

For example:

```cpp
#include <functional>
#include <string>

int get_number() {
    return 42;
}

int main() {

    auto result = std::invoke_r<std::string>(get_number);

}
```

This code is not valid in C++23 because there is no suitable implicit conversion from `int` to `std::string`.

**An important technical detail:**

`std::invoke_r` uses implicit conversion rules to convert the result. It does not perform explicit conversions such as `static_cast`.

Also, when `R` is `void`, the result of the Callable is discarded.

##  Practice Exercise

Before looking at the answer, try to predict the output of each expression.

```cpp
#include <iostream>
#include <functional>

double get_number() {
    return 25.75;
}

int main() {

    auto a = std::invoke(get_number);

    auto b = std::invoke_r<int>(get_number);

    auto c = std::invoke_r<double>(get_number);

    std::invoke_r<void>(get_number);

    std::cout << a << '\n';
    std::cout << b << '\n';
    std::cout << c << '\n';
}
```

---

## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>