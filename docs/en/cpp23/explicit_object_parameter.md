<div align="center">

[🇺🇸 English](./explicit_object_parameter.md) | [🇮🇷 فارسی](../../en/cpp23/explicit_object_parameter.md)

</div>

---

# Explicit Object Parameter in C++23

## Introduction

One of the interesting and practical changes introduced in the C++23 standard is a feature called **Explicit Object Parameter**, commonly known as **Deducing `this`**.

This feature allows us to explicitly declare a parameter representing the object on which a member function is invoked.

To better understand this feature, we should first examine how member functions work in earlier C++ standards.

Normally, when we invoke a member function on an object, the compiler implicitly passes the calling object to the function.

For example:

```
#include <iostream>

class Widget {
public:
    void print() const {
        std::cout << "Hello from Widget\n";
    }
};

int main() {
    Widget widget;
    widget.print();
}
```

In this example, when `print()` is called, the `widget` object is implicitly made available to the function.

The compiler must know which object the member function was invoked on so that it can access the members of that particular object.

To access this object inside a member function, we use the `this` keyword.

```
class Widget {
private:
    int value = 42;

public:
    void print() const {
        std::cout << this->value << '\n';
    }
};
```

In this case, `this` is a pointer to the current object.

However, this approach has a limitation: the type of the calling object is handled implicitly, and we cannot directly access it as an ordinary function parameter.

Explicit Object Parameter addresses this limitation.

## Introduction to Explicit Object Parameter

In C++23, we can declare the calling object as the first parameter of a member function.

To do this, we use the `this` keyword before the parameter type.

```
class Widget {
public:
    void print(this Widget& self) {
        std::cout << "Hello from Widget\n";
    }
};
```

In this example:

- `this Widget&` specifies that the first parameter represents the calling object.
- `self` is the parameter name we choose to access that object.
- Unlike the traditional approach, the calling object is now available as a named parameter inside the function body.

An important point is that explicitly declaring the parameter does not change how we normally call the function.

```
int main() {
    Widget widget;

    widget.print();
}
```

We can also invoke the function using the class name and pass the object as its first argument:

```
Widget::print(widget);
```

Both forms are valid.

### Differences from Traditional Member Functions

To better understand the difference, consider the following two implementations:

```
class Traditional {
public:
    void print() const {
        std::cout << "Traditional\n";
    }
};

class Explicit {
public:
    void print(this const Explicit& self) {
        std::cout << "Explicit\n";
    }
};
```

In the first class, the calling object is made available implicitly.

In the second class, the calling object is explicitly available as a parameter named `self`.

Both functions can be called in the usual way:

```
Traditional traditional;
Explicit explicitObject;

traditional.print();
explicitObject.print();
```

This feature is not merely a syntactic change. It introduces new possibilities that we will explore throughout this document.

## Understanding Deducing this

The term Deducing `this` primarily refers to cases where the type of an Explicit Object Parameter is deduced through Template Argument Deduction.

For example:

```
class Widget {
public:
    template <typename Self>
    void print(this Self&& self) {
        std::cout << "Hello from Widget\n";
    }
};
```

In this example, the compiler deduces the type of `Self`.

Importantly, `Self` can carry information about:

- The actual type of the object.
- Its `const` qualification.
- Its `volatile` qualification.
- Its Value Category, meaning whether the object is an Lvalue or an Rvalue.

This is one of the most important advantages of Explicit Object Parameter.

### Understanding Self Type Deduction

Consider the following class:

```
class Widget {
public:
    template <typename Self>
    void inspect(this Self&& self) {
        // Inspect the object
    }
};
```

Now, consider invoking the function with different kinds of objects:

```
Widget widget;
const Widget constWidget;

widget.inspect();
constWidget.inspect();
std::move(widget).inspect();
```

The deduced types of `Self` are as follows:

| Function Call                 | Deduced `Self` Type | Final Type of `self` |
| ----------------------------- | ------------------- | -------------------- |
| `widget.inspect()`            | `Widget&`           | `Widget&`            |
| `constWidget.inspect()`       | `const Widget&`     | `const Widget&`      |
| `std::move(widget).inspect()` | `Widget`            | `Widget&&`           |

This behavior results from the combination of Template Argument Deduction and Reference Collapsing.

To understand it better, we need to know that when a function parameter is declared as `Self&&`, if the argument is an Lvalue, `Self` is deduced as an Lvalue Reference.

Consequently, Reference Collapsing takes place:

| Self             | Self&&           |
| ---------------- | ---------------- |
| `Widget&`        | `Widget&`        |
| `Widget&&`       | `Widget&&`       |
| `const Widget&`  | `const Widget&`  |
| `const Widget&&` | `const Widget&&` |

Therefore, combining `Self&&` with template argument deduction allows the function to preserve the original Value Category and Qualifiers of the calling object.

## Explicit Object Parameter vs. Traditional this

In the traditional approach, `this` is a pointer to the current object.

However, with Explicit Object Parameter, a variable such as `self` is an ordinary named function parameter that can be a Reference or even an object of the class type.

For example:

```
class Widget {
public:
    void traditional() {
        this->doSomething();
    }

    void explicitObject(this Widget& self) {
        self.doSomething();
    }

private:
    void doSomething() {
        std::cout << "Working...\n";
    }
};
```

In the first function, we use the implicit `this` pointer.

In the second function, we use the explicit `self` parameter.

There is another important difference:

Inside a function with an Explicit Object Parameter, the traditional `this` pointer cannot be used.

For example, the following code is invalid:

```
class Widget {
public:
    void print(this Widget& self) {
        // Error: this is not available here
        std::cout << this->value;
    }

private:
    int value = 10;
};
```

Instead, we must use the explicit parameter:

```
class Widget {
public:
    void print(this Widget& self) {
        std::cout << self.value;
    }

private:
    int value = 10;
};
```

Note that Explicit Object Parameter functions are still member functions. Therefore, they retain the same access to private class members as other member functions.

## Types of Explicit Object Parameters

One of the important characteristics of this feature is that we can choose the type of the explicit parameter.

The parameter does not necessarily have to be a template. We can specify its type directly.

### Using an Lvalue Reference

```
class Widget {
public:
    void print(this Widget& self) {
        std::cout << self.value;
    }

private:
    int value = 42;
};
```

In this case, the function can only be called on non-`const` Lvalue objects.

```
Widget widget;
widget.print();

const Widget constWidget;
// constWidget.print(); // Error

// Widget{}.print(); // Error
```

### Using a Const Lvalue Reference

```
class Widget {
public:
    void print(this const Widget& self) {
        std::cout << self.value;
    }

private:
    int value = 42;
};
```

This allows the function to work with both `const` and non-`const` Lvalue objects.

```
Widget widget;
const Widget constWidget;

widget.print();
constWidget.print();
```

### Using an Rvalue Reference

```
class Widget {
public:
    void process(this Widget&& self) {
        std::cout << "Processing rvalue\n";
    }
};
```

In this case, the function can only be invoked on non-`const` Rvalues.

```
Widget widget;

// widget.process(); // Error

std::move(widget).process();
Widget{}.process();
```

### Passing by Value

One interesting capability of Explicit Object Parameter is that we can receive the object itself by value.

```
class Widget {
public:
    void process(this Widget self) {
        std::cout << "Processing a copy\n";
    }
};
```

In this case, when the function is called, `self` is an independent object.

Therefore, modifications made to `self` do not directly affect the original object.

```
Widget widget;

widget.process();
```

However, we should remember that passing by value may involve copying or moving the object. This may not be an appropriate choice for large classes or classes that manage resources.

It is also possible to use Move Semantics to transfer an object into the parameter.

## Eliminating Code Duplication Between Const and Non-Const Member Functions

One important application of Explicit Object Parameter is eliminating duplicated code in functions that differ only in whether the calling object is `const`.

Suppose we have a class that provides a function for accessing one of its internal members.

With the traditional approach, we may need to define two similar overloads:

```
class Container {
private:
    std::vector<int> data;

public:
    int& at(std::size_t index) {
        return data.at(index);
    }

    const int& at(std::size_t index) const {
        return data.at(index);
    }
};
```

As you can see, the bodies of both functions are almost identical.

Their only differences are the `const` qualification of the function and the return Reference type.

This kind of code duplication can create maintenance and development difficulties in larger classes.

Using Explicit Object Parameter, we can combine both functions into a single function template.

```
#include <iostream>
#include <vector>

class Container {
private:
    std::vector<int> data{10, 20, 30};

public:
    template <typename Self>
    decltype(auto) at(this Self&& self, std::size_t index) {
        return std::forward<Self>(self).data.at(index);
    }
};

int main() {
    Container container;

    container.at(0) = 100;

    const Container constContainer;

    std::cout << container.at(0) << '\n';
    std::cout << constContainer.at(0) << '\n';
}
```

In this example, the `at()` function works with both `const` and non-`const` objects.

The important details in this implementation are the use of two features:

- `decltype(auto)` for precise return type deduction.
- `std::forward<Self>` for preserving the Value Category of the calling object.

### Why Use decltype(auto)?

Suppose our function is defined as follows:

```
template <typename Self>
auto at(this Self&& self, std::size_t index) {
    return self.data.at(index);
}
```

In this case, using `auto` causes the return type to be deduced by value, so the Reference qualification of the returned value is not preserved.

However, when we use `decltype(auto)`, the return type is deduced according to the exact rules of `decltype`.

Consequently:

- For a non-`const` object, the return type will be `int&`.
- For a `const` object, the return type will be `const int&`.

This distinction is particularly important for functions that act as getters or provide access to internal class members.

### Why Use std::forward?

In this example, `self` is a named variable.

Even if its type is `Widget&&`, the expression `self` itself is an Lvalue inside the function body.

Therefore, if we want to preserve the original Value Category of the object, we must use `std::forward<Self>`.

In this example, using `std::forward` allows us to use the object in subsequent expressions while preserving its original Value Category.

However, forwarding is not always necessary for simple member access. It becomes important when we need to preserve the object's Value Category in subsequent function calls.

## Replacing Ref-Qualified Overloads

In previous C++ standards, we could use Ref Qualifiers to control whether a member function could be called on an Lvalue or an Rvalue.

For example:

```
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

In this implementation, the first function can only be invoked on Lvalues, while the second can only be invoked on Rvalues.

With Explicit Object Parameter, we can implement similar behavior using a template.

```
#include <iostream>
#include <type_traits>

class Widget {
public:
    template <typename Self>
    void process(this Self&& self) {
        if constexpr (std::is_lvalue_reference_v<Self>) {
            std::cout << "Lvalue\n";
        }
        else {
            std::cout << "Rvalue\n";
        }
    }
};

int main() {
    Widget widget;

    widget.process();
    std::move(widget).process();
}
```

In this example:

- If the calling object is an Lvalue, `Self` is deduced as an Lvalue Reference.
- If the calling object is an Rvalue, `Self` is deduced as a non-Reference type.

Therefore, we can use `if constexpr` to implement different behavior for each case.

An important point is that Explicit Object Parameter is not a complete replacement for all Ref Qualifier functionality. Instead, it provides another way to control function behavior based on the type and Value Category of the calling object.

## An Important Application in CRTP

One interesting application of Explicit Object Parameter is simplifying the CRTP design pattern.

CRTP, or Curiously Recurring Template Pattern, is a well-known C++ technique in which a derived class passes itself as a template parameter to its base class.

For example:

```
#include <iostream>

template <typename Derived>
class Base {
public:
    void interface() {
        static_cast<Derived&>(*this).implementation();
    }
};

class Widget : public Base<Widget> {
public:
    void implementation() {
        std::cout << "Widget implementation\n";
    }
};

int main() {
    Widget widget;

    widget.interface();
}
```

In this approach, the base class uses `static_cast` to access functionality provided by the derived class.

This pattern has many applications, but one important limitation is that the base class must be a template and receive the derived class type.

Explicit Object Parameter can simplify many of these scenarios.

### Implementation Without CRTP

```
#include <iostream>

class Base {
public:
    template <typename Self>
    void interface(this Self& self) {
        self.implementation();
    }
};

class Widget : public Base {
public:
    void implementation() {
        std::cout << "Widget implementation\n";
    }
};

class Button : public Base {
public:
    void implementation() {
        std::cout << "Button implementation\n";
    }
};

int main() {
    Widget widget;
    Button button;

    widget.interface();
    button.interface();
}
```

In this example, the `Base` class no longer needs to be a template.

The actual type of the calling object is automatically deduced through the `Self` parameter.

For example, when the function is invoked on a `Widget` object, `Self` is deduced as `Widget&`.

When it is invoked on a `Button` object, `Self` is deduced as `Button&`.

As a result, the base class can access derived-class members without having prior knowledge of the derived class type.

### Advantages of This Approach

- Eliminates the need for the base class to be a template.
- Reduces the complexity of the CRTP structure.
- Reduces the dependency of the base class on the derived class.
- Allows a single base class to be reused with different types.
- Preserves the ability to use Static Polymorphism.

### Important Limitation

We should remember that Explicit Object Parameter alone is not a replacement for virtual functions or Runtime Polymorphism.

In this approach, function calls are resolved based on the type deduced at compile time.

Also, in the example above, the derived type must make its `implementation()` function accessible to the base class. If this function is unavailable, a compilation error occurs when the function template is instantiated.

We can use Concepts to enforce this requirement.

```
#include <concepts>
#include <iostream>

template <typename T>
concept HasImplementation = requires(T& object) {
    object.implementation();
};

class Base {
public:
    template <typename Self>
        requires HasImplementation<Self>
    void interface(this Self& self) {
        self.implementation();
    }
};

class Widget : public Base {
public:
    void implementation() {
        std::cout << "Widget implementation\n";
    }
};
```

In this example, the `HasImplementation` concept specifies that the deduced type must provide an `implementation()` member.

## An Important Application in Recursive Lambdas

One of the most interesting capabilities of Explicit Object Parameter is the ability to write Recursive Lambdas without requiring `std::function`.

In previous C++ standards, a Lambda could not directly invoke itself using the name of the variable to which it was assigned.

For example:

```
auto factorial = [](int n) {
    // How can this lambda call itself?
};
```

At the time the Lambda is defined, the variable `factorial` is not yet available within the Lambda's body.

Different approaches existed to solve this problem.

One common approach was using `std::function`.

```
#include <functional>
#include <iostream>

int main() {
    std::function<int(int)> factorial;

    factorial = [&factorial](int n) -> int {
        if (n <= 1) {
            return 1;
        }

        return n * factorial(n - 1);
    };

    std::cout << factorial(5) << '\n';
}
```

This approach works, but it may introduce additional overhead associated with Type Erasure and Indirect Calls.

Additionally, the Lambda depends on the variable that stores it.

With Explicit Object Parameter, we can solve this problem more simply.

### Implementing a Recursive Lambda with Explicit Object Parameter

```
#include <iostream>

int main() {
    auto factorial = [](this auto&& self, int n) -> int {
        if (n <= 1) {
            return 1;
        }

        return n * self(n - 1);
    };

    std::cout << factorial(5) << '\n';
}
```

**Output**

```
120
```

In this example, `this auto&& self` makes the Lambda object itself available as an explicit parameter inside the Lambda body.

The interesting point is that `self` actually represents the Closure object associated with the Lambda.

Therefore, when we write:

```
self(n - 1)
```

we are effectively invoking the same Lambda again.

Notice that we do not need to pass the Lambda to itself as an argument.

The initial invocation remains completely ordinary:

```
factorial(5);
```

### Implementing Fibonacci with a Recursive Lambda

```
#include <iostream>

int main() {
    auto fibonacci = [](this auto&& self, int n) -> int {
        if (n <= 1) {
            return n;
        }

        return self(n - 1) + self(n - 2);
    };

    for (int i = 0; i < 10; ++i) {
        std::cout << fibonacci(i) << ' ';
    }
}
```

**Output**

```
0 1 1 2 3 5 8 13 21 34
```

From an algorithmic perspective, this implementation still has exponential time complexity. Explicit Object Parameter does not automatically improve the algorithm's complexity.

Its primary advantage is eliminating the need for `std::function` and simplifying the structure of Recursive Lambdas.

### Comparison with Passing a Lambda to Itself

In previous C++ standards, we could also implement recursion using a Generic Lambda.

```
#include <iostream>

int main() {
    auto factorial = [](auto&& self, int n) -> int {
        if (n <= 1) {
            return 1;
        }

        return n * self(self, n - 1);
    };

    std::cout << factorial(factorial, 5) << '\n';
}
```

This approach works correctly, but it has a drawback in how the function is invoked.

We must pass the Lambda itself as the first argument:

```
factorial(factorial, 5);
```

Using Explicit Object Parameter eliminates this requirement:

```
auto factorial = [](this auto&& self, int n) -> int {
    return n <= 1 ? 1 : n * self(n - 1);
};
```

As a result, the invocation syntax becomes more natural and simpler.

## Applications in Operator Overloading

Explicit Object Parameter can also be useful when defining overloaded operators.

One useful scenario involves implementing operators whose behavior must depend on the type and characteristics of the calling object.

For example, suppose we want a class with a Subscript operator that works with both `const` and non-`const` objects.

```
#include <iostream>
#include <vector>

class Container {
private:
    std::vector<int> data{10, 20, 30};

public:
    template <typename Self>
    decltype(auto) operator[](this Self&& self, std::size_t index) {
        return std::forward<Self>(self).data[index];
    }
};

int main() {
    Container container;

    container[0] = 100;

    const Container constContainer;

    std::cout << container[0] << '\n';
    std::cout << constContainer[0] << '\n';
}
```

In this example, we have a single implementation for accessing the class's internal elements.

The return type is also determined according to whether the calling object is `const`.

However, when using this approach, we must pay attention to the rules and requirements of the specific operator and Overload Resolution.

## Applications in Object Comparisons

Another application of Explicit Object Parameter is implementing comparison operations while taking the type of the calling object into account.

For example:

```
#include <iostream>
#include <type_traits>

class Value {
private:
    int value;

public:
    explicit Value(int v) : value(v) {}

    template <typename Self>
    bool isPositive(this Self&& self) {
        return self.value > 0;
    }
};

int main() {
    Value value(10);

    std::cout << std::boolalpha;
    std::cout << value.isPositive() << '\n';
}
```

In this example, the `isPositive()` function can implement different behaviors depending on the type of the calling object.

However, for such a simple example, there is no need for a template. We could define the function as an ordinary member function instead.

The advantage of this feature becomes more apparent when implementing shared comparison or processing operations for multiple derived types.

## Using Concepts to Constrain Self

Since Explicit Object Parameter can be a template parameter, we can use Concepts to constrain the type of the calling object.

For example, suppose we want a function that can only be used with classes that have a member named `value`.

```
#include <concepts>
#include <iostream>

template <typename T>
concept HasValue = requires(T& object) {
    object.value;
};

class Widget {
public:
    int value = 42;

    template <typename Self>
        requires HasValue<Self>
    void print(this Self&& self) {
        std::cout << self.value << '\n';
    }
};

int main() {
    Widget widget;

    widget.print();
}
```

In this example, the `HasValue` concept specifies that the deduced type must have a member named `value`.

This capability is particularly useful when designing Generic Libraries and implementing interfaces based on Compile-Time Polymorphism.

## Using Explicit Object Parameter with Derived Classes

One important characteristic of Explicit Object Parameter is that the deduced type does not necessarily have to be the same as the class in which the function is defined.

In fact, if a member function is defined in a base class and invoked on an object of a derived class, the compiler can deduce the derived class type.

```
#include <iostream>
#include <type_traits>

class Base {
public:
    template <typename Self>
    void print(this Self&& self) {
        if constexpr (std::is_same_v<
                          std::remove_cvref_t<Self>,
                          Base>) {
            std::cout << "Base\n";
        }
        else {
            std::cout << "Derived\n";
        }
    }
};

class Derived : public Base {
};

int main() {
    Base base;
    Derived derived;

    base.print();
    derived.print();
}
```

**Output**

```
Base
Derived
```

In this example, the `print()` function is defined only once in the `Base` class.

However, when we invoke it on a `Derived` object, `Self` is deduced as `Derived&`.

This is one of the important reasons for using Explicit Object Parameter in Generic Programming designs.

However, this does not mean that every inheritance scenario can be used without restrictions. The usual rules concerning access control, ambiguity in base classes, and Overload Resolution still apply.

## Differences from Virtual Functions

An important point when using Explicit Object Parameter is that a member function with an Explicit Object Parameter cannot be virtual.

For example, the following code is invalid:

```
class Base {
public:
    virtual void print(this Base& self);
};
```

Therefore, if we need Runtime Polymorphism, we must continue using ordinary Virtual Functions.

For example:

```
#include <iostream>

class Base {
public:
    virtual void print() const {
        std::cout << "Base\n";
    }

    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void print() const override {
        std::cout << "Derived\n";
    }
};
```

In this example, the appropriate function is selected based on the actual type of the object at runtime.

However, Explicit Object Parameter is designed for scenarios in which we need access to information about the calling object at compile time.

Therefore, these two features serve different purposes and should not be considered interchangeable.

## Differences from Static Member Functions

At first glance, we might assume that Explicit Object Parameter is equivalent to a Static Member Function because both allow us to receive an object as a parameter.

However, these two C++ features have an important difference.

A Static Member Function does not implicitly depend on a calling object.

In contrast, a function with an Explicit Object Parameter is still a Member Function.

For example:

```
class Widget {
public:
    static void staticFunction(Widget& object) {
        // Static member function
    }

    void explicitFunction(this Widget& self) {
        // Explicit object member function
    }
};
```

In the first function, the object is simply an ordinary parameter.

In the second function, the `self` parameter plays the role of the Object Parameter, and the compiler associates it with the calling object.

For this reason, the second function can be invoked like an ordinary Member Function:

```
Widget widget;

widget.explicitFunction();
```

However, the Static Member Function must be invoked as follows:

```
Widget::staticFunction(widget);
```

## Differences in Function Pointers

One important difference between an Explicit Object Member Function and an ordinary Member Function is the type of pointer obtained when taking the function's address.

Traditionally, the address of a Member Function has the type Pointer to Member Function.

For example:

```
class Widget {
public:
    void traditional() {
    }

    void explicitFunction(this Widget& self) {
    }
};

int main() {
    auto traditionalPointer = &Widget::traditional;
    auto explicitPointer = &Widget::explicitFunction;
}
```

These two pointers do not have the same type.

For the traditional function, the pointer is a Pointer to Member Function.

However, for a function with an Explicit Object Parameter, the pointer is an ordinary Function Pointer whose first parameter represents the object.

For this reason, their invocation syntax is also different.

```
#include <iostream>

class Widget {
public:
    void traditional() {
        std::cout << "Traditional\n";
    }

    void explicitFunction(this Widget& self) {
        std::cout << "Explicit\n";
    }
};

int main() {
    Widget widget;

    auto traditionalPointer = &Widget::traditional;
    auto explicitPointer = &Widget::explicitFunction;

    (widget.*traditionalPointer)();

    explicitPointer(widget);
}
```

In the example above, we use the `.*` operator for the traditional member function.

However, for an Explicit Object Member Function, we can invoke the pointer just like an ordinary Function Pointer.

This distinction is important when designing Callbacks, Generic Code, and libraries that work with Function Pointers.

## Using Explicit Object Parameter in Lambdas with Captures

Explicit Object Parameter can also be used in Lambdas that have captures.

For example:

```
#include <iostream>

int main() {
    int value = 10;

    auto lambda = [value](this auto&& self) {
        std::cout << value << '\n';
    };

    lambda();
}
```

In this example, the Lambda can still capture the variables it needs.

The `self` parameter also provides access to the Lambda's Closure object.

This allows us, in more complex Lambdas, to access both captured variables and the Closure object itself.

### Implementing a Recursive Lambda with Captures

```
#include <iostream>

int main() {
    int multiplier = 3;

    auto calculate = [multiplier](this auto&& self, int n) -> int {
        if (n <= 0) {
            return 0;
        }

        return multiplier + self(n - 1);
    };

    std::cout << calculate(4) << '\n';
}
```

**Output**

```
12
```

In this example, the Lambda uses the captured `multiplier` variable and also invokes itself recursively through Explicit Object Parameter.

## Important Design and Usage Considerations

Despite its advantages, Explicit Object Parameter is not a feature that should be used in every Member Function.

Its use should be based on actual design requirements.

### Restrictions on Static and Virtual

A Member Function with an Explicit Object Parameter cannot be `static` or `virtual`.

These two properties are incompatible with the nature of an Explicit Object Member Function.

### CV and Ref Qualifiers Cannot Be Used in the Declarator

In ordinary Member Functions, we can use Qualifiers such as `const`, `volatile`, `&`, and `&&`.

However, these Qualifiers are not permitted at the end of the Declarator of a Member Function with an Explicit Object Parameter.

For example:

```
class Widget {
public:
    void valid(this const Widget& self);

    // Invalid declarations:
    // void invalid(this Widget& self) const;
    // void invalid2(this Widget& self) &;
};
```

With this approach, we must specify the required Qualifiers in the parameter type itself.

### Parameter Position

The Explicit Object Parameter must be the first parameter of the function.

For example:

```
class Widget {
public:
    void valid(this Widget& self, int value);

    // Invalid:
    // void invalid(int value, this Widget& self);
};
```

### Cannot Be Used in Constructors and Destructors

This feature cannot be used with Constructors or Destructors.

For example:

```
class Widget {
public:
    Widget() = default;
    ~Widget() = default;
};
```

Constructors and Destructors must still be defined using their ordinary syntax.

### Cannot Be Used in Non-Member Functions

Explicit Object Parameter is specific to Member Functions and Lambdas.

Therefore, it cannot be used in an ordinary free function.

```
class Widget {
};

// Invalid:
// void print(this Widget& self);
```

### Cannot Use a Parameter Pack for the Object Parameter Itself

The explicit object parameter cannot be a Function Parameter Pack.

Therefore, we cannot define the Object Parameter itself as a pack of parameters.

### Importance of Correct Forwarding

One common mistake when using this feature is forgetting that named variables are always Lvalues.

For example:

```
template <typename Self>
void process(this Self&& self) {
    anotherFunction(self);
}
```

In this example, the expression `self` is an Lvalue, even if its type is `Widget&&`.

If we want to preserve the original Value Category of the object, we must write:

```
template <typename Self>
void process(this Self&& self) {
    anotherFunction(std::forward<Self>(self));
}
```

However, unnecessary forwarding can also result in unintended resource transfers.

Therefore, we should decide whether forwarding is necessary based on the function's intended behavior.

### Be Aware of Changes in Self Type with Inheritance

When a Member Function with an Explicit Object Parameter is defined in a base class, the type of `Self` can be the type of the derived class.

This capability is extremely useful, but in complex designs it may cause the function template to be instantiated for multiple types.

Therefore, when designing public Generic APIs, we should consider the number of template instantiations and compilation complexity.

## Comparing the Traditional Approach with Explicit Object Parameter

The following table summarizes the most important differences between these two approaches.

| Feature                                | Traditional Member Function           | Explicit Object Parameter  |
| -------------------------------------- | ------------------------------------- | -------------------------- |
| Receiving the calling object           | Implicit                              | Explicit                   |
| Naming the calling object              | Through `this`                        | Through a named parameter  |
| Accessing the object                   | Through a pointer                     | Through a parameter        |
| Deducing the derived class type        | Not directly available as a parameter | Supported                  |
| Using templates for the object type    | More limited                          | Much simpler               |
| Controlling Lvalue and Rvalue behavior | Through Ref Qualifiers                | Through the parameter type |
| Recursive Lambdas                      | Requires alternative techniques       | Directly supported         |
| Can be virtual                         | Yes                                   | No                         |
| Can be static                          | Yes                                   | No                         |
| Eliminating duplicate overloads        | Usually requires multiple functions   | Can use a single template  |

## Understanding the Difference from std::forward_like

Another capability introduced in C++23 is `std::forward_like`, which has a closely related conceptual role to Explicit Object Parameter.

This function is available in the `<utility>` header and is used to forward an object using the CV and Reference Qualifiers of another type.

For example:

```
#include <iostream>
#include <utility>

class Widget {
private:
    int value = 42;

public:
    template <typename Self>
    decltype(auto) getValue(this Self&& self) {
        return std::forward_like<Self>(self.value);
    }
};
```

In this example, `std::forward_like` attempts to apply the Qualifiers of `Self` to the `value` member.

This is particularly useful when designing Wrappers and classes that need to propagate their own Value Category behavior to their internal members.

The important difference between these two features is:

- Explicit Object Parameter allows us to obtain the type and Value Category of the calling object.
- `std::forward_like` allows us to apply the Qualifiers of one type to another object.

These two features can work together to provide powerful capabilities when designing Generic APIs.

## Compiler Support and Feature Detection

Explicit Object Parameter is a language feature introduced in the C++23 standard.

It is not part of the Standard Library.

Therefore, using this feature requires both enabling the C++23 standard and using a compiler that implements it.

We can check compiler support using the following Feature-Test Macro:

```
#if defined(__cpp_explicit_this_parameter)
    #if __cpp_explicit_this_parameter >= 202110L
        // Explicit object parameters are supported.
    #endif
#endif
```

The standardized value of this macro is `202110L`.

However, the presence of this macro does not guarantee that every related capability has been implemented without limitations in every compiler version.

To ensure project compatibility, we should also check the documentation for the specific compiler version being used.

## When Should We Use Explicit Object Parameter?

This feature can provide significant benefits in certain scenarios.

**Appropriate use cases:**

- When we want to combine multiple similar overloads for `const` and non-`const` objects.
- When we need to obtain the exact derived class type inside a base class.
- When we want to simplify certain CRTP implementations.
- When we need Recursive Lambdas without `std::function`.
- When we want to control function behavior based on whether the calling object is an Lvalue or an Rvalue.
- When designing Generic Libraries that require precise information about the calling object.
- When we want to determine a function's return type based on the CV and Reference Qualifiers of the calling object.

**Cases where we should avoid using it:**

- When an ordinary Member Function is sufficient and we do not need additional information about the calling object.
- When using templates introduces unnecessary complexity.
- When we need Virtual Functions and Runtime Polymorphism.
- When an ordinary function with `const` or Ref Qualifiers is simpler and more maintainable.
- When passing by value or forwarding could introduce unnecessary overhead.

## Summary

Explicit Object Parameter is an important feature introduced in C++23 that makes working with the calling object in Member Functions more flexible.

In the traditional approach, the calling object was made available implicitly, and we accessed it through the `this` pointer.

With the new approach, we can receive this object as an explicit parameter and even deduce its type through Template Argument Deduction.

The most important advantages of this feature include:

- Reducing code duplication in similar overloads.
- Providing better control over the CV and Reference Qualifiers of the calling object.
- Simplifying certain CRTP implementations.
- Enabling Recursive Lambdas without `std::function`.
- Accessing the actual derived object type at compile time.
- Providing greater flexibility when designing Generic APIs.

However, we should not forget that Explicit Object Parameter is not a replacement for every traditional Member Function.

In many cases, the traditional approach is still simpler and more readable.

The best approach is to use this feature when we genuinely need explicit control over the type and characteristics of the calling object.

---

## References and Further Reading

- [P0847R7 – Deducing this](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0847r7.html) — The original proposal for standardizing this feature.
- [C++23's Deducing this – Microsoft C++ Team Blog](https://devblogs.microsoft.com/cppblog/cpp23-deducing-this/) — An overview of its applications and practical examples.
- [cppreference – Function declaration](https://en.cppreference.com/w/cpp/language/function) — Details of the language rules for Explicit Object Parameters.
- [cppreference – Non-static member functions](https://en.cppreference.com/w/cpp/language/member_functions) — An overview of Member Function behavior and pointer differences.
- [cppreference – Lambda expressions](https://en.cppreference.com/w/cpp/language/lambda) — Details of using Explicit Object Parameters in Lambdas.

Correct the Explicit Object Parameter examples

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>